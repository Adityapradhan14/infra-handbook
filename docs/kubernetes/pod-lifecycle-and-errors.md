# Pod Lifecycle, Restarts & Common Errors

## How a Pod dies (termination)

* Analogy → restaurant closing time → "we're closing" (SIGTERM) → 30 minutes to finish (grace period) → lights off, everyone out (SIGKILL)

### What happens on `kubectl delete pod`

1. API server marks the Pod **Terminating** → sets `deletionTimestamp`
2. Pod removed from **Service endpoints** → no new traffic (happens in parallel with step 3)
3. kubelet runs the **`preStop`** hook (if set)
4. kubelet sends **SIGTERM** to PID 1 of each container → "shut down cleanly"
5. waits up to **`terminationGracePeriodSeconds`** (default **30s**) → counted from the start, includes `preStop`
6. still running → **SIGKILL** → forced, can't be caught
7. kubelet reports the container is gone → API server deletes the Pod object

* Good app → catches SIGTERM → finishes in-flight requests → closes connections → exits quickly
* App ignores SIGTERM → always waits the **full 30s** then SIGKILL
* Common cause → shell as PID 1 (`sh -c "... sleep 3600"`) → `sh` doesn't forward SIGTERM to its child → every delete takes 30s
* Fix → `exec` the real process so it becomes PID 1, or handle signals in the app

```yaml
spec:
  terminationGracePeriodSeconds: 60     # more time for slow shutdowns
  containers:
  - name: web
    image: nginx
    lifecycle:
      preStop:
        exec:
          command: ["sh", "-c", "sleep 5"]   # let endpoints update before shutdown starts
```

### Force delete

```bash
kubectl delete pod mypod --grace-period=0 --force
```

* Removes the Pod **object from the API server immediately** → doesn't wait for the kubelet to confirm
* The container can **still be running on the node** for a while → kubelet cleans it up afterwards
* Like removing a shop from Google Maps → the world thinks it's closed, staff may still be inside
* Use for stuck `Terminating` Pods (e.g. node gone) → dangerous for StatefulSets → a new Pod with the same name/volume may start while the old one still runs

### Exit codes

| Code | Meaning |
|---|---|
| `0` | finished successfully |
| `1` (or other small number) | app error |
| `137` | 128 + 9 → **SIGKILL** → OOMKilled or killed after grace period |
| `143` | 128 + 15 → **SIGTERM** → app exited on the polite signal |

## Restart policies

* Set at **Pod level** (`spec.restartPolicy`) → applies to all containers → kubelet restarts the **container**, same Pod, same node, same IP

| Policy | Restarts when | Default for | Used for |
|---|---|---|---|
| `Always` | container exits for any reason, even exit 0 | Pods, Deployments, StatefulSets, DaemonSets | long-running services |
| `OnFailure` | exit code ≠ 0 | — (allowed in Jobs) | batch work that should retry on failure |
| `Never` | never | — (allowed in Jobs) | one-off tasks, debugging |

* Deployments **only** allow `Always` → a web server should never stay stopped
* Jobs **only** allow `OnFailure` or `Never` → a finished job shouldn't restart forever
* Liveness probe kill counts as a failure → `Always` and `OnFailure` restart it, `Never` leaves it dead
* Restarts use a back-off → 10s → 20s → 40s … max 5 min → STATUS `CrashLoopBackOff` while waiting → reset after 10 min of running fine

```bash
kubectl run oneshot --image=busybox --restart=Never -- sh -c "exit 1"      # Error, stays dead
kubectl run retry   --image=busybox --restart=OnFailure -- sh -c "exit 1"  # restarts → CrashLoopBackOff
kubectl run done    --image=busybox --restart=OnFailure -- sh -c "exit 0"  # Completed, no restart
```

## Jobs

* Runs Pods **until they succeed**, then stops → backups, migrations, reports
* `backoffLimit` (default **6**) → how many failures before the Job gives up → `BackoffLimitExceeded`
* `restartPolicy: OnFailure` → same Pod's container retried | `Never` → **new Pod** for every retry (failed Pods kept for debugging)

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: example-job
spec:
  backoffLimit: 3
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: job-container
        image: busybox
        command: ["echo", "Hello, Kubernetes!"]
```

```bash
kubectl get jobs                     # COMPLETIONS 1/1
kubectl logs job/example-job
```

## Image pull policy

| Policy | Behaviour |
|---|---|
| `Always` | ask the registry every start → pull if the digest changed |
| `IfNotPresent` | use the node's cached image → pull only if missing |
| `Never` | only use the cached image → never pull |

* Not set → Kubernetes picks from the tag →

| Image | Default |
|---|---|
| `nginx:latest` | `Always` |
| `nginx` (no tag = `:latest`) | `Always` |
| `nginx:1.27-alpine` | `IfNotPresent` |

* `Always` doesn't re-download everything → compares the **digest** (fingerprint) → same → nothing downloaded, ~1s
* `Never` + image missing → Pod stays **Pending** with `ErrImageNeverPull` → doesn't crash
* Production → pinned tags (`v1.2.3`) + `IfNotPresent` | dev with `latest` → `Always` | air-gapped / preloaded nodes → `Never`
* Event `Container image ... already present on machine` → nothing pulled

```bash
kubectl get pod <pod> -o jsonpath='{.spec.containers[0].imagePullPolicy}{"\n"}'
```

## Pod phases vs the STATUS column

* **Phase** (`status.phase`) → only 5 values → the big picture

| Phase | Meaning |
|---|---|
| `Pending` | accepted but not all containers created yet → scheduling, image pull, init containers |
| `Running` | bound to a node, all containers created, **at least one** running (or restarting) |
| `Succeeded` | all containers exited 0 and won't restart |
| `Failed` | all containers stopped, at least one failed |
| `Unknown` | API server can't reach the node's kubelet |

* **STATUS column** in `kubectl get pods` → a **reason** kubectl shows → usually the worst container's state → `ContainerCreating`, `CrashLoopBackOff`, `ImagePullBackOff`, `OOMKilled`, `Completed`, `Terminating`, `Init:0/2`
* `Completed` = STATUS text for phase `Succeeded`
* `Terminating` isn't a phase → it's a Pod with `deletionTimestamp` set
* Running ≠ Ready → phase says "alive" | READY column says "can take traffic"

```bash
kubectl get pod <pod> -o jsonpath='{.status.phase}{"\n"}'
```

### Short vs longer Pod

```bash
kubectl run ubuntu-1 --image=ubuntu --restart=Never -- ls         # Pending → ContainerCreating → Completed (too fast to see Running)
kubectl run ubuntu-2 --image=ubuntu --restart=Never -- sleep 5    # Pending → ContainerCreating → Running → Completed
kubectl get pods -w
```

## Common errors

| STATUS | Meaning | First check |
|---|---|---|
| `Pending` (no node) | scheduler can't place it | `describe` events → insufficient CPU/memory, taints, affinity, PVC |
| `ContainerCreating` (stuck) | node is setting up | events → volume mount, CNI, Secret / ConfigMap missing |
| `ErrImagePull` → `ImagePullBackOff` | can't download image | wrong name / tag, private registry without `imagePullSecrets` |
| `ErrImageNeverPull` | policy `Never`, image not on node | load the image or change policy |
| `CrashLoopBackOff` | container keeps exiting | `kubectl logs --previous` → app error, bad command, failed liveness |
| `OOMKilled` | over memory limit | raise limit or fix leak → exit 137 |
| `RunContainerError` / `CreateContainerError` | container couldn't start | bad `command`, missing file, missing ConfigMap key |
| `CreateContainerConfigError` | config missing | Secret / ConfigMap referenced in env doesn't exist |
| `Error` | exited non-zero, no restart | `kubectl logs` |
| `Terminating` (stuck) | can't finish deleting | node down, finalizers → force delete as last resort |

### Debugging order

```bash
kubectl get pods -o wide                    # STATUS, RESTARTS, node
kubectl describe pod <pod>                  # Events at the bottom → the reason, in plain words
kubectl logs <pod>                          # app output
kubectl logs <pod> --previous               # output of the crashed container (before restart)
kubectl logs <pod> -c <container>           # one container in a multi-container Pod
kubectl get events --sort-by=.lastTimestamp
kubectl exec -it <pod> -- sh                # look inside (if it stays up)
```

* CrashLoopBackOff → current container just restarted, its logs may be empty → `--previous` is the one you need

## Cleanup

```bash
kubectl delete ns day22                     # labs ran in their own namespace
kubectl config set-context --current --namespace=default
kubectl get pods,jobs                       # nothing left from the lab
```

!!! tip "Quick revision"

    * Delete → Terminating → out of endpoints → preStop → SIGTERM → wait grace (30s) → SIGKILL
    * App ignores SIGTERM (e.g. `sh` as PID 1) → delete always takes the full grace period
    * Force delete → API object gone now, container may still run on the node
    * 137 = SIGKILL (OOM / grace over) | 143 = SIGTERM
    * restartPolicy → Pod level → `Always` (default, Deployments) | `OnFailure` / `Never` (Jobs)
    * Restart = same Pod, back-off 10s → 5 min → CrashLoopBackOff
    * Job → `backoffLimit` 6 → `Never` = new Pod per retry
    * Pull policy default → `latest` / no tag = Always | pinned tag = IfNotPresent | `Never` + missing = ErrImageNeverPull
    * 5 phases → Pending, Running, Succeeded, Failed, Unknown | STATUS column = reason, not phase
    * Debug → get → describe (events) → logs → logs --previous → exec

!!! question "Interview points"

    * What happens when you delete a Pod? → it is marked Terminating, removed from endpoints, preStop runs, SIGTERM is sent, and after the grace period SIGKILL
    * Default grace period? → 30 seconds, set with terminationGracePeriodSeconds
    * Why does a Pod take 30 seconds to delete? → the main process ignores SIGTERM, often a shell as PID 1 that doesn't forward signals
    * What does force delete do? → removes the Pod object immediately without waiting for the kubelet; the container may still be running
    * Exit code 137 vs 143? → 137 is SIGKILL, often OOM; 143 is a clean exit on SIGTERM
    * Restart policies and defaults? → Always (default, the only one for Deployments), OnFailure and Never (used by Jobs)
    * Does a container restart create a new Pod? → no, the kubelet restarts the container in the same Pod on the same node
    * What is CrashLoopBackOff? → the container keeps exiting and the kubelet waits longer between restarts, up to 5 minutes
    * How do you see why a crashed container died? → kubectl logs --previous and the Last State in describe
    * Default imagePullPolicy? → Always for latest or no tag, IfNotPresent for a specific tag
    * imagePullPolicy Never and the image isn't on the node? → the Pod stays Pending with ErrImageNeverPull
    * Pod phase vs STATUS? → phase is one of five values in status.phase; STATUS is kubectl's display of the most important reason
    * Can a Pod be Running with a crashed container? → yes, Running only needs all containers created and at least one running or restarting
    * ImagePullBackOff, what do you check? → image name and tag, registry access and imagePullSecrets
