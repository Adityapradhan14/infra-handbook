# Methods

## Function first

```go
type Node struct {
	name    string
	version string
}

func isBehind(n Node, target string) bool {
	return n.version != target
}

w1 := Node{"worker-1", "v1.29"}
fmt.Println(isBehind(w1, "v1.30"))   // true
```

* A normal function → the node goes in as an input inside `( )`

## The same thing as a method

```go
func (n Node) isBehind(target string) bool {
	return n.version != target
}

fmt.Println(w1.isBehind("v1.30"))    // true
```

* Same logic, same answer → **one change** → the node input moves out of the brackets and goes **before the name**
* `(n Node)` before the name → the **receiver** → "this function belongs to `Node`; whatever node it's called on is `n` inside"
* **Whatever is before the dot becomes the receiver** → in `w1.isBehind("v1.30")` → `n` = `w1`, `target` = `"v1.30"`

| | Function | Method |
|---|---|---|
| Where the node goes | inside `( )` → `isBehind(n Node, target string)` | before the name → `func (n Node) isBehind(...)` |
| How you call it | `isBehind(w1, "v1.30")` | `w1.isBehind("v1.30")` |

## The 4 slots of a method header

```
func  (receiver)   name      (inputs)              return type
func  (n Node)     label     ()                    string
func  (n Node)     isBehind  (target string)       bool
func  (n *Node)    upgrade   (newVersion string)   ← empty → returns nothing
```

* Brackets right **after the name** → inputs → what goes **in**
* The type **after those brackets** → what comes **out**
* No return type and no `return` in the body → the method returns nothing → `fmt.Println(w1.upgrade("v1.30"))` won't compile

```go
func (n Node) label() string {
	return n.name + " (" + n.version + ")"
}

fmt.Println(w1.label())   // worker-1 (v1.29)
```

* Empty `()` → no extra inputs → the method already has the node through `n`

## Why methods

* A method is just a function with one input moved to the front → Go doesn't strictly need them
* **Reads like English** → `node.isBehind(target)`, `node.isReady()`, `node.hasGPU()` → easier to scan than loose functions
* **Library code is built from them** → `clientset.CoreV1().Nodes().List(...)` in client-go → every dot is a method call
* **Interfaces are built on them** → a type satisfies an interface by having the right methods

## Value receivers get a copy

```go
func (n Node) upgrade(newVersion string) {
	n.version = newVersion   // changes the copy
}

w1 := Node{"worker-1", "v1.29"}
w1.upgrade("v1.30")
fmt.Println(w1.version)      // v1.29
```

* `(n Node)` → Go hands the method a **photocopy** of `w1` → same rule as passing a struct to a function (see [Structs](structs.md))
* The method writes on the photocopy → the photocopy is thrown away when the method ends → the real `w1` never changes
* No error, no warning → the change is **silently lost**

## Pointer receivers change the real value

```go
func (n *Node) upgrade(newVersion string) {
	n.version = newVersion   // changes the real node
}

w1.upgrade("v1.30")
fmt.Println(w1.version)      // v1.30
```

* `(n *Node)` → the method gets the node's **address**, not a copy → writes reach the real `w1`
* Only the receiver changed → the call and the body look the same

## Go fills in `&` and `*` for you

```go
w1.upgrade("v1.30")       // what you write
(&w1).upgrade("v1.30")    // what Go actually does
```

* `w1` is a plain `Node`, but `upgrade` wants `*Node` → Go takes the address automatically
* Works because `w1` is a variable → it has an address

```go
func (n *Node) upgrade(newVersion string) {
	(*n).version = newVersion   // full form
	n.version = newVersion      // shortcut → same thing
}
```

* `n` is an **address** → `*n` is the node at that address → the dot follows the pointer automatically for struct fields (see [Structs](structs.md))

| Where | You write | Go does |
|---|---|---|
| Calling | `w1.upgrade(...)` | `(&w1).upgrade(...)` |
| Inside the method | `n.version` | `(*n).version` |

* That's why pointer-receiver methods look like normal methods, except for the `*` in the receiver

## Reads vs writes

```go
func (n *Node) upgrade(newVersion string) {   // writes → changes the node
	n.version = newVersion
}

func (n *Node) label() string {                // reads → gives a value back
	return n.name + " (" + n.version + ")"
}

func (n *Node) rename(newName string) {        // writes
	n.name = newName
}

w1 := Node{"worker-1", "v1.29"}
fmt.Println(w1.label())   // worker-1 (v1.29)
w1.upgrade("v1.30")
fmt.Println(w1.label())   // worker-1 (v1.30)
w1.rename("control-plane")
fmt.Println(w1.label())   // control-plane (v1.30)
```

* `upgrade` / `rename` → a **command** → "change yourself" → returns nothing
* `label` → a **question** → "what's your label?" → returns a string, changes nothing

## Value or pointer receiver?

| The method... | Receiver |
|---|---|
| **changes** the value | `*T` → must |
| only **reads**, small type | `T` or `*T` → both work |
| works on a **large** struct | `*T` → avoids copying every field on every call |
| type already has **any** `*T` method | `*T` on all of them → keep it consistent |

* Mixing `T` and `*T` on one type is allowed but confusing → the Go docs recommend picking one
* Kubernetes and client-go types use `*T` receivers almost everywhere → `func (c *Clientset) CoreV1()`, `func (in *Pod) DeepCopy()`

## Methods on non-struct types

```go
type Version string

func (v Version) isBehind(target Version) bool {
	return v != target
}

func (v Version) label() string {
	return "version: " + string(v)
}

a := Version("v1.29")
fmt.Println(a.label())              // version: v1.29
fmt.Println(a.isBehind("v1.30"))    // true
```

* `type Version string` → a new type that is a `string` underneath → only the name is different
* Methods can't be added to `string` itself → Go owns that type → your own named type can have them
* `string(v)` → converts back to a plain `string` so it can be joined with other strings
* Value receiver is fine → it only reads, and a string is cheap to copy
* Kubernetes uses this everywhere → `corev1.PodPhase`, `corev1.NodeConditionType`, `corev1.ConditionStatus` are all `type X string`

## Same method name, different types

* `Node` can have `label()` and `Version` can have `label()` in the same package → no clash
* The receiver type is part of the method's identity → two **functions** named `label` would be `label redeclared in this block`

| Symptom | Cause | Fix |
|---|---|---|
| method "worked" but the value didn't change | value receiver `(n Node)` changed a copy | use `(n *Node)` |
| `w1.upgrade(...) (no value) used as value` | printing a method that returns nothing | call it on its own line, then print a field or a reading method |
| `w1.status undefined (type Node has no field or method status)` | field or method doesn't exist or is misspelled | check names and letter case |
| `cannot define new methods on non-local type string` | adding a method to a built-in type | define `type Version string` and add it there |
| `cannot use "version: " + v (value of string type Version) as string value in return statement` | `"version: " + v` stays a `Version`, but the method returns `string` | convert it → `"version: " + string(v)` |

!!! tip "Quick revision"

    * Method = function with a **receiver** before the name → `func (n Node) label() string`
    * Whatever is before the dot becomes the receiver → `w1.label()` → `n` = `w1`
    * Header order → receiver · name · inputs · return type
    * `(n Node)` → works on a copy → changes are lost
    * `(n *Node)` → works on the real value → changes stick
    * Go adds `&` at the call and `*` for field access → pointer methods look normal
    * Changes the value, or large struct → `*T` · one `*T` method → make them all `*T`
    * `type Version string` → named type → can have methods · `string(v)` converts back

!!! question "Interview points"

    * What is a method in Go? → a function with a receiver argument, declared between `func` and the name
    * Value receiver vs pointer receiver? → value gets a copy, pointer gets the address and can modify the original
    * When do you use a pointer receiver? → when the method modifies the receiver, the struct is large, or for consistency with other pointer methods on the type
    * Why does `v.M()` work when `M` has a `*T` receiver and `v` is a `T`? → Go takes `&v` automatically because `v` is addressable
    * Can you define a method on `int` or `string`? → not directly; define a named type (`type Version string`) and add methods to it
    * Can two types have methods with the same name? → yes, the receiver type distinguishes them
    * Should you mix value and pointer receivers on one type? → avoid it; keep them consistent
