# Arrays & Slices

## Arrays → fixed size

```go
nodes := [3]string{"worker-1", "worker-2", "control-plane"}
fmt.Println(nodes)       // [worker-1 worker-2 control-plane]
fmt.Println(nodes[0])    // worker-1
fmt.Println(len(nodes))  // 3
nodes[1] = "worker-9"    // change in place
```

* `[3]string` → exactly 3 strings → the size is **part of the type** → `[3]string` and `[4]string` are different types
* Index starts at **0** → last index is always `len - 1`
* Printed with square brackets and spaces → no commas, no quotes
* Unset slots get the zero value → `var a [3]int` → `[0 0 0]`

### What arrays can't do

```go
fmt.Println(nodes[3])
// invalid argument: index 3 out of bounds [0:3]

nodes = append(nodes, "worker-3")
// invalid append: argument must be a slice; have nodes (variable of type [3]string)
```

* `[0:3]` → valid indexes start at 0 and stop **before** 3 → 0, 1, 2
* Fixed size known at compile time → Go catches a bad constant index **before running**
* No growing → `append` only works on slices
* Wording varies by Go version (older versions: `first argument to append must be a slice; have …`)
* Real code rarely uses arrays → you usually don't know the count in advance (e.g. how many nodes a cluster has)

## Slices → growable lists

```go
versions := []string{"v1.29", "v1.30", "v1.30"}
//          ↑ empty [] = slice   ·   [3] = array
```

* Read, write, `len` → exactly like arrays
* Can grow with `append`

```go
versions = append(versions, "v1.32")
names = append(names, "a", "b", "c")   // several at once
```

* **Always assign back** → `x = append(x, …)` → `append` returns the (possibly new) list

### Out of range → a runtime panic

```go
s := []string{"v1.1", "v2.2", "v3.3", "v4.4"}
fmt.Println(s[10])
```

```
panic: runtime error: index out of range [10] with length 4
```

| | Array `a[3]` | Slice `s[10]` |
|---|---|---|
| Fails at | compile time | run time → lines before it already ran |
| Why | size fixed and known | length only known while running |
| Message | `index 3 out of bounds [0:3]` | `panic: ... index out of range [10] with length 4` |

* Guard with `len(s) > 0` before `s[0]`, or loop with `range` → it never goes out of range

## Slicing → part of a list

```go
v := []string{"v1.1", "v2.2", "v3.3", "v4.4"}
//    index:     0       1       2       3

v[0:2]   // [v1.1 v2.2]
v[:3]    // [v1.1 v2.2 v3.3]   → start defaults to 0
v[2:]    // [v3.3 v4.4]        → end defaults to len
v[1:2]   // [v2.2]
v[:]     // everything
```

* `[start:end]` → from `start` up to **before** `end`
* Item count → `end - start`

### A slice of a slice shares the same boxes

```go
n := v[1:2]
n[0] = "CHANGED"
fmt.Println(n)   // [CHANGED]
fmt.Println(v)   // [v1.1 CHANGED v3.3 v4.4]
```

```
v:  [ v1.1 | v2.2 | v3.3 | v4.4 ]
              ↑
n:           [0]   ← n's box 0 IS v's box 1
```

* A slice is a **window** onto an underlying array → slicing makes a new window, not a copy
* Like a shared doc → two people, one document → an edit through either shows in both

| Operation | Copy or shared? |
|---|---|
| passing an int or struct to a function | copy |
| `v` in `for _, v := range s` | copy |
| `n := s[1:3]` | shared |

## Empty slices and nil

```go
var a []string               // declared, never created
b := make([]string, 0)       // created, just empty

fmt.Println(a, len(a), a == nil)   // [] 0 true
fmt.Println(b, len(b), b == nil)   // [] 0 false
```

* `a` → **no folder at all** → `nil`
* `b` → **an empty folder** exists → not nil
* Both print `[]`, have `len` 0, and are **safe** → `append`, `range`, `len` all work (unlike a nil pointer)
* Check emptiness with `len(x) == 0` → `x == nil` misses `b`
* Where it shows → JSON → nil slice → `null`, empty slice → `[]`

## make → slots ready in advance

```go
c := make([]string, 3)
fmt.Println(c, len(c))     // [  ] 3   → three empty strings
fmt.Printf("%q\n", c)      // ["" "" ""]
c[0] = "worker-1"          // fill by position
```

* `make([]T, n)` → n slots exist from the start, each holding the zero value
* `%q` → quotes strings → makes empty strings visible
* `var s []string` then `s[0] = "a"` → `panic: runtime error: index out of range [0] with length 0` → no slot 0 yet

### The make + append trap

```go
e := make([]string, 3)
e = append(e, "worker-1")
fmt.Printf("%q %d\n", e, len(e))   // ["" "" "" "worker-1"] 4
```

* `append` **always adds at the end** → it never fills empty slots

| Started with | Fill with |
|---|---|
| `make([]T, n)` → slots exist | position → `s[i] = …` |
| `var s []T` → no slots | `append` |
| known item count, filling with append | `make([]T, 0, n)` |

## len vs cap

* `len` → items **in** the list
* `cap` → how many fit before Go needs a bigger underlying array

```go
g := make([]string, 3, 5)   // len 3, cap 5
fmt.Println(len(g), cap(g)) // 3 5
g = append(g, "x")          // 4 5   → uses spare room
g = append(g, "y")          // 5 5   → full
g = append(g, "z")          // 6 10  → grew
```

* `make([]T, len, cap)` → cap defaults to len if omitted
* When full, `append`:
    1. allocates a bigger array → roughly double for small slices (less for big ones)
    2. copies the existing items
    3. adds the new one
    4. returns the slice pointing at the **new** array → why `s = append(s, …)` is mandatory
* Doubling keeps most appends cheap → copying happens only occasionally
* You never manage cap by hand → pre-sizing (`make([]Node, 0, 100)`) just avoids repeated copying when the count is roughly known

| Symptom | Cause | Fix |
|---|---|---|
| `index 3 out of bounds [0:3]` | array index ≥ length | last index is `len - 1` |
| `invalid append: argument must be a slice; have ... [3]string` | `append` on an array | use a slice `[]T` |
| `panic: ... index out of range [10] with length 4` | slice index ≥ length at run time | check `len` first or use `range` |
| `panic: ... index out of range [0] with length 0` | assigning by index into a nil/empty slice | `append`, or `make([]T, n)` first |
| `append` "didn't work" | result not assigned back | `s = append(s, x)` |
| Blank items at the start of a list | `make([]T, n)` followed by `append` | fill by index, or `make([]T, 0, n)` |
| Changing one slice changed another | both slice the same array | expected → copy if you need independence |
| JSON shows `null` instead of `[]` | nil slice | initialise with `make([]T, 0)` or `[]T{}` |

!!! tip "Quick revision"

    * `[3]T` array → fixed, rare · `[]T` slice → growable, normal
    * Index 0 to `len-1` · array mistakes → compile error · slice mistakes → panic
    * `s = append(s, a, b)` → always assign back
    * `s[a:b]` → from a, before b · count = b − a · shares the same boxes
    * `var s []T` → nil, safe · check empty with `len(s) == 0`
    * `make([]T, n)` → n zero slots, fill by index · `append` adds after them
    * `cap` grows automatically (≈ doubling) when full

!!! question "Interview points"

    * Difference between an array and a slice? → an array has a fixed size that's part of its type; a slice is a growable view over an array
    * Why must you write `s = append(s, x)`? → append may allocate a new underlying array and returns the updated slice
    * What does `s[1:3]` contain? → elements at index 1 and 2
    * Does slicing copy the data? → no, the new slice shares the underlying array
    * What is a nil slice and is it safe? → a slice with no underlying array; len, range and append all work on it
    * Difference between a nil slice and an empty slice? → nil has no array (== nil is true); empty has one with zero length; JSON gives null vs []
    * Difference between len and cap? → len is the number of elements; cap is how many fit before reallocation
    * What happens when append exceeds cap? → Go allocates a larger array (about double for small slices), copies, then appends
    * Out-of-range index on a slice → compile error or panic? → a runtime panic
