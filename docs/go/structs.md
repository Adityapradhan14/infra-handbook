# Structs

## Why structs

```go
nodeName := "worker-1"
nodeVersion := "v1.29"
nodeReady := true
```

* One node = 3 loose variables → 50 nodes = 150 variables → nothing ties a name to its version
* A **struct** bundles related values of different types under one name → your own custom type

| Type | Holds |
|---|---|
| `int` | one number |
| `string` | one piece of text |
| struct | several **named** values of different types, together |

## Design once, fill many times

```go
type Node struct {
	Name    string
	Version string
	Ready   bool
}
```

* `type Node struct` → "create a new type called `Node`"
* Each line → a **field** → `name type` → spaces, no colons, no commas
* This only designs the **blank form** → no node exists yet
* Think ID card design → every card has the same boxes, different values

```go
w := Node{Name: "worker-1", Version: "v1.29", Ready: true}
```

* `Node{...}` → one **filled** form → `field: value`, separated by commas
* Fields you leave out get their **zero value** → `""`, `0`, `false`

```go
var empty Node
fmt.Printf("%+v\n", empty)   // {Name: Version: Ready:false}
```

## Reading and changing fields → the dot

```go
fmt.Println(w.Name)      // worker-1
w.Version = "v1.30"      // change one field
```

* `w.Status` on a field that doesn't exist → compile error, the program never runs:

```
./main.go:4:42: w.Status undefined (type Node has no field or method Status)
```

## Printing a struct

```go
fmt.Printf("%v\n", w)    // {worker-1 v1.30 true}
fmt.Printf("%+v\n", w)   // {Name:worker-1 Version:v1.30 Ready:true}
fmt.Printf("%T\n", w)    // main.Node
```

* `%v` → values only, in field order
* `%+v` → field names + values → use it when debugging
* `%T` → `main.Node` → type `Node` from package `main`

## Where to declare the type

* Declare `type Node struct` **outside** functions (package level) → every function and every file in the package can use it
* Declared inside a function → only that function sees it → same scope rule as variables
* Order at package level doesn't matter → convention is near the top of the file
* Declare it **once** per package → a second declaration → `Node redeclared in this block`
* A struct **value** (`nodes := ...`) made inside a function stays local to that function → only the **type** is shared

## Capital letters → exported fields

| Field | Visible to |
|---|---|
| `Name` | other packages too (exported) |
| `name` | only its own package |

* Same rule as `math.Pi` vs `math.pi` and `fmt.Println`
* Inside one package, lowercase works fine
* `encoding/json` only sees **exported** fields → lowercase fields are **silently skipped**:

```go
type Node struct{ Name, Version string }
json.Marshal(Node{Name: "worker-1", Version: "v1.31"})
// {"Name":"worker-1","Version":"v1.31"}

type node struct{ name string }
json.Marshal(node{name: "a"})
// {} → no error, just empty
```

* Using the wrong case in a literal → `unknown field Name in struct literal of type Node, but does have name`

## Structs are copied too

```go
func upgrade(n Node) {
	n.Version = "v1.31"      // changes the copy
}

func upgradePtr(n *Node) {
	n.Version = "v1.31"      // changes the real node
}

w := Node{Name: "worker-1", Version: "v1.29"}
upgrade(w)
fmt.Println(w.Version)       // v1.29
upgradePtr(&w)
fmt.Println(w.Version)       // v1.31
```

* Passing a struct → the function gets a photocopy of the **whole** struct → same rule as ints (see [Pointers](pointers.md))
* No error either way → the copy version just silently does nothing

## Pointers to structs

### The dot follows the pointer for you

```go
func upgradePtr(n *Node) {
	(*n).Version = "v1.31"   // full form
	n.Version = "v1.31"      // shortcut → same thing
}
```

* With `*int` you must write `*p` → with a struct pointer, `n.Field` automatically goes through the address
* That's why Go code passes `*Node` everywhere but rarely shows a `*` before fields

### Creating a pointer directly

```go
p := &Node{Name: "worker-2", Version: "v1.29"}
fmt.Printf("%+v\n", p)   // &{Name:worker-2 Version:v1.29 Ready:false}
fmt.Printf("%T\n", p)    // *main.Node
upgradePtr(p)            // no & → p already holds an address
```

* `&Node{...}` → create the node and get its address in one step
* `&{...}` when printed → "pointer to this struct" → fmt follows it and shows the contents
* `*main.Node` → read left to right → **pointer to** · package **main** · type **Node**
* Kubernetes client code uses the same shape → `*v1.Node` = pointer to `Node` from the Kubernetes `v1` package

| Value | `%T` |
|---|---|
| `Node{...}` | `main.Node` |
| `&Node{...}` | `*main.Node` |
| `10` | `int` (built-in → no package name) |
| `&x` | `*int` |

| Symptom | Cause | Fix |
|---|---|---|
| `x.Status undefined (type Node has no field or method Status)` | field doesn't exist or is misspelled | check the struct's field names |
| `unknown field Name in struct literal of type Node, but does have name` | wrong letter case | match the field's exact case |
| `Node redeclared in this block` | type declared twice in the package | keep one declaration |
| JSON output is `{}` | fields are lowercase | capitalise fields to export them |
| function changed a struct but the caller sees no change | function took `Node`, not `*Node` | take `*Node`, pass `&n` |
| `undefined: Node` in a function | type declared inside another function | move it to package level |

!!! tip "Quick revision"

    * `type Node struct { Name string }` → design (spaces, no commas)
    * `Node{Name: "x"}` → one value (colons, commas) · missing fields → zero values
    * `n.Name` → read/write one field
    * `%v` values · `%+v` names + values · `%T` type
    * Capital field = exported → lowercase is invisible to `encoding/json`
    * Structs are copied → take `*Node` to modify · `n.Field` works through the pointer
    * `&Node{...}` → pointer straight away → type `*main.Node`

!!! question "Interview points"

    * What is a struct? → a composite type grouping named fields of possibly different types
    * What is the zero value of a struct? → every field set to its own zero value
    * Difference between `%v` and `%+v`? → `%+v` also prints field names
    * How do you export a struct field? → start its name with a capital letter
    * Why might `json.Marshal` return `{}`? → the struct's fields are unexported (lowercase)
    * Is a struct passed by value or reference? → by value; the function gets a copy
    * How do you let a function modify a struct? → pass a pointer (`*T`) and the address (`&v`)
    * Why can you write `p.Name` when `p` is a pointer? → Go automatically dereferences struct pointers for field access
    * What does `&T{...}` do? → creates a struct value and returns its address
