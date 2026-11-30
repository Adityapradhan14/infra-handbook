# Node Selector & Node Affinity

## The idea

* By default the scheduler puts a Pod on any node with room and spreads replicas out
* Sometimes a Pod must go to a **specific kind of node** → SSD disks, GPUs, a prod pool, an arm64 node
* **Labels** on nodes describe the node → **nodeSelector / node affinity** on the Pod ask for those labels
* Analogy → hostel → nodes = rooms, labels = signboards on the doors, Pod = student with a wish list, scheduler = warden
* Direction matters:
    * **nodeSelector / node affinity** → the **Pod pulls** itself toward nodes ("I want this room")
    * **Taints** → the **node pushes** Pods away ("keep out") → see [Taints & Tolerations](taints-and-tolerations.md)

## How the scheduler decides

* Step 1 → **Filter** (hard rules) → drop nodes the Pod is not allowed on → `nodeSelector`, required affinity, untolerated `NoSchedule` / `NoExecute` taints, not enough CPU / memory
* Step 2 → **Score** (soft rules) → rank what's left → preferred affinity weights, spreading replicas, free resources, image already on the node
* Highest total score wins
* No node passes the filter → Pod stays **Pending**

## Node labels

```bash
kubectl get nodes --show-labels
kubectl get nodes -L storage,env                         # extra column per key → cleaner
kubectl label nodes my-new-cluster-worker storage=ssd    # add
kubectl label nodes my-new-cluster-worker storage=nvme --overwrite   # change
kubectl label nodes my-new-cluster-worker storage-       # remove (trailing -)
```

* A label does nothing by itself → it only matters when a Pod asks for it
* Every node already has built-in labels → `kubernetes.io/hostname`, `kubernetes.io/os`, `kubernetes.io/arch`
* Cloud nodes get more from the provider → `topology.kubernetes.io/zone`, `node.kubernetes.io/instance-type`, node group / node pool name
* In real clusters labels come from node group config, Karpenter or Terraform → not hand-typed `kubectl label`

## nodeSelector

```yaml
spec:
  template:
    spec:
      nodeSelector:            # under the Pod spec → in a Deployment: spec.template.spec
        storage: ssd
        env: prod
      containers:
        - name: nginx
          image: nginx
```

* Exact `key: value` match only
* Several labels → the node must have **all** of them (AND)
* No node matches → **Pending**

### Limits

| Can't do | Example |
|---|---|
| OR | storage is ssd **or** hdd |
| NOT | env is anything except dev |
| Key only | any node that has a `gpu` label |
| Soft rule | prefer ssd, but run elsewhere if needed |

* All of these → node affinity

## Indentation trap

```yaml
# ✗ wrong → spec at the same level as template → error: unknown field "spec.spec"
  template:
    metadata:
      labels:
        app: app1
  spec:
    nodeSelector: ...

# ✓ right → Pod spec inside template, next to template.metadata
  template:
    metadata:
      labels:
        app: app1
    spec:
      nodeSelector: ...
```

* `spec` → Deployment spec (replicas, selector, template)
* `spec.template.metadata` → Pod labels
* `spec.template.spec` → Pod spec (nodeSelector, affinity, tolerations, containers)
* Avoid hand-typing the skeleton → generate it, then add only the affinity block:

```bash
kubectl create deploy na-deploy --image=nginx --replicas=3 --dry-run=client -o yaml > na.yaml
kubectl explain pod.spec.affinity.nodeAffinity --recursive
```

## Node affinity

* nodeSelector with operators, AND / OR logic and soft rules
* Lives at `spec.affinity.nodeAffinity` of the Pod

### Two types

| Type | Step | Behaviour |
|---|---|---|
| `requiredDuringSchedulingIgnoredDuringExecution` | Filter | Hard → only matching nodes → none match = Pending |
| `preferredDuringSchedulingIgnoredDuringExecution` | Score | Soft → matching nodes get bonus points → still schedules elsewhere |

* Reading the long names:
    * `DuringScheduling` → checked when the Pod is placed
    * `IgnoredDuringExecution` → label changes later do **not** evict running Pods

### Required

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: storage
                operator: In
                values:
                  - ssd
  containers:
    - name: nginx
      image: nginx
```

* Same result as `nodeSelector: {storage: ssd}` → but now operators are available

### Operators

| Operator | Matches when | `values` |
|---|---|---|
| `In` | Label value is one of the list | 1 or more |
| `NotIn` | Label value is not in the list | 1 or more |
| `Exists` | Node has the key, any value | none (error if given) |
| `DoesNotExist` | Node doesn't have the key | none |
| `Gt` | Label value as integer > the number | exactly 1 |
| `Lt` | Label value as integer < the number | exactly 1 |

* `NotIn` and `DoesNotExist` also match nodes with **no such label** → `env NotIn [dev]` passes a node with no `env` at all → add `env Exists` if the label must be there
* `Gt` / `Lt` compare the **label text you set** (`cpu=8`) → not the node's real CPU or disk → value written as a string (`"4"`), parsed as integer
* `Gt` / `Lt` on a missing or non-integer label (`disk=500Gi`) → no match
* `Gt 4` → 4 itself fails
* No separate "node anti-affinity" → avoid nodes with `NotIn` / `DoesNotExist`, or with taints

### All operators together

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: storage
              operator: In
              values: ["ssd", "hdd"]
            - key: env
              operator: NotIn
              values: ["dev"]
            - key: high-memory
              operator: Exists
            - key: dedicated
              operator: DoesNotExist
            - key: cpu
              operator: Gt
              values: ["4"]
            - key: disk
              operator: Lt
              values: ["500"]
```

* One term → all six must pass (AND)
* Passes → `storage=ssd high-memory=true cpu=8 disk=256` (no `env`, no `dedicated`)
* Fails → `env=dev` | `cpu=4` | `dedicated=team-a` | `disk=500Gi`

## AND vs OR

```yaml
nodeSelectorTerms:              # list of terms        → OR  (any one term is enough)
  - matchExpressions:           # list of expressions  → AND (every one must pass)
      - key: storage
        operator: In
        values: [ssd, hdd]      # list of values (In)  → OR  (label equals any one)
```

* Values are OR because a node has only **one** value per key → `storage` can't be ssd and hdd at once
* With `NotIn` → `NotIn [ssd, hdd]` = neither ssd nor hdd

### AND → two expressions in one term

```yaml
nodeSelectorTerms:
  - matchExpressions:
      - key: storage
        operator: In
        values: ["ssd"]
      - key: env
        operator: In
        values: ["prod"]
```

* storage=ssd **and** env=prod

### OR on the same key → two values

```yaml
      - key: storage
        operator: In
        values: ["ssd", "hdd"]
```

* storage=ssd **or** storage=hdd

### OR across different keys → two terms

```yaml
nodeSelectorTerms:
  - matchExpressions:
      - key: storage
        operator: In
        values: ["ssd"]
  - matchExpressions:
      - key: env
        operator: In
        values: ["prod"]
```

* storage=ssd **or** env=prod

### Reading any affinity block

* Each `- matchExpressions:` dash → a new term → OR
* Each `- key:` dash inside a term → one more condition → AND
* Each dash under `values:` → one more option → OR
* Common mistake → second `- key:` indented under the first one's `values` → it becomes a list item, not a condition

## Preferred affinity and weights

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: storage
              operator: In
              values: ["ssd", "hdd"]
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 10
        preference:
          matchExpressions:
            - key: storage
              operator: In
              values: ["ssd"]
      - weight: 5
        preference:
          matchExpressions:
            - key: storage
              operator: In
              values: ["hdd"]
```

* Filter → only ssd or hdd nodes allowed
* Score → ssd node +10, hdd node +5
* Meaning → must be ssd or hdd, prefer ssd, hdd is the fallback
* `weight` → 1–100 → only relative values matter between your preferences
* A node matching several preferences → weights are added

### Why not every Pod lands on the preferred node

* Preferred affinity is **one score among many** → the scheduler also scores spreading replicas, free CPU / memory, image already present
* As Pods pile onto the ssd node its spreading and resource scores drop → at some point the hdd node's total is higher
* Real run → 10 replicas → 7 on the ssd worker, 3 on the hdd worker → plenty of free resources, spreading did it
* preferred = "mostly here" | need a guarantee → required
* Without the ssd node (label removed) → all Pods go to hdd → the fallback works

### Required + nodeSelector together

* Both set on one Pod → the node must satisfy **both**

## After the Pod is placed

| Change made later | Running Pods |
|---|---|
| Label removed / changed | Stay → `IgnoredDuringExecution` |
| `nodeSelector` label removed | Stay → nodeSelector is not re-checked either |
| `NoSchedule` taint added | Stay |
| `NoExecute` taint added | **Evicted** unless tolerated |

* Rules are re-applied only when a Pod is recreated → `kubectl rollout restart deploy <name>` → new Pods may go Pending
* `kubectl scale` or changing `replicas` → same Pod template → old Pods kept, only new ones scheduled (same Pod-template hash)
* Changing anything under `template:` → new hash → rolling update → every Pod rescheduled with the new rules

## Taints vs node affinity → why you need both

| | nodeSelector / affinity | Taints / tolerations |
|---|---|---|
| Set on | Pod | Taint on node, toleration on Pod |
| Logic | Pull ("go here") | Push ("stay away") |
| Guarantees Pod lands on the node | Yes (required) | No → a toleration only allows |
| Keeps other Pods off the node | No | Yes |
| Overrides the other | No | No |

### Scenario

| Node | Label | Taint |
|---|---|---|
| Node1 | `storage=ssd` | `storage=ssd:NoSchedule` |
| Node2 | `storage=hdd` | none |

| Pod | Node1 | Node2 | Result |
|---|---|---|---|
| Toleration only | ✓ tolerated | ✓ untainted | Can land on Node2 (HDD) → toleration doesn't pull |
| Affinity `storage=ssd` only | ✗ taint not tolerated | ✗ label doesn't match | **Pending** → affinity doesn't open taints |
| Nothing | ✗ taint | ✓ | Always Node2 → fine unless it needed SSD |
| Toleration + affinity | ✓ | ✗ label | **Always Node1** ✓ |

* Exam favourite → affinity matches Node1's label but the Pod is still Pending → the filter checks taints **and** affinity, both must pass
* Toleration + affinity → the right Pods go to Node1
* Taint → random Pods without the toleration can't take Node1's space

### Dedicated nodes recipe

```bash
kubectl taint nodes my-new-cluster-worker storage=ssd:NoSchedule
kubectl label nodes my-new-cluster-worker storage=ssd
```

```yaml
spec:
  tolerations:
    - key: "storage"
      operator: "Equal"
      value: "ssd"
      effect: "NoSchedule"
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: storage
                operator: In
                values: ["ssd"]
```

* Taint = push others away | toleration = permission | affinity = pull mine in
* Same pattern for GPU pools → taint GPU nodes, ML Pods get toleration + affinity on a GPU label (`nvidia.com/gpu.product`)

## Pod affinity & anti-affinity

* Node affinity looks at **node labels** → Pod affinity / anti-affinity look at **other Pods' labels** on the node

| | Question it answers | Use |
|---|---|---|
| Node affinity | Which nodes can I run on? | Hardware, pools, zones |
| Pod affinity | Put me **near** Pods X | Chatty services → web next to cache |
| Pod anti-affinity | Keep me **away** from Pods X | HA → one replica per node / zone |

### Anti-affinity → one replica per node

```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: app1
        topologyKey: kubernetes.io/hostname
```

* "Don't put me on a node already running a Pod with `app=app1`" → includes my own replicas

### Pod affinity → next to another app

```yaml
affinity:
  podAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: cache
        topologyKey: kubernetes.io/hostname
```

### topologyKey

* A **node label key** that defines "the same place" → nodes with the same value form one group
* `kubernetes.io/hostname` → same place = same node
* `topology.kubernetes.io/zone` → same place = same zone → anti-affinity = one replica per zone

### Required vs preferred

* Required anti-affinity + 2 schedulable workers + 3 replicas → 2 run, **1 Pending** (the control plane is tainted)
* Preferred → spreads as much as possible, then stacks the rest → safer for most apps

```yaml
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: app1
          topologyKey: kubernetes.io/hostname
```

* Modern alternative for spreading → `topologySpreadConstraints` → more precise ("max 1 Pod difference between zones")

## What's used in real clusters

* Constantly → nodeSelector / required affinity on cloud labels (arch, zone, instance type, node group, spot vs on-demand) | taint + toleration + affinity for dedicated pools | `In`, `NotIn`, `Exists`
* Often → Pod anti-affinity / topologySpreadConstraints for HA
* Sometimes → preferred affinity → "prefer spot, fall back to on-demand"
* Rarely → `Gt` / `Lt` → placement by resources is done with requests / limits, not numeric labels

## Debugging a Pending Pod

```bash
kubectl describe po <pod> | tail -5
# 0/3 nodes are available: 1 node(s) didn't match Pod's node affinity/selector,
#   1 node(s) had untolerated taint {storage: ssd}, 1 node(s) had untolerated taint {node-role.kubernetes.io/control-plane: }.
kubectl get nodes -L storage,env
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
```

* `didn't match Pod's node affinity/selector` → label missing or wrong value → check labels
* `untolerated taint` → node matched but the taint blocked it → add the toleration
* `didn't match pod anti-affinity rules` → every node already has a matching Pod

## Lab: nodeSelector

```bash
kubectl label nodes my-new-cluster-worker storage=ssd
kubectl create deploy ns-deploy --image=nginx --replicas=3 --dry-run=client -o yaml > ns.yaml
# add under spec.template.spec:
#   nodeSelector:
#     storage: ssd
kubectl apply -f ns.yaml
kubectl get po -l app=ns-deploy -o wide      # all on my-new-cluster-worker
kubectl delete -f ns.yaml
```

## Lab: preferred affinity

```bash
kubectl label nodes my-new-cluster-worker storage=ssd
kubectl label nodes my-new-cluster-worker2 storage=hdd
kubectl get nodes -L storage
kubectl apply -f na-preferred.yaml           # required ssd|hdd + preferred ssd 10 / hdd 5
kubectl scale deploy preferred-na-deploy --replicas=10
kubectl get po -o wide                       # most on worker, some on worker2
kubectl delete -f na-preferred.yaml
kubectl label nodes my-new-cluster-worker storage-
kubectl apply -f na-preferred.yaml
kubectl get po -o wide                       # all on worker2 → fallback
kubectl delete -f na-preferred.yaml
```

## Lab: taint + affinity

```bash
kubectl label nodes my-new-cluster-worker storage=ssd
kubectl taint nodes my-new-cluster-worker storage=ssd:NoSchedule
kubectl label nodes my-new-cluster-worker2 storage=hdd
```

* Apply 4 Deployments → toleration only, affinity only, nothing, both
* Predict each one with the scenario table **before** `kubectl get po -o wide`
* Affinity-only stays Pending → read `describe` → add the toleration → it schedules on worker

## Lab: pod anti-affinity

* Deployment with `app: app1`, 3 replicas, required anti-affinity on `kubernetes.io/hostname`
* `kubectl get po -o wide` → one per worker, one Pending → `describe` the Pending one

## Cleanup

```bash
kubectl delete deploy --all                  # only in a lab cluster
kubectl label nodes my-new-cluster-worker storage- env- high-memory- cpu- disk-
kubectl label nodes my-new-cluster-worker2 storage- env-
kubectl taint nodes my-new-cluster-worker storage-
kubectl get nodes -L storage,env
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints   # only the control-plane taint left
```

!!! tip "Quick revision"

    * Labels describe nodes → nodeSelector / affinity pull Pods to them → taints push Pods away
    * Scheduler → filter (hard rules) then score (soft rules)
    * nodeSelector → exact match, all labels must match, no OR / NOT / soft rules
    * required affinity = filter → none match = Pending | preferred = score → weight 1–100, added up
    * preferred never guarantees placement → spreading and resources also score
    * Terms → OR | expressions in a term → AND | values with `In` → OR
    * `NotIn` / `DoesNotExist` match nodes without the label | `Exists` / `DoesNotExist` take no values
    * `Gt` / `Lt` → one integer value, compares label text not real hardware
    * nodeSelector + affinity together → both must pass
    * `IgnoredDuringExecution` → label changes never evict → only a `NoExecute` taint evicts
    * Toleration allows, affinity pulls, taint blocks → dedicated nodes need taint + toleration + affinity
    * Affinity doesn't override taints → matching label + untolerated taint = Pending
    * Pod (anti-)affinity → based on other Pods' labels | `topologyKey` = what counts as the same place
    * Required anti-affinity with more replicas than nodes → extra Pods Pending

!!! question "Interview points"

    * What is nodeSelector? → a Pod field that schedules the Pod only on nodes having all the given key=value labels
    * Limitations of nodeSelector? → exact match only, no OR, no NOT, no key-only match and no soft preference
    * What is node affinity? → a more expressive nodeSelector with operators, AND/OR logic and required or preferred rules
    * Required vs preferred node affinity? → required is a hard filter and the Pod stays Pending if no node matches; preferred adds weighted score and the Pod can still run elsewhere
    * What does IgnoredDuringExecution mean? → rules are checked only at scheduling; changing node labels later does not evict running Pods
    * How are AND and OR expressed in node affinity? → multiple nodeSelectorTerms are ORed, multiple matchExpressions inside one term are ANDed, multiple values with In are ORed
    * Which operators does node affinity support? → In, NotIn, Exists, DoesNotExist, Gt and Lt
    * Does NotIn match a node without that label? → yes, NotIn and DoesNotExist both match nodes that don't have the key
    * Do Gt and Lt read the node's real CPU or memory? → no, they compare an integer label value; real resources are handled by requests and limits
    * Why did Pods land on the lower-weight node with preferred affinity? → preferred weight is only one score; spreading and resource scores also count and can outweigh it
    * nodeSelector and node affinity on the same Pod? → both must be satisfied
    * Difference between node affinity and taints? → affinity is set on the Pod and attracts it to nodes; a taint is set on the node and repels Pods without a toleration
    * Does a toleration force a Pod onto the tainted node? → no, it only permits it; affinity or nodeSelector is needed to attract it
    * Pod has affinity for a node's label but stays Pending, why? → the node also has a taint the Pod doesn't tolerate; affinity doesn't override taints
    * How do you dedicate nodes to a workload? → taint and label the nodes, give the workload a matching toleration and node affinity
    * Pod affinity vs node affinity? → node affinity uses node labels; Pod affinity and anti-affinity place Pods based on labels of other Pods already on a node
    * What is topologyKey? → a node label key that defines the domain for Pod affinity, such as hostname for per-node or zone for per-zone
    * Required Pod anti-affinity with more replicas than nodes? → the extra replicas stay Pending
    * How do you spread replicas across zones? → Pod anti-affinity with the zone topologyKey or topologySpreadConstraints
