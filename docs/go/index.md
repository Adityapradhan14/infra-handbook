# Go

Notes on Go, starting with what Go is and why it exists, then how Go is laid out on a machine before any language syntax: where it is installed, where it keeps downloads and caches, and how modules, packages and files fit together. Knowing these layers makes setup and build errors much easier to debug. Language chapters follow.

<div class="ih-chapters" markdown>

1. [What is Go](what-is-go.md)
    History, why it was built, compiled vs interpreted, single binary, goroutines, comparison with other languages, where it is used
2. [Installation & GOROOT](installation-and-goroot.md)
    Where Go lives, `PATH`, the toolchain behind `go`, `go.env`, duplicate installs
3. [GOPATH, Caches & go env](gopath-and-caches.md)
    `~/go/bin`, module cache, build cache, settings priority, cleaning caches
4. [Modules & Packages](modules-and-packages.md)
    `go mod init`, `go.mod`, folders as packages, `package main`, exported names
5. [Go Files, Running & Testing](files-running-testing.md)
    Parts of a `.go` file, `go run` / `go build`, reading compile errors, first test, linting
6. [Functions & Printing](functions.md)
    `Println` vs `Printf` verbs, parameters, multiple results, `(value, error)`, named returns
7. [Variables, Types & Constants](variables-types-constants.md)
    `var` and `:=`, zero values, type inference, basic types, conversions, `const`
8. [Loops & Conditionals](loops-and-conditionals.md)
    `for` in all its forms, `if` with short statements, `else`, `switch`, evaluation order, square-root exercise
9. [Defer](defer.md)
    Delayed calls for cleanup, arguments evaluated immediately, LIFO stacking
10. [Pointers](pointers.md)
    `&` and `*`, Go always passes a copy, changing values through a pointer, nil pointers and reading a panic
11. [Structs](structs.md)
    Defining and filling structs, `%v` vs `%+v`, exported fields and JSON, copies vs pointers to structs, `&T{}`
12. [Arrays & Slices](arrays-and-slices.md)
    Fixed arrays, slices, `append`, slicing and shared arrays, nil vs empty, `make`, `len` vs `cap`
13. [Range, Lists of Structs & Lists of Lists](range-and-nested-slices.md)
    `range` index/value, the copy trap, `Sprintf`, `[]Node` literals, collecting matches, `[][]T`, nested loops
14. [Maps](maps.md)
    Key → value, add vs overwrite, missing keys and comma-ok, counting, random order, nil maps, maps of structs
15. [Function Values](function-values.md)
    Anonymous functions, `f` vs `f()`, function types, passing functions in, reusable filters, nil functions
16. [Closures](closures.md)
    Capturing outside variables, live not copied, why libraries need them, factories, keeping state, loop variables
17. [Methods](methods.md)
    Receivers, function vs method, value vs pointer receivers, Go adding `&` and `*`, choosing `T` or `*T`, methods on `type X string`

</div>
