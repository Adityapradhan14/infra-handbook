# Multi-Container Pods

## Why more than one container

* One container = one job → keep the main app simple
* Some helper work must sit **right next to** the app → same network, same files, same lifetime
    * wait for a database before starting
    * ship the app's logs
    * proxy the app's outgoing calls
    * convert the app's output format
* Separate Pod for the helper → different IP, no shared disk, scheduled on another node → doesn't work
* Fix → put the helper **in the same Pod**

## What containers in one Pod share

| Shared | How | Meaning |
|---|---|---|
| Network | one network namespace | same IP, talk over `localhost`, can't both use the same port |
| Storage | volumes mounted in each | e.g. `emptyDir` → one writes, the other reads |
| Lifecycle | scheduled together | same node, created and deleted together |
| Processes | **only if** `shareProcessNamespace: true` | containers can see / signal each other's processes |

* Not shared by default → filesystem (each has its own image), process list, resources (each has its own requests / limits)
* `shareProcessNamespace` ≠ `hostPID` → the first shares processes **between the Pod's containers** | `hostPID: true` shares the **node's** process list → security risk

## The four patterns

| Pattern | Runs | Job | Analogy |
|---|---|---|---|
| **Init container** | **before** the app, one by one, then exits | setup / pre-checks | checking the gas and keys before opening the shop |
| **Sidecar** | **alongside** the app | adds a feature (logs, metrics, sync) | assistant who files the paperwork |
| **Ambassador** | alongside | proxy for the app's **outgoing** calls | receptionist who makes all external calls for you |
| **Adapter** | alongside | converts the app's **output** to a standard format | translator |

* Ambassador and adapter are **kinds of sidecar** → same mechanism (extra container in `containers:`), different purpose

## Init containers

* Listed under `initContainers:` → separate from `containers:`
* Rules →
    * run **one at a time, in order**
    * each must **exit 0** before the next starts
    * app containers start only after **all** init containers finish
    * one fails → kubelet restarts it (per the Pod's `restartPolicy`) → app never starts
* No probes on init containers → they're meant to finish, not keep running
* STATUS while waiting → `Init:0/2` (0 of 2 done) | failing → `Init:CrashLoopBackOff` / `Init:Error`
* Use cases → wait for a dependency, run DB migrations, download config, set file permissions

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo-2
  labels:
    app: main-app
spec:
  initContainers:
  - name: check-api
    image: curlimages/curl:latest
    command: ["sh", "-c", "until curl -s https://kubernetes.io > /dev/null; do echo waiting; sleep 5; done"]
  - name: check-svc
    image: curlimages/curl:latest
    command: ["sh", "-c", "until nslookup main-app-svc.default.svc.cluster.local; do echo waiting; sleep 5; done"]
  containers:
  - name: main-app
    image: nginx:latest
```

* Seen in the lab → `check-svc` stuck in a loop with DNS **NXDOMAIN** → `main-app-svc` didn't exist yet → created the Service → name resolved → init finished → nginx started
* Logs of a specific init container →

```bash
kubectl logs init-demo-2 -c check-svc
kubectl get pod init-demo-2 -w                # Init:0/2 → Init:1/2 → PodInitializing → Running
```

## Sidecar

* Extra container in `containers:` → runs the whole time next to the app
* Use cases → log shipper (Fluent Bit), metrics exporter, config / Git sync, service-mesh proxy (Envoy)

```yaml
spec:
  restartPolicy: Never
  containers:
  - name: main-app
    image: nginx:latest
    ports:
    - containerPort: 80
  - name: health-logger
    image: curlimages/curl:latest
    command: ["sh", "-c", "while true; do curl -s http://localhost:80 > /dev/null && echo healthy || echo unhealthy; sleep 5; done"]
```

* `localhost:80` works → shared network namespace
* Seen in the lab → killed nginx (`kill 1`) → it **didn't come back** → because the demo sets `restartPolicy: Never` → sidecar kept logging `unhealthy`
* Default `restartPolicy: Always` → nginx would have restarted

### Problems with classic sidecars

* No start order → app may start before the sidecar is ready (e.g. proxy not up yet)
* In a **Job** → app finishes but the sidecar keeps running → Job never completes
* On shutdown → sidecar may stop before the app finishes its last requests

### Native sidecar (fix)

* Put the sidecar in `initContainers:` with **`restartPolicy: Always`** on that container
* Behaviour →
    * starts **before** the app containers, in order
    * **keeps running** (doesn't have to exit like a normal init container)
    * stops **after** the app containers on shutdown
    * doesn't block Job completion
* Stable since Kubernetes 1.33

```yaml
spec:
  initContainers:
  - name: log-shipper
    image: busybox
    restartPolicy: Always            # ← this makes it a native sidecar
    command: ["sh", "-c", "tail -F /var/log/app/app.log"]
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "while true; do date >> /var/log/app/app.log; sleep 2; done"]
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
  volumes:
  - name: logs
    emptyDir: {}
```

* `emptyDir` → empty folder created with the Pod → both containers mount it → app writes, sidecar reads → deleted with the Pod

## Ambassador

* Proxy for traffic going **out** of the app
* App always talks to `localhost:<port>` → ambassador handles where it really goes
* Use cases → connect to the right DB shard, add TLS / auth to outgoing calls, retries, pick dev vs prod endpoint
* App code stays simple → no connection logic inside

| | Sidecar proxy (service mesh) | Ambassador |
|---|---|---|
| Traffic | **in and out** of the app | **out** of the app only |
| Example | Envoy in Istio | local proxy to a DB cluster or external API |

## Adapter

* Converts the app's output into what the outside world expects
* Use cases → legacy app writes custom logs → adapter rewrites them as JSON | app has its own stats page → adapter exposes it as Prometheus `/metrics`
* Direction → app output → adapter → monitoring / logging system

## Init vs the rest

| | Init container | Sidecar / Ambassador / Adapter |
|---|---|---|
| Where | `initContainers:` | `containers:` (or `initContainers:` + `restartPolicy: Always` for native sidecar) |
| When | before the app | alongside the app |
| Lifetime | runs to completion | runs as long as the app |
| Order | strict, one by one | no order (except native sidecars) |
| Probes | no | yes |

## Cleanup

```bash
kubectl delete pod init-demo init-demo-2 sidecar-logging-demo native-sidecar-demo --ignore-not-found
kubectl delete svc main-app-svc --ignore-not-found
kubectl get pods,svc                    # only service/kubernetes left
```

!!! tip "Quick revision"

    * Containers in a Pod share network (localhost) and volumes | process list only with `shareProcessNamespace`
    * Init → before the app, one by one, must exit 0 → STATUS `Init:x/y`
    * Sidecar → next to the app, adds a feature | ambassador → proxy for outgoing calls | adapter → reformat output
    * Ambassador and adapter are kinds of sidecars
    * Native sidecar → in `initContainers` with `restartPolicy: Always` → starts first, stops last, doesn't block Jobs
    * `emptyDir` → shared scratch folder between containers, deleted with the Pod
    * `kubectl logs <pod> -c <container>` → logs of one container

!!! question "Interview points"

    * Why put two containers in one Pod? → the helper needs the same network, storage and lifecycle as the main app
    * What do containers in a Pod share? → network namespace and volumes; the process namespace only if shareProcessNamespace is true
    * How do two containers in a Pod talk? → over localhost, or through a shared volume
    * How do init containers run? → sequentially, each must exit successfully before the next one and before the app containers start
    * Init container keeps failing, what happens to the app? → it never starts; the Pod shows Init:CrashLoopBackOff or Init:Error
    * Sidecar vs init container? → init runs once before the app and exits; a sidecar runs alongside the app for its whole life
    * What is a native sidecar? → an init container with restartPolicy Always; it starts before the app, keeps running and stops after it
    * Why were native sidecars added? → classic sidecars had no start order and kept Jobs from completing
    * Ambassador vs adapter? → ambassador proxies the app's outgoing connections; adapter converts the app's output into a standard format
    * shareProcessNamespace vs hostPID? → the first shares processes between the Pod's containers; hostPID exposes the node's processes to the Pod
