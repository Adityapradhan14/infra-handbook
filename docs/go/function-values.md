# Function Values

## Functions are values

* In Go a function is a value like `5` or `"hi"` → you can
    * store it in a variable
    * pass it into another function
    * return it from a function
* Why it matters → libraries say "give me a function of this shape and I'll call it" → `sort.Slice`, cobra command handlers, client-go wait/poll helpers

## Named vs anonymous

```go
func double(n int) int {      // named → declared at package level
	return n * 2
}

triple := func(n int) int {   // anonymous → no name, stored in a variable
	return n * 3
}

fmt.Println(double(4), triple(4))   // 8 12
```

* `func(...) ... { }` without a name → **anonymous function** (function literal)
* Can be written anywhere an expression goes → inside `main`, as an argument
* `triple` is the **box** · `triple(4)` **runs** what's in the box

## The function itself vs calling it

| You write | Means | Type |
|---|---|---|
| `hi` | the function (the box) | `func()` |
| `hi()` | run it now, use its result | whatever it returns |

* Recipe card vs the cooked dish → `hi` hands over the recipe, `hi()` cooks it right now
* Replace-the-word trick → read `hi()` as "the result of hi" → if `hi` returns nothing, `hi()` is nothing

## Function types

```go
fmt.Printf("%T\n", triple)   // func(int) int
```

* A function's type = its **inputs and outputs** → names don't matter
* `func(int) int` → takes an int, returns an int
* `func(string) bool` → takes a string, returns true / false → a "check"
* `func()` → takes nothing, returns nothing
* Two functions with the same inputs and outputs have the same type → interchangeable

## Passing a function into a function

```go
func runTwice(f func()) {
	f()
	f()
}

hi := func() { fmt.Println("hi") }
runTwice(hi)     // hi hi
```

* Parameter `f func()` → "give me any function that takes nothing, returns nothing"
* Inside, `f()` runs whatever was passed
* `runTwice(hi())` → compile error → `hi()` runs first and returns nothing:

```
hi() (no value) used as value
```

### With inputs and outputs

```go
func apply(f func(int) int, n int) int {
	return f(n)
}

apply(double, 5)   // 10
apply(triple, 5)   // 15
```

* Same `apply`, different behaviour → behaviour is **plugged in** by the caller

### A reusable filter

```go
func countIf(list []string, check func(string) bool) int {
	n := 0
	for _, v := range list {
		if check(v) {
			n++
		}
	}
	return n
}

versions := []string{"v1.30", "v1.29", "v1.30", "v1.28"}
isBehind := func(v string) bool { return v != "v1.30" }
isOld    := func(v string) bool { return v == "v1.28" }

countIf(versions, isBehind)   // 2
countIf(versions, isOld)      // 1
countIf(versions, func(v string) bool { return v == "v1.29" })   // 1 → inline
```

* Loop written **once** → the question ("behind?", "old?") is passed in
* No need for `countBehind`, `countOld`, … → one function, many checks
* Inline anonymous function → common when the check is used only once

## Where you'll meet it

| Library | It asks for | You pass |
|---|---|---|
| `sort.Slice` | `func(i, j int) bool` | "is item i before item j?" |
| cobra | `func(cmd *cobra.Command, args []string) error` | what the command does |
| client-go wait helpers | a condition function returning `bool` | "is the cluster ready yet?" |
| `strings.FieldsFunc` | `func(rune) bool` | "is this a separator?" |

```go
sort.Slice(nodes, func(i, j int) bool {
	return nodes[i].Age < nodes[j].Age
})
```

## nil functions and comparing

* `var f func()` → zero value is **nil** → calling it panics:

```
panic: runtime error: invalid memory address or nil pointer dereference
```

* Functions can only be compared to `nil` → `a == b` is a compile error:

```
invalid operation: a == b (func can only be compared to nil)
```

| Symptom | Cause | Fix |
|---|---|---|
| `hi() (no value) used as value` | passed the call instead of the function | pass `hi`, not `hi()` |
| `cannot use f (variable of type func(n int) int) as func(string) bool value in argument to countIf` | shape doesn't match the parameter | inputs and outputs must match exactly |
| `nil pointer dereference` when calling `f()` | function variable never set | assign a function or check `f != nil` |
| `func can only be compared to nil` | compared two functions | compare results, not functions |
| Wrote `countBehind`, `countOld` with the same loop | logic duplicated | one `countIf` + pass the check |

!!! tip "Quick revision"

    * Functions are values → store, pass, return
    * Anonymous function → `func(n int) int { … }` without a name
    * `f` = the function · `f()` = run it now
    * Type = inputs + outputs → `func(string) bool`
    * Parameter `check func(string) bool` → caller plugs in the behaviour
    * One loop + many checks → `countIf(list, check)`
    * nil function → calling panics · functions compare only to nil

!!! question "Interview points"

    * What does it mean that functions are first-class in Go? → they can be assigned to variables, passed as arguments and returned from functions
    * What's an anonymous function? → a function literal without a name, usable as a value
    * What is a function's type? → its parameter and result types, for example func(string) bool
    * Why pass a function into another function? → to reuse the same loop or algorithm with different behaviour, like sort.Slice's less function
    * What's the difference between `f` and `f()`? → `f` is the function value; `f()` calls it and gives its result
    * Can you compare two functions? → no, only against nil
    * What happens when you call a nil function? → a runtime panic
