# Maps

## Why maps

```go
names    := []string{"worker-1", "worker-2"}
versions := []string{"v1.29", "v1.30"}
```

* Two slices kept in sync by position → to find worker-2's version you loop and match the name
* A **map** stores **key → value** pairs → look up a value directly by its key
* Think contacts list → look up a name (key), get the number (value) → no scrolling

| | Slice | Map |
|---|---|---|
| Look up by | position (`s[0]`) | key (`m["worker-1"]`) |
| Order | kept | **no order** |
| Duplicates | allowed | key is unique → writing again overwrites |

## Creating a map

```go
versions := map[string]string{
	"worker-1": "v1.29",
	"worker-2": "v1.30",       // trailing comma required
}

counts := make(map[string]int)  // empty, ready to write
```

* `map[KeyType]ValueType` → `map[string]string` = string keys, string values
* Literal `{ key: value, }` → or `make(...)` for an empty map
* Key type must be comparable (`string`, `int`, `bool`, structs of those) → not slices, maps or functions

## Read, write, delete, length

```go
fmt.Println(versions["worker-1"])   // v1.29 → read
versions["worker-3"] = "v1.28"      // key missing → ADDS it
versions["worker-1"] = "v1.30"      // key exists → OVERWRITES it
delete(versions, "worker-2")        // remove → no error if the key isn't there
fmt.Println(len(versions))          // number of keys
```

* **Writing to a missing key adds it** → same syntax for add and update
* `delete` on a missing key → does nothing, no error

## Missing keys and the `ok` check

```go
v := counts["v1.27"]        // key not there → 0 (zero value), no error
v, ok := counts["v1.27"]    // 0 false
```

* Reading a missing key → returns the **zero value** of the value type → `0`, `""`, `false`
* Problem → can't tell "missing" from "stored a zero"
* **Comma-ok** → second result `ok` is `true` if the key exists

```go
if v, ok := versions["worker-9"]; ok {
	fmt.Println("found", v)
} else {
	fmt.Println("no such node")
}
```

## Counting with a map

```go
counts := make(map[string]int)
for _, w := range strings.Fields("v1.30 v1.29 v1.30 v1.28") {
	counts[w]++
}
fmt.Println(counts)   // map[v1.28:1 v1.29:1 v1.30:2]
```

* `strings.Fields` → splits text on spaces into a `[]string`
* `counts[w]++` on a new word → read gives 0 → +1 → writes 1 → key created
* Like tally marks → first time you see a name, start a new row

## Looping → `range`

```go
for name, ver := range versions {
	fmt.Println(name, ver)
}
```

* `range` on a map → **key, value** (not index, value)
* **Order is random** and changes between runs → never rely on it
* Need sorted output → collect keys into a slice, sort it, then loop
* `fmt.Println(m)` prints keys sorted → only for display, the map itself has no order

## nil map vs empty map

```go
var m map[string]int   // nil map
fmt.Println(m == nil, len(m), m["x"])   // true 0 0 → reading is fine
m["a"] = 1             // panic
```

```
panic: assignment to entry in nil map
```

* `var m map[K]V` → **nil** → reading works, writing panics
* Fix → create it first → `make(map[K]V)` or a literal `map[K]V{}`

## Maps are references

```go
m := map[string]int{"a": 1}
m2 := m
m2["a"] = 99
fmt.Println(m["a"])   // 99
```

* Assigning or passing a map → copies a **handle** to the same data → changes are seen everywhere
* Unlike arrays and structs, which copy their values

## Map of structs

```go
type NodeInfo struct {
	Version string
	Ready   bool
}

nodes := map[string]NodeInfo{
	"worker-1": {Version: "v1.29", Ready: true},
}

nodes["worker-1"].Version = "v1.30"   // compile error
```

```
cannot assign to struct field nodes["worker-1"].Version in map
```

* A map value isn't addressable → you can't change one field in place
* Fix → copy out, change, put back:

```go
n := nodes["worker-1"]
n.Version = "v1.30"
nodes["worker-1"] = n
```

* Or store pointers → `map[string]*NodeInfo` → `nodes["worker-1"].Version = "v1.30"` works

| Symptom | Cause | Fix |
|---|---|---|
| `panic: assignment to entry in nil map` | wrote to a `var m map[K]V` | `m := make(map[K]V)` |
| Got `0` / `""` for a key you never stored | missing key returns the zero value | `v, ok := m[k]` |
| `cannot assign to struct field m[k].F in map` | changed a field of a struct stored by value | copy out, change, store back, or use `*T` values |
| Output order differs each run | map iteration is random | sort the keys first |
| `syntax error: unexpected newline in composite literal` | missing comma after the last pair | add the trailing comma |
| Changed a map in a function and the caller sees it | maps share data | copy into a new map if you need isolation |

!!! tip "Quick revision"

    * `map[K]V` → key → value · keys unique · no order
    * Create with a literal or `make` · `var m map[K]V` is nil → read OK, write panics
    * `m[k] = v` adds or overwrites · `delete(m, k)` · `len(m)`
    * Missing key → zero value · `v, ok := m[k]` to check
    * `counts[w]++` → count anything
    * `for k, v := range m` → random order
    * Maps are shared, not copied
    * Struct values in a map → copy out, change, put back

!!! question "Interview points"

    * What does reading a missing key return? → the zero value of the value type, without an error
    * How do you check whether a key exists? → the comma-ok form, `v, ok := m[k]`
    * What happens when you write to a nil map? → it panics with "assignment to entry in nil map"
    * Is map iteration ordered? → no, Go randomises it; sort the keys for stable output
    * Are maps passed by value? → the map header is copied but it points to the same data, so changes are visible to the caller
    * Why can't you assign to `m[k].Field`? → map elements aren't addressable; copy the struct out, modify it and store it back
    * Can a slice be a map key? → no, keys must be comparable
    * Is a map safe for concurrent writes? → no, use a mutex or sync.Map
