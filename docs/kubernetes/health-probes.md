# Health Probes

## The problem

* Kubernetes sees the container's **process** → not whether the **app** inside works
* Process alive but app →
    * still booting (Java app taking 60s)
    * up but can't serve (database down)
    * frozen (deadlock → alive, doing nothing)
* All three look `Running` → Kubernetes thinks everything is fine
* Fix → **probes** → repeated checks the **kubelet** runs on each container

## Three probes

| Probe | Question | On failure |
|---|---|---|
| **Startup** | finished booting? | keep waiting → after the limit, **kill + restart** |
| **Readiness** | can take traffic right now? | **removed from Service endpoints** → no restart |
| **Liveness** | alive or stuck? | **kill + restart** |

* Restaurant analogy → startup = has the new employee changed into uniform | readiness = can he take orders right now | liveness = is he working or asleep standing up
* Readiness → "open / closed" sign on a shop → closed means no customers, shop isn't demolished

### Why both readiness and liveness

* Liveness only → a short hiccup (DB slow for 10s) → needless restart
* Readiness only → a frozen app sits forever, never restarted
* Both → temporary problem = no traffic | permanent problem = restart

## Four check methods

| Method | kubelet does | Success | Good for |
|---|---|---|---|
| `exec` | runs a command **inside** the container | exit code `0` | apps with no network endpoint, file checks |
| `httpGet` | GET `http://<podIP>:<port><path>` | status **200–399** | web apps with `/healthz`, `/readyz` |
| `tcpSocket` | opens a TCP connection to a port | connection opens | databases, non-HTTP apps |
| `grpc` | calls the gRPC health service | `SERVING` | gRPC apps |

* `exec` → a **new process every check** → `cat` starts, checks, exits → costs CPU with many Pods and short periods
* `tcpSocket` → only proves the port is open → app behind it may still be broken
* `httpGet` → can also set `httpHeaders`, `scheme: HTTPS`, `host`
* The kubelet sends the check from the **node** → probes don't go through the Service

## Timer settings

| Setting | Default | Meaning |
|---|---|---|
| `initialDelaySeconds` | `0` | wait after container start before the first check |
| `periodSeconds` | `10` | time between checks |
| `timeoutSeconds` | `1` | no answer in time → counts as a fail |
| `failureThreshold` | `3` | fails **in a row** before acting |
| `successThreshold` | `1` | passes in a row to be OK again → **must be 1** for liveness and startup |

```
time until action ≈ initialDelaySeconds + failureThreshold × periodSeconds
startup budget    = initialDelaySeconds + failureThreshold × periodSeconds
```

* Action happens **at a check time**, never in between
* Startup `failureThreshold: 30`, `periodSeconds: 10` → **300s** to boot
* Budget too big → a really broken app waits forever before restart → pick a bit more than the slowest normal boot

## Order and starting state

```
container starts
   │
   ├─ startup probe set? ── yes → only startup runs (liveness + readiness disabled)
   │                               │ pass → startup stops for good → liveness + readiness start
   │                               │ fail × threshold → kill → restartPolicy
   │
   └─ no → liveness + readiness start right away (after their own initialDelaySeconds)
```

* Readiness starts as **not ready** → new Pod shows `0/1` until the first pass
* Liveness starts as **alive**
* No probe set → treated as always passing → no readiness probe = ready as soon as running
* During startup → readiness hasn't started → Pod is `0/1` → **no traffic until startup and then readiness pass**
* Container restarts → all probes start again from zero

## What failure really does

* **Readiness** → container `ready=false` → Pod condition `Ready=False` → EndpointSlice marks the Pod IP not ready → kube-proxy stops routing to it → **READY column changes, RESTARTS doesn't**
* **Liveness** → kubelet **kills the container** (SIGTERM, then SIGKILL after grace) → `restartPolicy` starts it again → **same Pod, same name, same IP** → RESTARTS +1
* **Startup** → same as liveness → kill + restart
* The probe only **kills** → the **restart comes from `restartPolicy`** → `Always` / `OnFailure` loop, `Never` stays dead
* Keeps failing → back-off 10s → 20s → 40s … 5 min → `CrashLoopBackOff` = the **waiting time between restarts**, not a new problem

## Multi-container Pods

| | Behaviour |
|---|---|
| Readiness | Pod Ready = **all** containers ready → one not ready = whole Pod out of the Service |
| Liveness / startup | per container → only the failing container restarts |
| READY column | `1/2` = 1 of 2 containers ready |

* Phase `Running` = all containers **created**, at least one running → Running ≠ Ready
* Traffic follows **Ready** only

| Case | Phase | READY | Traffic |
|---|---|---|---|
| both containers up and ready | Running | 2/2 | yes |
| one created but crashed | Running | 1/2 | no |
| one never created (image pull failing) | **Pending** | 1/2 | no |

## Demo 1: readiness with exec

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: readiness-probe-demo
spec:
  containers:
  - name: busybox-app
    image: busybox
    command: ["sh", "-c", "touch /tmp/ready; sleep 3600"]
    readinessProbe:
      exec:
        command: ["cat", "/tmp/ready"]
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 1
```

```bash
kubectl apply -f rp.yaml
kubectl get pod readiness-probe-demo -w                         # 0/1 → 1/1 after ~5s
kubectl exec readiness-probe-demo -- rm /tmp/ready              # second terminal
kubectl describe pod readiness-probe-demo | tail -n 8
kubectl exec readiness-probe-demo -- touch /tmp/ready
```

* Seen → `1/1` → `0/1` within 5s → back to `1/1` after `touch` → **RESTARTS stayed 0**
* Event → `Readiness probe failed: cat: can't open '/tmp/ready'` `(x6 over 25s)` → checking continues every 5s even while not ready → that's how it recovers on its own

## Demo 2: liveness with httpGet

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-probe-demo
spec:
  containers:
  - name: liveness
    image: registry.k8s.io/e2e-test-images/agnhost:2.40
    args: ["liveness"]                  # /healthz returns 200 for 10s, then 500 forever
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
        httpHeaders:
        - name: Custom-Header
          value: Awesome
      initialDelaySeconds: 3
      periodSeconds: 3                  # failureThreshold not set → 3
```

* agnhost → Kubernetes' own test app → `liveness` mode breaks itself on purpose (fire drill)
* `args` keeps the image's program and passes extra words | `command` replaces it
* Timeline → checks pass at 3, 6, 9s → app breaks at 10s → fail at 12, 15, 18s → **kill at ~18s**
* `failureThreshold: 1` → kill at the **first** failing check → 12s

```bash
kubectl apply -f lp.yaml
kubectl get pod liveness-probe-demo -w
kubectl describe pod liveness-probe-demo | tail -n 8
```

* Seen → restarts at 31s, 49s, 67s → **exactly 18s apart** → then `CrashLoopBackOff` with growing waits (~27s → ~81s → ~164s)
* Events → `Liveness probe failed: HTTP probe failed with statuscode: 500` (x20) | `Killing ... will be restarted` (x6) | `BackOff` | image `already present on machine`
* ~7 rounds × 3 fails ≈ 20 `Unhealthy` events

## Demo 3: startup with tcpSocket

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: startup-probe-demo
spec:
  containers:
  - name: tcp-app
    image: ubuntu:latest
    command: ["sh", "-c", "apt update && apt install -y netcat-openbsd && nc -l -p 9444 && sleep 3600"]
    startupProbe:
      tcpSocket:
        port: 9444
      failureThreshold: 15
      periodSeconds: 5                  # 15 × 5 = 75s to boot
```

* `apt update && apt install` → fake slow boot | `nc -l -p 9444` → "app ready"
* `&&` → next only if previous worked | `;` → next no matter what
* Seen → `0/1 Running` while apt ran → `1/1` at 30s (~16s boot) → RESTARTS 0
* Event → `Startup probe failed: dial tcp ...:9444: connect: connection refused` (x3) → no `Killing` → inside the 75s budget
* Two lines at the same second → `started=true` (startup passed) then `ready=true` (no readiness probe → ready right away)

!!! warning "Trap: nc accepts one connection"

    `nc -l` exits after its first connection. The startup probe **is** that connection → nc exits → `sleep 3600` keeps the container alive, but port 9444 is now closed. Fine here, because startup stops after its first success. A **liveness** `tcpSocket` probe on 9444 would fail forever → restart loop. A probe must check something that stays true for as long as that probe runs.

## Demo 4: multi-container with a bad image

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test
spec:
  containers:
  - name: nginx
    image: nginx
  - name: supporter
    image: yughy                        # doesn't exist
```

```bash
kubectl get pod test -w                                       # 1/2 ErrImagePull ↔ ImagePullBackOff, RESTARTS 0
kubectl get pod test -o jsonpath='{.status.phase}{"\n"}'      # Pending
kubectl get pod test -o jsonpath='{range .status.containerStatuses[*]}{.name}{"  ready="}{.ready}{"\n"}{end}'
kubectl describe pod test | tail -n 6
```

* nginx `ready=true` | supporter `ready=false` → Pod not ready → no traffic
* Phase **Pending** while nginx runs → supporter never created
* `yughy` → expanded to `docker.io/library/yughy:latest` → "repository does not exist"
* RESTARTS 0 → an image problem is not a crash → nothing to restart

## Course README corrections

| README says | Correct |
|---|---|
| liveness fails → "pod is restarted" | the **container** restarts → same Pod, name, IP |
| startup fails → "no restart, pod marked failed" | container **killed and restarted** per `restartPolicy` |
| Pod Running only when all containers run | all **created**, at least one running |
| `Error`, `CrashLoopBackOff` … are pod statuses | they're **reasons**, phases are only 5 |
| RP/LP start when the Pod is Running | per container, after it starts (and after startup passes) |
| 3 mechanisms | **4** → + `grpc` |
| startup has no effect on traffic | Pod is not ready (no traffic) until startup and readiness pass |

## Cleanup

```bash
kubectl delete -f rp.yaml -f lp.yaml -f sp.yaml -f test.yaml --ignore-not-found
kubectl get all                         # only service/kubernetes
```

* `sleep` / shell as PID 1 ignores SIGTERM → deletes take the full 30s grace period

!!! tip "Quick revision"

    * Probes run by the **kubelet** → startup (booted?), readiness (traffic?), liveness (alive?)
    * Methods → exec (exit 0), httpGet (200–399), tcpSocket (port open), grpc
    * Defaults → delay 0, period 10, timeout 1, failure 3, success 1 (must be 1 for liveness / startup)
    * Time to act ≈ delay + failureThreshold × period → action only at a check time
    * Startup first and alone → passes once → liveness + readiness start, run forever
    * Readiness starts not ready, liveness starts alive, no probe = pass
    * Readiness fail → out of endpoints, READY changes, no restart
    * Liveness / startup fail → container killed → `restartPolicy` brings it back → RESTARTS +1 → same Pod
    * CrashLoopBackOff = waiting between restarts (10s → 5 min)
    * Pod Ready = all containers ready | liveness per container
    * Running = alive | Ready = takes traffic → traffic follows Ready

!!! question "Interview points"

    * Readiness vs liveness? → readiness failing removes the Pod from Service endpoints without restart; liveness failing makes the kubelet restart the container
    * Why use a startup probe instead of a long initialDelaySeconds? → boot time varies; startup gives a maximum budget but hands over as soon as the app is up
    * What happens to liveness and readiness while a startup probe runs? → they are disabled until it succeeds
    * Who runs probes? → the kubelet on the Pod's node
    * Probe methods? → exec, httpGet, tcpSocket and grpc
    * Which HTTP codes count as success? → 200 to 399
    * How long until a failing liveness probe restarts a container? → about initialDelaySeconds + failureThreshold × periodSeconds
    * Does a liveness restart create a new Pod? → no, the container restarts in the same Pod with the same IP
    * Who actually restarts the container? → the kubelet, according to the Pod's restartPolicy; the probe only triggers the kill
    * Readiness fails, does RESTARTS increase? → no
    * Pod has two containers and one is not ready, does it get traffic? → no, all containers must be ready
    * Liveness fails for one container in a multi-container Pod? → only that container restarts
    * Why can a tcpSocket probe pass while the app is broken? → it only checks that the port accepts connections
    * Why shouldn't liveness check external dependencies like the database? → a DB outage would restart every Pod; use readiness for dependencies
    * Can successThreshold be 3 on a liveness probe? → no, liveness and startup require 1
