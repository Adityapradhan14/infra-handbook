# Closures

## What a closure is

```go
target := "v1.30"

isBehind := func(v string) bool {
	return v != target
}

fmt.Println(isBehind("v1.28"))   // true
```

* `target` is **not** a parameter (not in `( )`) and **not** declared inside `{ }` → it lives **outside**
* The function still uses it → it can **see** variables around it
* **Closure = a function + the outside variables it uses**

## It sees the live variable, not a copy

```go
target := "v1.30"
isBehind := func(v string) bool { return v != target }

fmt.Println(isBehind("v1.30"))   // false

target = "v1.31"                 // cluster upgraded

fmt.Println(isBehind("v1.30"))   // true
```

* Same function, same input, different answer → because `target` changed
* The closure has a **window** onto `target`, not a **photo** of it → it sees whatever `target` is at call time
* It can also **change** the outside variable, not just read it

## Why closures exist

* Libraries decide the function **shape** → you can't add parameters
* Example → a wait helper wants `func() bool` → **no inputs allowed** → but your check needs `target`
* Closure → the function grabs `target` from the code around it

```go
target := "v1.31"

waitUntil(func() bool {          // pseudo-code: library calls this until true
	return allNodesOn(target)
})
```

| Where | Library wants | Closure brings in |
|---|---|---|
| `sort.Slice` | `func(i, j int) bool` | your `nodes` slice |
| cobra command | `func(cmd, args) error` | kubeconfig, flags |
| client-go polling | `func() bool` / condition func | target version |

* That inline-closure-into-a-library pattern is most of the closure code you'll write

## Functions that return functions (factories)

```go
func makeChecker(target string) func(string) bool {
	return func(v string) bool {
		return v != target
	}
}

behind131 := makeChecker("v1.31")
behind130 := makeChecker("v1.30")

fmt.Println(behind131("v1.30"), behind130("v1.30"))   // true false
```

* Read it as → "make me a checker that's set to `target`"
* Return type `func(string) bool` → `makeChecker` hands back a function, not a bool
* Each call gets **its own** `target` → `behind131` and `behind130` don't share
* Mostly a teaching shape → shows that the returned function **keeps** `target` after `makeChecker` has finished

## Closures keep state

```go
func counter() func() int {
	c := 0
	return func() int {
		c++
		return c
	}
}

a := counter()
b := counter()
fmt.Println(a(), a(), a(), b())   // 1 2 3 1
```

* `c` normally dies when `counter` returns → the closure still uses it → Go keeps it alive
* Each call to `counter()` → new `c` → `a` and `b` count separately
* Like a tally sheet handed to one person → only they can add marks to it

## Closures in loops

```go
var fs []func()
for i := 0; i < 3; i++ {
	fs = append(fs, func() { fmt.Print(i, " ") })
}
for _, f := range fs {
	f()
}
// 0 1 2
```

* Go 1.22+ → each loop iteration gets a **new** `i` → every closure sees its own value
* Before Go 1.22 → one shared `i` → all printed `3 3 3` → old code copies with `i := i` inside the loop
* Check `go.mod` → `go 1.22` or newer gets the new behaviour

| Symptom | Cause | Fix |
|---|---|---|
| Closure returns a different answer later | outside variable changed | expected → it sees the live variable · copy it into a local first if you need it fixed |
| Two counters share a count | both made from the same closure | call the factory once per counter |
| All loop closures print the last value | module on Go < 1.22 | `i := i` inside the loop, or bump `go` in `go.mod` |
| `makeChecker("v1.30")` printed as an address (`0x491b60`), `go vet` says "is a func value, not called" | printed the function, didn't call it | call it → `makeChecker("v1.30")("v1.29")` or store then call |
| Can't add a parameter the library won't accept | shape is fixed by the library | use a closure to bring the data in |

!!! tip "Quick revision"

    * Closure = function + outside variables it uses
    * Sees the **live** variable (window, not photo) · can change it
    * Main use → pass an inline closure to a library whose function shape is fixed
    * Factory → function returning a function → each call gets its own captured values
    * Captured variables outlive the function that created them → closures keep state
    * Go 1.22+ → new loop variable per iteration

!!! question "Interview points"

    * What is a closure? → a function value that references variables from outside its body and keeps access to them
    * Does a closure copy the variable? → no, it captures the variable itself, so it sees later changes
    * How can a closure keep state? → the captured variable lives as long as the closure does, like a counter
    * Why use a closure instead of adding a parameter? → when the function's signature is fixed by a library, for example sort.Slice or a poll condition
    * What was the loop-variable closure bug? → before Go 1.22 all iterations shared one variable, so closures saw its final value; 1.22 creates a new variable per iteration
    * Do two closures from the same factory share state? → no, each call to the factory creates new captured variables
