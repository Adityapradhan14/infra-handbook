# Autoscaling: HPA & VPA

## The problem

* Traffic changes → morning 100 users, evening 10,000 users
* Fixed resources → too few = slow / down | too many = paying for idle machines
* Fix → let Kubernetes **add or remove capacity on its own**, based on real usage

## Two ways to scale

| | Horizontal (scale out / in) | Vertical (scale up / down) |
|---|---|---|
| Changes | **number** of Pods / nodes | **size** of each Pod / node |
| Example | 2 Pods → 5 Pods | 100m CPU → 500m CPU |
| Analogy | open more billing counters | give one cashier a faster machine |
| Limit | almost none (add more) | one node's size |
| Downtime | none, old Pods keep serving | Pod restarts to get new size (unless in-place resize) |

## Who scales what

| | Pods | Nodes |
|---|---|---|
| Horizontal | **HPA** → more replicas | **Cluster Autoscaler / Karpenter** → more nodes |
| Vertical | **VPA** → bigger requests/limits | bigger instance type (manual, or Karpenter picks size) |

* Manual horizontal → `kubectl scale deploy my-deploy --replicas=5` → fine for tests, not how production runs
* HPA adds Pods → no room on nodes → Pods `Pending` → node autoscaler adds a node → they chain together
* HPA / VPA → built into Kubernetes (VPA is an add-on) | node autoscaling → depends on the cloud → not in kind

## Horizontal Pod Autoscaler (HPA)

### How it works

* HPA = a control loop in **kube-controller-manager** → runs every **15s**
* Each loop →
    1. read current usage of the target's Pods from the metrics API
    2. compare with the target (e.g. 50% CPU)
    3. calculate the replica count
    4. update `spec.replicas` on the Deployment → Deployment controller does the rest
* Works on anything with a **scale** subresource → Deployment, ReplicaSet, StatefulSet | not DaemonSet (one Pod per node, nothing to scale)

### The formula

```
desiredReplicas = ceil( currentReplicas × currentUsage / targetUsage )
```

* 2 Pods at 90% CPU, target 50% → `ceil(2 × 90/50)` = `ceil(3.6)` = **4**
* 4 Pods at 20% CPU, target 50% → `ceil(4 × 20/50)` = `ceil(1.6)` = **2**
* Always clamped between `minReplicas` and `maxReplicas` → hard floor and ceiling
* Within **10%** of target → no change (tolerance → stops flapping)
* Scale **down** waits **5 min** by default (stabilization window) → avoids killing Pods during a short dip | scale up is fast

### Why requests are mandatory

* CPU % in HPA = **usage ÷ request** → not ÷ limit, not ÷ node
* Request `100m`, using `73m` → **73%**
* No request → nothing to divide by → HPA shows `<unknown>` and does nothing

### Metrics HPA can use

| API | Comes from | Example |
|---|---|---|
| `metrics.k8s.io` | **Metrics Server** | CPU, memory |
| `custom.metrics.k8s.io` | Prometheus + **Prometheus Adapter** | requests per second per Pod |
| `external.metrics.k8s.io` | adapter for something outside the cluster | SQS / Kafka queue length |

* Default flow → cAdvisor in kubelet measures → Metrics Server scrapes kubelets → API server (aggregation layer) → HPA reads it
* Custom flow → app exposes `/metrics` → Prometheus scrapes → Prometheus Adapter translates → `custom.metrics.k8s.io` → HPA reads it
* Why custom → CPU isn't always the real signal → a queue worker can be at low CPU with 10,000 jobs waiting
* Metrics Server is the **prerequisite** for CPU / memory HPA → see [Requests, Limits & LimitRange](requests-limits-limitrange.md#metrics-server)

### HPA YAML (autoscaling/v2)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-deploy
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deploy
  minReplicas: 2
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

* Imperative version →

```bash
kubectl autoscale deployment nginx-deploy --min=2 --max=5 --cpu=50%
```

* Older kubectl → `--cpu-percent=50` (deprecated, same meaning)

### HPA demo

```bash
kubectl apply -f nginx-hpa.yaml          # Deployment (cpu request 100m, limit 200m) + ClusterIP Service nginx-svc
kubectl autoscale deployment nginx-deploy --min=2 --max=5 --cpu=50%
kubectl get hpa                          # TARGETS shows cpu: 0%/50%
```

* Generate load from inside the cluster →

```bash
kubectl run load-generator --image=busybox -- /bin/sh -c "while true; do wget -q -O- http://nginx-svc; done"
```

* Watch →

```bash
kubectl get hpa -w
kubectl get pods -w
kubectl describe hpa nginx-deploy        # Events → "New size: 3; reason: cpu resource utilization above target"
```

* Seen in the lab → CPU went to **73%** → HPA scaled **2 → 3**
* Stop load → `kubectl delete pod load-generator` → after ~5 min replicas drop back to min
* `-it --rm` load generators → closing the terminal without `Ctrl+C` leaves the Pod running → delete it by name

## Vertical Pod Autoscaler (VPA)

### What it does

* Watches real usage over time → **recommends or sets** requests (and limits, keeping the ratio)
* Fixes the "what request should I write?" guessing problem
* **Not built in** → install from `kubernetes/autoscaler` → it's a CRD + 3 Deployments

### Components

| Component | Job |
|---|---|
| **Recommender** | reads usage history → calculates recommendations |
| **Updater** | evicts Pods whose requests are far from the recommendation |
| **Admission Controller** | mutating webhook → writes the new requests into Pods **as they are created** |

* VPA doesn't edit the Deployment → Updater evicts → Deployment makes a new Pod → admission webhook injects the new size

### Update modes

| Mode | Behaviour |
|---|---|
| `Off` | recommend only → nothing changes → safest way to start |
| `Initial` | set size only when a Pod is created → never evicts |
| `Recreate` | evict and recreate Pods to apply new size |
| `Auto` | currently same as `Recreate` |
| `InPlaceOrRecreate` | newer VPA → try **in-place resize** first, recreate only if needed |

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: nginx-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deploy
  updatePolicy:
    updateMode: "Auto"
```

### Reading recommendations

```bash
kubectl describe vpa nginx-vpa
```

| Field | Meaning |
|---|---|
| `Lower Bound` | below this → Pod is likely to suffer |
| `Target` | what VPA will set |
| `Upper Bound` | above this → wasted |
| `Uncapped Target` | raw recommendation **before** `minAllowed` / `maxAllowed` from the VPA's resource policy |

* Target ≠ Uncapped Target → your min/max policy clipped it
* Updater needs **2+ replicas** by default before it evicts → won't take down your only Pod (that's why the demo uses `replicas: 2`)

### HPA + VPA together

* **Don't** let both act on the same CPU / memory metric → HPA adds Pods because CPU % is high, VPA raises the request so CPU % drops → they fight
* Safe combos →
    * VPA in `Off` mode → use it as a **request-sizing advisor**, HPA does the scaling
    * HPA on **custom metrics** (RPS, queue length) + VPA on CPU / memory
* Typical setup → VPA recommends requests → you set them → HPA scales replicas on top

## Cleanup

```bash
kubectl delete hpa nginx-deploy
kubectl delete vpa nginx-vpa
kubectl delete -f nginx-hpa.yaml
kubectl delete pod load-generator --ignore-not-found
kubectl get hpa,vpa,deploy,pods                     # nothing left from the lab
```

* VPA components → uninstall with `./hack/vpa-down.sh` from the autoscaler repo if you don't need them

!!! tip "Quick revision"

    * Horizontal = more Pods / nodes | vertical = bigger Pods / nodes
    * HPA → Pods out | VPA → Pods up | Cluster Autoscaler / Karpenter → nodes
    * HPA loop → controller-manager, every 15s → updates `spec.replicas`
    * `desired = ceil(current × usage / target)` → clamped to min/max → 10% tolerance → scale-down waits 5 min
    * CPU % = usage ÷ **request** → no request = `<unknown>`
    * Metrics Server → `metrics.k8s.io` | Prometheus Adapter → `custom.metrics.k8s.io` / `external.metrics.k8s.io`
    * VPA = add-on → Recommender + Updater + Admission webhook
    * Modes → Off (recommend), Initial (on create), Recreate / Auto (evict), InPlaceOrRecreate (resize live)
    * Never HPA + VPA on the same CPU / memory metric

!!! question "Interview points"

    * Horizontal vs vertical scaling? → horizontal adds more Pods or nodes; vertical gives each Pod or node more CPU and memory
    * How does HPA decide the replica count? → desired = ceil(current replicas × current metric / target), clamped to min and max
    * Why must Pods have requests for CPU-based HPA? → utilization is calculated as usage divided by the request
    * HPA shows <unknown> targets, why? → no Metrics Server, or the Pods have no CPU requests
    * Which component runs the HPA loop? → the HPA controller in kube-controller-manager, every 15 seconds
    * Why doesn't HPA scale down immediately? → a 5-minute scale-down stabilization window prevents flapping
    * Can HPA scale on something other than CPU? → yes, custom metrics via Prometheus Adapter or external metrics like queue length
    * HPA added Pods but they are Pending, what's missing? → node capacity; a node autoscaler like Cluster Autoscaler or Karpenter is needed
    * What are the VPA components? → Recommender calculates, Updater evicts, Admission Controller injects the new requests at Pod creation
    * VPA modes? → Off, Initial, Recreate/Auto and InPlaceOrRecreate
    * Can you use HPA and VPA together? → yes, but not on the same CPU or memory metric; use VPA in Off mode or HPA on custom metrics
    * Why use VPA in Off mode? → to get right-sizing recommendations without any restarts
    * Can HPA scale a DaemonSet? → no, a DaemonSet runs one Pod per node and has no replica count
