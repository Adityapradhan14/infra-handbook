# Requests, Limits & LimitRange

## The problem

* Many Pods share one node's CPU and memory
* One buggy Pod eats everything → the other Pods on that node slow down or crash → **noisy neighbour problem**
* Fix → give every container a **request** (minimum) and a **limit** (maximum)

## Request vs limit

| | Request | Limit |
|---|---|---|
| Meaning | "I need at least this much" | "never more than this" |
| Used by | **scheduler** → picks a node | **Linux kernel** → cgroups on the node |
| When | before the Pod starts | while the container runs |
| Analogy | the hotel room you booked | the house rules for the room |

```yaml
resources:
  requests:
    cpu: "1"
    memory: "2Gi"
  limits:
    cpu: "2"
    memory: "4Gi"
```

* Scheduler looks at **requests only** → not limits, not real usage
* A node at 10% real usage still rejects a Pod if its requests are fully booked
* Between request and limit → allowed, if the node has spare capacity → request = floor, limit = ceiling
* Only a limit set → request is copied from the limit
* Several containers in a Pod → scheduler adds up their requests

### Node capacity example

* Node → 6 CPU / 24Gi | each Pod requests 1 CPU / 2Gi
* At most 6 Pods → CPU fully booked even though 12Gi memory is still free
* Real number is lower → scheduler uses the node's **Allocatable** (capacity minus what's reserved for the OS and kubelet), and kube-system Pods already hold requests → see `kubectl describe node`
* Limits can add up to more than the node has (6 Pods × 2 CPU limit = 12 > 6) → allowed, called **overcommit**

## Units

* CPU → cores → `1` = `1000m` = one core | `500m` = half | `250m` = a quarter (m = millicore)
* Memory → bytes → use `Mi` / `Gi` (binary, 1Mi = 1024×1024 bytes) → not `M` / `G` (decimal, slightly smaller)

## Resource types

| Resource | Unit | Example | Over limit |
|---|---|---|---|
| CPU | cores / millicores | `500m` | throttled |
| Memory | bytes | `512Mi`, `1Gi` | OOMKilled |
| Ephemeral storage | bytes | `2Gi` | whole Pod **evicted** by the kubelet |
| GPU | whole units, vendor name | `nvidia.com/gpu: 1` | n/a (can't overcommit) |
| HugePages | bytes, by page size | `hugepages-2Mi: 512Mi` | n/a |
| Custom devices | whole units, vendor name | `example.com/fpga: 1` | n/a |

* **Ephemeral storage** → temporary disk on the node → container's writable layer, logs, `emptyDir` → gone with the Pod → not a PersistentVolume
* **GPU / custom devices** → advertised by a vendor **device plugin** → whole numbers only → no sharing or overcommit → set in limits, request must equal limit
* **HugePages** → memory in 2Mi / 1Gi pages instead of 4KiB → less work tracking pages → used by big databases → node must be pre-configured → requests = limits
* Two groups → CPU / memory / ephemeral storage (fractions, burst up to limit, built in) vs devices (whole units, request = limit, need a plugin)
* `resources:` goes **under each container** → newer versions also allow **pod-level resources** (one `resources:` under `spec`, beta since 1.34) → per-container is still the default

## Going over the limit

### CPU → throttled

* CPU is **compressible** → time can be squeezed
* Kernel (CFS) works in **100ms windows** → limit `500m` = 50ms of CPU per 100ms → app runs 50ms, paused 50ms, repeat
* Container stays `Running` → no restart, no error → just slower
* Bursty apps can be throttled even when their **average** is below the limit
* Can still fail **indirectly** → requests **time out**, or the **liveness probe** gets no answer in time ([Health Probes](health-probes.md)) → kubelet restarts the container

```
|--run 50ms--|--paused 50ms--|--run 50ms--|--paused 50ms--|
```

### Memory → OOMKilled

* Memory is **incompressible** → can't slow down space
* Limit becomes the cgroup's `memory.max`
* Cgroup full → kernel first frees reclaimable memory (file cache) → not enough → **cgroup OOM killer** kills the container
* Happens **even if the node has GBs free** → the limit is the container's own box, not the node's
* Exit code **137** = 128 + signal 9 (SIGKILL) → think OOMKilled first
* kubelet restarts it in the **same Pod on the same node** → keeps happening → **`CrashLoopBackOff`** (back-off 10s → 20s → 40s … max 5 min)

### Why the docs say "may" be killed

* File cache counts toward the limit but can be dropped → at the limit because of cache → survives
* Swap (off by default in Kubernetes) → some memory moves to disk
* Older setups could kill one child process and leave the container running → cgroup v2 + recent Kubernetes kill the whole container together
* **Wrong idea** → "no node memory pressure → Pod keeps using memory beyond its limit" → never; a container can't go over its memory limit

| | CPU over limit | Memory over limit |
|---|---|---|
| Result | throttled (slower) | killed (`OOMKilled`) |
| Pod status | `Running` | restarts → `CrashLoopBackOff` |
| App down? | not directly → timeouts / probe restarts | yes, immediately |

## OOM kill vs eviction

* **OOM** = Out Of Memory → question is "out of **whose** memory?"
* Analogy → hostel → each student gets 2 cupboards (limit), building has 100 (node)

| | Container OOM | Eviction | Node OOM |
|---|---|---|---|
| What's full | the container's **own limit** | the **node** is running low | the **node** filled too fast |
| Who acts | kernel (cgroup OOM killer) | **kubelet** | kernel (system OOM killer) |
| Based on | limit | requests + QoS class | QoS-based OOM scores |
| Scope | one container | whole Pod | any process on the node |
| After | restarts in place | Pod removed → Deployment makes a new one, maybe on another node | killed |
| Status | `OOMKilled` | `Evicted` | `OOMKilled` |

* Eviction → kubelet notices memory / disk / PIDs getting low **before** full → removes Pods to save the node
* Node OOM → emergency backup when the kubelet can't react in time
* No memory limit → no box → can't be container-OOMKilled → can grow until the whole node is full → hurts other Pods → why limits exist

## QoS classes

* Set **automatically** from requests and limits → decide eviction order

| Class | Rule | Evicted |
|---|---|---|
| **Guaranteed** | every container: requests = limits for CPU **and** memory | last |
| **Burstable** | at least one request or limit, not Guaranteed | middle (Pods above their request go first) |
| **BestEffort** | no requests or limits anywhere | **first** |

* Analogy → overbooked flight → confirmed ticket / normal ticket / standby
* `kubectl describe pod` → `QoS Class:` line

## How a limit reaches the kernel

* **kubelet** → gets the Pod, tells the runtime over **CRI** "start this, memory limit 200Mi"
* **containerd** (or CRI-O) → pulls the image, sets up networking through the **CNI** plugin, plugs in volumes the kubelet prepared
* **runc** → creates the namespaces and the **cgroup** with `memory.max`, starts the process
* **Linux kernel** → counts usage per cgroup → throttles or kills
* kubelet watches → container died → asks the runtime to start it again
* Kubernetes only passes the number down → the kernel enforces it → more in [Container Runtime Internals](container-runtime.md)

### cgroup

* **Control group** → kernel feature → put processes in a box and set rules → kernel counts and enforces
* Analogy → prepaid SIM data plan → the operator meters every MB and cuts you off at the cap, however much spare the tower has
* namespaces = what a process can **see** | cgroups = how much it can **use** → together = a container

| Kubernetes field | cgroup v2 file |
|---|---|
| `limits.memory` | `memory.max` |
| `limits.cpu` | `cpu.max` (quota per 100ms period) |
| `requests.cpu` | `cpu.weight` (share when CPUs are contended) |

## Metrics Server

* `kubectl top nodes` / `kubectl top pods` → **current usage only** → needs Metrics Server
* Not installed by default (kind, kubeadm) → `error: Metrics API not available`
* Flow →
    1. **cAdvisor** inside the kubelet measures each container
    2. kubelet exposes it on port 10250 → `/metrics/resource` (metrics-server v0.6+) | `/stats/summary` (older)
    3. **Metrics Server** scrapes every kubelet (pull, every 15s) → keeps only the latest values in memory → no history
    4. `kubectl top` → API server → **aggregation layer** → `metrics.k8s.io` → Metrics Server
* `top` does **not** show OOM kills or throttling → a Pod that keeps dying never stays up long enough to be scraped → use `describe`

### Install on kind

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl -n kube-system rollout status deployment/metrics-server
kubectl get apiservice v1beta1.metrics.k8s.io      # AVAILABLE should be True
kubectl top nodes                                  # wait ~60s after install
```

* `--kubelet-insecure-tls` → kind kubelets use self-signed certs → lab only, not production
* `Metrics API not available` right after install → pod not Ready yet + no scrape yet → wait and retry
* Output → `CPU(cores)` real usage | `CPU(%)` of allocatable | `MEMORY(bytes)` | `MEMORY(%)`
* kind nodes are containers on one machine → they all see the host's full CPU/RAM → percentages look tiny

## Demo: memory

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: memory-demo
spec:
  containers:
    - name: memory-demo-ctr
      image: polinux/stress
      resources:
        requests:
          memory: "100Mi"
        limits:
          memory: "200Mi"
      command: ["stress"]
      args: ["--vm", "1", "--vm-bytes", "190M", "--vm-hang", "1"]
```

* `--vm-bytes 190M` → grabs 190M and holds it → under 200Mi → `Running`, `top` shows ~190Mi
* Copy as `memory-demo-2` with `250M` → over the limit →

```
memory-demo-2   0/1   OOMKilled          1 (4s ago)
memory-demo-2   0/1   CrashLoopBackOff   24 (96s ago)
```

* Worker node was using ~300Mi of GBs → no node pressure → still killed → proves the limit is per container
* `kubectl describe pod memory-demo-2` → `Last State: Terminated, Reason: OOMKilled, Exit Code: 137` | `Restart Count` | `QoS Class: Burstable`
* Keep the stress size well under the limit → the tool's own overhead counts too → too close and it gets killed randomly

### See the cgroup

```bash
kubectl exec memory-demo -- cat /sys/fs/cgroup/memory.max       # 209715200 = 200Mi
kubectl exec memory-demo -- cat /sys/fs/cgroup/memory.current   # bytes in use now
kubectl exec memory-demo -- cat /sys/fs/cgroup/memory.events    # max / oom / oom_kill counters
```

### Changing a running Pod

* `kubectl apply` with new `args` →

```
The Pod "memory-demo-2" is invalid: spec: Forbidden: pod updates may not change fields other than `spec.containers[*].image`, ...
```

* Pod spec is **mostly immutable** → only image, `activeDeadlineSeconds`, added tolerations, `terminationGracePeriodSeconds`
* Fix → delete and recreate →

```bash
kubectl delete pod memory-demo-2 && kubectl apply -f memory.yaml
kubectl replace --force -f memory.yaml       # same thing in one command → handy in the CKA
```

* Real workloads → change the **Deployment** → it replaces Pods for you (rolling update)
* Newer versions can resize a running Pod's CPU/memory through the `resize` subresource → not `args`, not via plain `apply`

## Demo: CPU

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cpu-demo
spec:
  containers:
  - name: cpu-container
    image: vish/stress
    resources:
      requests:
        cpu: "400m"
      limits:
        cpu: "900m"
    args:
    - -cpus
    - "1"
```

* `-cpus 1` → wants a full core (1000m) → limit 900m
* `kubectl top pods` → `cpu-demo 900m` every time → never above → throttled, stays `Running`, 0 restarts
* Uses 900m while requesting only 400m → the "between request and limit" zone, allowed because the node has spare CPU

### Proof of throttling

* `top` only shows the capped number → the proof is the cgroup's `cpu.stat`
* `vish/stress` has no shell → read it from the kind node (a Docker container)

```bash
NODE=$(kubectl get pod cpu-demo -o jsonpath='{.spec.nodeName}')
PUID=$(kubectl get pod cpu-demo -o jsonpath='{.metadata.uid}' | tr - _)
docker exec $NODE sh -c "for d in \$(find /sys/fs/cgroup -type d -path '*pod${PUID}*' -name 'cri-containerd-*'); do echo \$d; cat \$d/cpu.max \$d/cpu.stat; echo; done"
```

* Two blocks → the pause container + the app container
* `cpu.max` → `90000 100000` → 90ms per 100ms = 900m
* `nr_periods` → windows passed | `nr_throttled` → windows it was paused (≈ all of them) | `throttled_usec` → total paused time

## LimitRange

* Per-**namespace** rule book for container requests and limits
* Two jobs → **fill in defaults** when a container sets none | **reject** containers outside min / max
* Why → a Pod with nothing set is BestEffort → evicted first and can eat the node → admins make sensible values automatic

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: resource-limits
  namespace: day19-lr
spec:
  limits:
  - type: Container
    defaultRequest:      # request added if none given
      cpu: "250m"
      memory: "128Mi"
    default:             # limit added if none given
      cpu: "500m"
      memory: "256Mi"
    min:
      cpu: "100m"
      memory: "64Mi"
    max:
      cpu: "1"
      memory: "512Mi"
```

| Field | Meaning |
|---|---|
| `defaultRequest` | request filled in when missing |
| `default` | **limit** filled in when missing → called `default`, not `defaultLimit` |
| `min` | below this → rejected |
| `max` | above this → rejected |
| `type` | `Container` (each container) / `Pod` (sum of containers) / `PersistentVolumeClaim` (storage size) |

### How it's applied

* Checked by the **LimitRanger admission controller** inside the API server → before the Pod is saved
* Missing values → filled in (mutates the Pod) | outside min / max → rejected with an error in your terminal
* Rejected Pod never exists → not even `Pending` → it's admission, not scheduling
* Applies to **new** Pods only → existing Pods untouched
* A LimitRange with a high `min` breaks small Pods in that namespace → test in its own namespace

### The three cases

| Container sets | Result |
|---|---|
| nothing | request = `defaultRequest`, limit = `default` |
| **only a limit** (400Mi) | limit = 400Mi, **request = 400Mi** (copied from the limit, not `defaultRequest`) |
| only a request (100Mi) | request = 100Mi, limit = `default` |

```bash
kubectl apply -f limitrange.yaml
kubectl describe limitrange resource-limits -n day19-lr
```

### LimitRange vs ResourceQuota

| | LimitRange | ResourceQuota |
|---|---|---|
| Controls | **each** container / Pod | **total** for the namespace |
| Example | each container max 512Mi | all Pods together max 4Gi |
| Fills defaults | yes | no |

* Hostel → LimitRange = each student max 2 suitcases | ResourceQuota = whole hostel max 200

## Keeping apps up

* Run **more than one replica** → one Pod OOMKilled, the others serve traffic through the Service
* Size memory limits from **real usage** → watch the peak (`kubectl top`, Prometheus) → limit above it with headroom (peak 300Mi → 400–500Mi)
* Important apps → memory request = limit → no surprises, evicted last
* Many teams set **no CPU limit**, only a CPU request → avoids throttling, request still guarantees a fair share → debated but common
* Repeated OOMKilled with usage that only grows → **memory leak** → fix the app, a higher limit only delays it
* Alert on OOMKilled and restart counts

## Checking requests and limits

```bash
kubectl describe node <node>             # Allocated resources → total requests / limits on the node
kubectl get pod <pod> -o yaml            # resources + status.qosClass
kubectl describe pod <pod>               # Limits, Requests, QoS Class, Last State, Events
kubectl describe deployment <name>       # resources in the Pod template
kubectl top pods / kubectl top nodes     # real usage
```

* `kubectl describe` has no `-o` → `-o wide` / `-o yaml` only work with `kubectl get`

## Cleanup

```bash
kubectl delete pod memory-demo memory-demo-2 cpu-demo
kubectl delete namespace day19-lr
kubectl get pods,limitrange -A | grep -v kube-system     # nothing left from the lab
```

* Keep Metrics Server if you still want `kubectl top`

!!! tip "Quick revision"

    * Request = minimum, used by the scheduler | limit = maximum, enforced by the kernel through cgroups
    * Scheduler sums requests against Allocatable → real usage doesn't matter
    * Only a limit set → request = limit
    * CPU `1` = `1000m` | memory in `Mi` / `Gi`
    * Over CPU limit → throttled (100ms CFS windows), still Running | over memory limit → OOMKilled, exit 137 → CrashLoopBackOff
    * Container OOM = own cgroup full, even with free node memory | eviction = node running low, done by the kubelet
    * QoS → Guaranteed (requests = limits) > Burstable > BestEffort (evicted first)
    * Ephemeral storage over limit → Pod evicted | GPU / devices → whole units, no overcommit
    * kubelet → CRI → containerd → runc → cgroup (`memory.max`, `cpu.max`, `cpu.weight`)
    * `kubectl top` needs Metrics Server → current usage only, no OOM or throttle info
    * Pod spec is immutable → `kubectl replace --force`
    * LimitRange → per namespace, defaults + min/max, checked at admission, new Pods only | ResourceQuota → namespace totals

!!! question "Interview points"

    * Requests vs limits? → requests are what the scheduler reserves to place the Pod; limits are the maximum the container can use, enforced by the kernel through cgroups
    * Does the scheduler look at actual usage? → no, only the sum of requests against the node's allocatable resources
    * What happens when a container exceeds its CPU limit? → it is throttled by the CFS quota and runs slower; it is not killed
    * What happens when it exceeds its memory limit? → the cgroup OOM killer kills it, exit code 137, and repeated kills lead to CrashLoopBackOff
    * Can a container be OOMKilled when the node has free memory? → yes, the memory limit is enforced per container cgroup regardless of node memory
    * OOMKilled vs Evicted? → OOMKilled is the kernel killing a container over its own limit and it restarts in place; Evicted is the kubelet removing Pods because the node is low on resources
    * What does exit code 137 mean? → 128 + 9, the process got SIGKILL, usually an OOM kill
    * Why is CPU throttled but memory killed? → CPU is compressible time that can be rationed; memory is incompressible space that can't be taken back without killing
    * Can CPU throttling cause downtime? → indirectly, through request timeouts or failed liveness probes that restart the container
    * What are the QoS classes? → Guaranteed when requests equal limits for every container, Burstable when some are set, BestEffort when none are; BestEffort is evicted first
    * Pod sets only a memory limit, what is its request? → the same as the limit
    * Why does kubectl top fail on a new cluster? → Metrics Server isn't installed, so the metrics.k8s.io API isn't available
    * How does kubectl top get its data? → cAdvisor in the kubelet measures usage, Metrics Server scrapes the kubelets, and the API server serves it through the aggregation layer
    * What is a cgroup? → a Linux kernel feature that groups processes and limits and accounts for their CPU, memory and other resources
    * How does a memory limit reach the kernel? → kubelet passes it over CRI to containerd, runc writes it to the container cgroup's memory.max, the kernel enforces it
    * How do you change a running Pod's args? → you can't; delete and recreate it, for example kubectl replace --force, or change the Deployment
    * What is a LimitRange? → a namespaced policy that adds default requests and limits and enforces min and max per container, checked at admission
    * LimitRange vs ResourceQuota? → LimitRange controls each container or Pod; ResourceQuota caps the total for the whole namespace
    * Does a LimitRange affect running Pods? → no, only Pods created after it
    * Should you set CPU limits? → debated; many teams set only CPU requests to avoid throttling, but always set memory limits
