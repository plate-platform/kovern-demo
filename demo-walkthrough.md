# Kovern Demo Walkthrough

This document explains what the demo proves, what is actually happening inside
Kubernetes during each step, and how to run and tear it down cleanly.

---

## What the demo shows

Kovern adds two governance controls that no agent SDK or framework provides on
its own:

1. **Admission-level budget enforcement** — the Kubernetes API itself rejects a
   pod create when an agent's financial budget is exhausted. The agent cannot
   start at all, before any code runs.

2. **Livelock detection** — a `LivelockPolicy` CR declares the thresholds at
   which an agent is considered stuck in a loop. The detection engine (Phase 2)
   watches OpenTelemetry spans and fires a remediation action automatically.

The demo runs two agents side by side in the `kovern-demo` namespace:

| | Scenario A | Scenario B |
|---|---|---|
| Agent | `research-agent` | `billing-agent` |
| Role | Cloud-native research assistant | Billing auditor stuck retrying failures |
| Budget | $50 / month — well within limits | $10 / day — manually exhausted |
| Loop policy | Loose (5 identical calls / 2 min) | Tight (3 identical calls / 30 s) |
| Expected result | Pod creates **allowed** ✓ | Pod creates **denied** ✗ |

---

## How it works under the hood

### TokenQuota and the admission webhook

When you create a `TokenQuota` CR, the Kovern controller writes the quota state
into an **in-memory ledger cache**. The `ValidatingAdmissionWebhook` registered
at `vpod.kovern.io` intercepts every pod create request at the Kubernetes API
before the pod is scheduled.

```
kubectl run ... (pod create)
        │
        ▼
┌────────────────────────────┐
│  Kubernetes API Server     │
│                            │
│  ValidatingWebhook         │  ← reads in-memory ledger (no K8s API on hot path)
│  vpod.kovern.io            │
│                            │
│  Active    → Allow         │
│  SoftLimit → Allow + Warn  │
│  Exceeded  → Deny          │
│  Suspended → Deny          │
└────────────────────────────┘
```

The webhook matches pods by the `serviceAccountName` in the pod spec. Kovern
scopes a `TokenQuota` to a ServiceAccount — kagent automatically names the SA
after the `Agent` resource, so `billing-agent` SA maps directly to the
`billing-agent-quota` `TokenQuota`.

### LivelockPolicy and detection

A `LivelockPolicy` selects agent pods by label and declares two detection modes:

- **OTel heuristic** — counts how many times the same tool appears in the
  rolling span window. If `maxSameToolCalls` is reached within `windowSeconds`,
  a detection fires.
- **Semantic** (optional, Phase 2) — sends the last N turns to Claude or Gemini
  and asks whether the agent is semantically stuck, not just repeating an
  identical string.

On detection, the configured `action` is applied:
- `InjectFault` — return HTTP 429 to the agent (graceful loop break)
- `EvictPod` — terminate the pod immediately
- `SuspendWorkload` — scale the deployment to zero

The `fallbackAction` fires if the primary action does not stop the loop.

---

## Prerequisites

Both Kovern and kagent must be running on the cluster.

```bash
# 1. Kovern — build image and install on Docker Desktop
cd /path/to/kovern
make local-deploy

# Verify Kovern is up
kubectl get pods -n kovern-system
# NAME              READY   STATUS    RESTARTS
# kovern-<hash>     1/1     Running   0

# 2. kagent — install via Helm
helm repo add kagent https://kagent.dev/helm
helm upgrade --install kagent kagent/kagent -n kagent --create-namespace --wait

# Verify kagent is up
kubectl get pods -n kagent
```

---

## Running the demo

### Step 1 — Apply all manifests

```bash
cd charts/kovern/examples/demo

kubectl apply -f 00-namespace.yaml    # namespace + Ollama model config
kubectl apply -f 01-healthy-agent.yaml  # research-agent + its quota + policy
kubectl apply -f 02-looping-agent.yaml  # billing-agent + its quota + policy
```

### Step 2 — Wait for agents to become ready

kagent creates a Deployment for each Agent CR. Wait for pods to start:

```bash
kubectl get agents -n kovern-demo -w
# NAME             TYPE          RUNTIME   READY   ACCEPTED
# billing-agent    Declarative   python    True    True
# research-agent   Declarative   python    True    True
```

### Step 3 — Inspect the governance objects

```bash
# Both quotas should be Active with zero spend
kubectl get tq -n kovern-demo
# NAME                   STATE    SPENT      BUDGET   RENEWAL
# billing-agent-quota    Active   0.000000   10       Daily
# research-agent-quota   Active   0.000000   50       Monthly

# Both livelock policies exist and have zero detections
kubectl get llp -n kovern-demo
# NAME                          DETECTIONS   LAST DETECTION   SEMANTIC
# billing-agent-loop-guard      0                             false
# research-agent-loop-guard     0                             false
```

---

## Scenario A — Healthy agent passes

`research-agent` has a $50 monthly budget. The quota is `Active`. The admission
webhook allows any pod create that uses the `research-agent` ServiceAccount.

```bash
kubectl run test-allowed --image=busybox --restart=Never \
  --overrides='{"spec":{"serviceAccountName":"research-agent"}}' \
  -n kovern-demo -- sleep 5
```

Expected output:
```
pod/test-allowed created
```

The webhook checked the ledger, found state `Active`, and allowed the request.

Clean up the test pod:
```bash
kubectl delete pod test-allowed -n kovern-demo
```

---

## Scenario B — Budget-exhausted agent is denied

### Part 1 — Exhaust the budget

In production, Kovern decrements the budget as it receives OTLP spans from the
running agent. For the demo, patch the status directly to simulate a day's worth
of billing agent runs:

```bash
kubectl patch tq billing-agent-quota -n kovern-demo \
  --type=merge --subresource=status \
  --patch='{"status":{"spentUSD":"10.50","spentTokens":42000,"runCount":87,"state":"Exceeded"}}'
```

Confirm the state has changed:
```bash
kubectl get tq billing-agent-quota -n kovern-demo
# NAME                  STATE      SPENT      BUDGET   RENEWAL
# billing-agent-quota   Exceeded   0.000000   10       Daily
```

> **Note:** The `SPENT` column shows the value stored in the status field
> `spentUSD`. The patch sets `state: Exceeded` which is what the webhook reads
> from the ledger cache. The controller syncs the ledger from status on every
> reconcile, so the cache reflects `Exceeded` within seconds.

### Part 2 — Try to create a pod

```bash
kubectl run test-denied --image=busybox --restart=Never \
  --overrides='{"spec":{"serviceAccountName":"billing-agent"}}' \
  -n kovern-demo -- sleep 5
```

Expected output:
```
Error from server (Forbidden): admission webhook "vpod.kovern.io" denied the request:
kovern: quota Exceeded for kovern-demo/billing-agent — no new agent runs until the next renewal period
```

The Kubernetes API rejected the pod create before any scheduling happened. The
billing agent cannot start a new run regardless of which SDK, framework, or
runtime it uses — enforcement is at the control plane level.

### Part 3 — Simulate a renewal and verify recovery

Reset the budget to show what happens when the daily renewal fires:

```bash
kubectl patch tq billing-agent-quota -n kovern-demo \
  --type=merge --subresource=status \
  --patch='{"status":{"spentUSD":"0","spentTokens":0,"runCount":0,"state":"Active"}}'

kubectl run test-renewed --image=busybox --restart=Never \
  --overrides='{"spec":{"serviceAccountName":"billing-agent"}}' \
  -n kovern-demo -- sleep 5
```

Expected output:
```
pod/test-renewed created
```

Clean up:
```bash
kubectl delete pod test-renewed -n kovern-demo
```

---

## LivelockPolicy — what is deployed (Phase 2 preview)

Both agents have a `LivelockPolicy` CR watching them. The controller reconciles
these policies today — it registers the configuration and logs changes. The
OTel-driven detection engine fires in Phase 2.

```bash
# Show the healthy agent policy
kubectl describe llp research-agent-loop-guard -n kovern-demo
```

Key fields to highlight:
- `spec.detection.otel.maxSameToolCalls: 5` — 5 identical tool calls needed
- `spec.detection.otel.windowSeconds: 120` — in a 2-minute window
- A normal research agent calling diverse tools never reaches this

```bash
# Show the looping agent policy
kubectl describe llp billing-agent-loop-guard -n kovern-demo
```

Key fields:
- `spec.detection.otel.maxSameToolCalls: 3` — just 3 identical calls
- `spec.detection.otel.windowSeconds: 30` — in 30 seconds
- A billing agent stuck retrying `check_payment` exceeds this immediately
- `spec.remediation.action: InjectFault` — returns HTTP 429 first
- `spec.remediation.fallbackAction: EvictPod` — evicts if the loop continues

---

## What to look at in the Kovern operator logs

While running the demo, watch the Kovern operator logs in a second terminal:

```bash
kubectl logs -n kovern-system -l app.kubernetes.io/name=kovern -f
```

When the `TokenQuota` status is patched you will see the reconciler re-sync the
ledger:

```
INFO  reconciled TokenQuota  name=billing-agent-quota  namespace=kovern-demo  state=Exceeded
INFO  ledger synced           key=kovern-demo/billing-agent  state=Exceeded
```

When the admission webhook fires you will see:

```
INFO  admission decision  pod=test-denied  sa=billing-agent  namespace=kovern-demo
      decision=Deny  reason=Exceeded
```

---

## Teardown

Remove everything created by the demo:

```bash
# Delete the namespace — removes all agents, quotas, policies, and pods inside it
kubectl delete namespace kovern-demo
```

Kovern and kagent themselves are unaffected. To also remove those:

```bash
# Remove Kovern
make helm-uninstall   # from the kovern repo root

# Remove kagent
helm uninstall kagent -n kagent
kubectl delete namespace kagent
```
