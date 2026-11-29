# Pointers

## Every variable is a box with an address

```go
age := 22
```

* Go puts a box somewhere in memory and stores `22` in it
* Every box has an **address** → like a house number → e.g. `0xc000012345`
* A **pointer** is a variable that stores an **address**, not a normal value

```
 age                      p
┌──────┐                 ┌──────────────┐
│  22  │ ◄────────────── │ 0xc000012345 │
└──────┘                 └──────────────┘
```

## & and *

```go
x := 10
p := &x            // p holds the address of x

fmt.Println(p)     // 0xc000012080 → an address, changes between runs
fmt.Println(*p)    // 10           → the value at that address
fmt.Printf("%T\n", p)   // *int

*p = 20            // go to the address, change what's inside
fmt.Println(x)     // 20 → x changed without writing x = 20
```

| Symbol | Read as | Example | Gives |
|---|---|---|---|
| `&` | "address of" | `&x` | the house number |
| `*` in **code** | "go to that address" | `*p` | what's inside the house |
| `*` in a **type** | "pointer to" | `*int` | a variable that holds the address of an int |

* Same symbol, two jobs → `p *int` **describes** (type), `*p = 0` **acts** (dereference)
* A pointer only points to its own type → `*int` and `*string` can't be mixed
* Never rely on the printed address → it changes every run

## Go always passes a copy

```go
func double(n int) {
	n = n * 2          // changes the copy only
}

func doublePtr(n *int) {
	*n = *n * 2        // goes to the original and changes it
}

k := 10
double(k)
fmt.Println(k)         // 10 → unchanged
doublePtr(&k)
fmt.Println(k)         // 20 → changed
```

* Passing a value to a function → the function gets a **photocopy** → edits to the copy are thrown away when it returns
* Passing an address (`&k`) → the function can walk over and change the **original**
* The one rule → **copy = no change, address = change**
* Linters flag functions like `double` → "this value of n is never used" → a hint that the change goes nowhere

### Each function only sees its own names

```go
func doublePtr(x *int) {
	*k = *k * 2        // undefined: k
}
```

* `k` lives in the caller → the function received the address under the name **`x`** → use `*x`
* Same scope rule as a `for` loop's `i` → a variable exists only inside the `{ }` that created it

## nil pointers

```go
var r *int
fmt.Println(r)         // <nil> → points nowhere, printing is safe
fmt.Println(r == nil)  // true
fmt.Println(*r)        // panic
```

```
panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x1 addr=0x0 pc=0x468ff0]

goroutine 1 [running]:
main.main()
	main.go:5 +0x10
exit status 2
```

* Zero value of any pointer → `nil` → "no address"
* `*r` on nil → nothing to open → the program crashes at **run time** → it compiled fine
* Reading a panic → find `file.go:line` under `goroutine 1` → that's the crash site → lines below it are the callers (read bottom to top for the path)
* `SIGSEGV addr=0x0` → the OS stopped a read of memory address 0
* `exit status 2` → Go's exit code for a panic → fails a CI job
* Linters (staticcheck) often warn before you run → check the Problems tab

### Guard before dereferencing

```go
if r != nil {
	fmt.Println(*r)
} else {
	fmt.Println("r points nowhere")
}
```

* The most common crash in real Go code → e.g. a client returns `(*Node, error)`, the error is ignored, the node is nil, the next `node.Name` panics
* Habit → check `err` / check `!= nil` before using a pointer

## No pointer arithmetic

```go
p := &x
p + 1        // invalid operation: p + 1 (mismatched types *int and untyped int)
```

* Unlike C → no moving a pointer around memory → safer
* Pointers are mostly used to **share** and **change** things, not to walk memory

| Symptom | Cause | Fix |
|---|---|---|
| Function "changed" a value but the caller still has the old one | function got a copy | take a pointer (`*T`) and pass `&value` |
| `cannot use &k (value of type *int) as int value in argument to double` | passed an address to a function that takes a value | call the pointer version, or pass `k` |
| `undefined: k` inside a helper | used the caller's variable name | use the parameter's name |
| `panic: ... nil pointer dereference` | `*p` (or `p.Field`) on a nil pointer | check `p != nil` / check `err` first |
| `invalid operation: p + 1 (mismatched types ...)` | pointer arithmetic | not allowed in Go |

!!! tip "Quick revision"

    * `&x` → address of x · `*p` → value at that address · `*int` → type "pointer to int"
    * Go passes copies → to change the original, pass `&x` and assign through `*p`
    * Zero value of a pointer → `nil` → printing is safe, `*p` panics
    * Read a panic's `file:line` first
    * No pointer arithmetic

!!! question "Interview points"

    * What is a pointer? → a variable holding the memory address of another value
    * What do `&` and `*` do? → `&` takes an address; `*` dereferences it (and in a type, means "pointer to")
    * Does Go pass arguments by value or by reference? → always by value; passing a pointer copies the address, which still points at the original
    * Why would a function take `*T` instead of `T`? → to modify the caller's value, or to avoid copying a large value
    * What is the zero value of a pointer? → nil
    * What happens when you dereference a nil pointer? → a runtime panic: invalid memory address or nil pointer dereference
    * Is a nil dereference caught at compile time? → no, it compiles and crashes at run time
    * Does Go allow pointer arithmetic? → no
