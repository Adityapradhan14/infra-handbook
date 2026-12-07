# Kubernetes

Notes on Kubernetes, written while working through the CKA course on a local `kind` cluster. They start with why Kubernetes exists and how a cluster is built, then the YAML and objects everything is written in, how a real app is split into tiers and microservices, and how Services connect them (and how to debug them when they don't), the imperative commands used to generate manifests and test from inside the cluster, how namespaces split one cluster, and how Pods are placed on nodes (manual scheduling, static Pods, taints and tolerations, node selectors and affinity), how requests and limits share a node's CPU and memory, how HPA and VPA scale workloads, how several containers share one Pod, how Pods start, restart and die (and the errors you see along the way), and how health probes tell Kubernetes whether an app is booted, ready and alive, then go one layer deeper each chapter: what really happens on `kubectl apply`, how a Pod becomes a Linux process, how etcd stays consistent, and how access control and extensions work.

<div class="ih-chapters" markdown>

1. [Why Kubernetes](why-kubernetes.md)
    Docker's limits, desired state and reconciliation, Kubernetes vs Swarm, Compose, ECS
2. [Architecture](architecture.md)
    Control plane, worker nodes, API server, scheduler, controllers, kubelet, CRI/CNI/CSI
3. [YAML, Manifests & Objects](yaml-and-manifests.md)
    Imperative vs declarative, YAML types, spec vs status, `apiVersion` and API groups
4. [Pods, ReplicaSets & Deployments](pods-replicasets-deployments.md)
    Nodes vs Pods, selectors, RC vs RS, rolling updates, change-cause, rollbacks
5. [kind, kubeconfig & Contexts](kind-and-kubeconfig.md)
    Local clusters, pinned node images, `~/.kube/config`, `use-context` vs `set-context`
6. [Three-Tier & Microservices](three-tier-and-microservices.md)
    Monolith vs three-tier vs microservices, middleware, where databases run, StatefulSets
7. [Services](services.md)
    ClusterIP, NodePort, LoadBalancer, ExternalName, `port` vs `targetPort` vs `nodePort`, DNS and iptables step by step
8. [Debugging Services & DNS](debugging-services.md)
    Debugging method, checklist, CoreDNS not Ready, kube-proxy CrashLoopBackOff, wrong `targetPort`
9. [Imperative Commands](imperative-commands.md)
    `--dry-run`, generating Deployments and Services, `containerPort`, fixed `nodePort`, labels, test Pods, Pod DNS
10. [Namespaces](namespaces.md)
    Built-ins, namespaced vs cluster-scoped, `-n`/`-A`, cross-namespace DNS, not isolation, default namespace, quotas
11. [Manual Scheduling & Static Pods](manual-scheduling-and-static-pods.md)
    `nodeName`, bypassing taints, the control plane as a node, static Pods, mirror Pods
12. [Taints & Tolerations](taints-and-tolerations.md)
    Effects, `Equal` vs `Exists`, `tolerationSeconds`, filter vs score, dedicated nodes, Pending debugging
13. [Node Selector & Affinity](node-selector-and-affinity.md)
    Node labels, required vs preferred, operators, AND/OR, weights, taints vs affinity, Pod anti-affinity
14. [Requests, Limits & LimitRange](requests-limits-limitrange.md)
    CPU throttling vs OOMKilled, eviction, QoS classes, resource types, cgroups, Metrics Server, LimitRange
15. [Autoscaling (HPA & VPA)](autoscaling-hpa-vpa.md)
    Horizontal vs vertical, HPA formula, requests and metrics APIs, custom metrics, VPA modes and components
16. [Multi-Container Pods](multi-container-pods.md)
    Shared network and volumes, init containers, sidecar, ambassador, adapter, native sidecars
17. [Pod Lifecycle, Restarts & Errors](pod-lifecycle-and-errors.md)
    SIGTERM and grace period, force delete, restart policies, Jobs, image pull policy, phases vs STATUS, debugging
18. [Health Probes](health-probes.md)
    Startup, readiness, liveness, exec/HTTP/TCP/gRPC, timing math, multi-container behaviour
19. [From kubectl apply to Running Pod](deployment-workflow.md)
    Each component's step, watching events, Pending vs CrashLoopBackOff
20. [Container Runtime Internals](container-runtime.md)
    Namespaces, cgroups, requests vs limits, `containerd`, `runc`, dockershim
21. [etcd & Raft](etcd-and-raft.md)
    Key-value store, WAL, Secrets are base64, leader election, quorum
22. [REST, gRPC & Protobuf](rest-grpc-protobuf.md)
    How components talk, `.proto` files, where Kubernetes uses each
23. [RBAC & Request Flow](rbac.md)
    Authentication, authorization, Roles and bindings, `kubectl auth can-i`
24. [Webhooks, CRDs & Operators](webhooks-crds-operators.md)
    Mutating vs validating admission, custom resources, controllers

</div>
