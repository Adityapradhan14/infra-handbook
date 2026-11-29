# Range, Lists of Structs & Lists of Lists

## range → walk a list

```go
versions := []string{"v1.29", "v1.30", "v1.31"}

for i, v := range versions {
	fmt.Println(i, v)
}
// 0 v1.29
// 1 v1.30
// 2 v1.31
```

* `range` is a **keyword** used with `for`, not a function → no brackets
* Each round it hands you **two values** → **1st = index**, **2nd = value**
* You choose the names → `i, v` / `idx, ver` / `_, node`
* Stops by itself at the end → can't go out of range

| Need | Write |
|---|---|
| index and value | `for i, v := range s` |
| value only | `for _, v := range s` → `_` discards the index |
| index only | `for i := range s` |

* An unused `i` is a compile error → that's why `_` exists

### Filtering inside the loop

```go
for _, v := range versions {
	if v != "v1.31" {
		fmt.Println(v)
	}
}
// v1.29
// v1.30
```

* Loop + `if` → the shape of almost every "check" → go through items, act on the ones that match

## The value is a copy

```go
for _, v := range nodes {
	v.Version = "v2.22"         // changes the copy
	fmt.Println(v.Version)      // v2.22 → looks like it worked
}
fmt.Println(nodes[0].Version)   // v1.29 → the list never changed

for i := range nodes {
	nodes[i].Version = "v3.33"  // reach into the list by index
}
fmt.Println(nodes[0].Version)   // v3.33
```

* `v` is a **photocopy** of the item → changing it changes nothing in the slice
* The trap → printing `v` inside the loop shows the new value → always check the original afterwards
* To modify → `nodes[i].Field = …` → goes into the list and changes the real item

## Building strings → Sprintf

```go
for i := range c {
	c[i] = fmt.Sprintf("worker-%d", i+1)
}
// [worker-1 worker-2 worker-3]
```

* Anything inside `" "` is plain text → `"worker[i]"` stays literally `worker[i]`
* `fmt.Sprintf` → like `Printf`, but **returns** the text instead of printing it
* `Printf` prints · `Sprintf` returns a string (S = string)
* `Printf`'s first argument is always the format string → `fmt.Printf(i, …)` → `cannot use i (variable of type int) as string value in argument to fmt.Printf`

```go
fmt.Printf("%d %s %s\n", i, n.Name, n.Version)   // verbs filled left to right
fmt.Println(i, n.Name, n.Version)                // no formatting needed
```

## Lists of structs

### Same pattern as every list

```go
nodes := []Node{
	{Name: "worker-1", Version: "v1.29"},
	{Name: "worker-2", Version: "v1.30"},
	{Name: "control-plane", Version: "v1.30"},
}
```

* `[]` → "a list of" · `Node` → each item is a Node struct → `[]Node` = **a list of Node**
* Every value is written as `TYPE{ contents }`:

| What | TYPE | Contents |
|---|---|---|
| one node | `Node` | `Name: "…", Version: "…"` |
| list of strings | `[]string` | `"a", "b"` |
| list of nodes | `[]Node` | `{node}, {node}` |

* Outer `{ }` → the list · each inner `{ }` → one Node → `Node` isn't repeated, the list type already says it
* **Comma after every item, including the last** when `}` is on its own line → otherwise `syntax error: unexpected newline in composite literal; possibly missing comma or }`
* Appending one node on its own → name the type → `append(nodes, Node{Name: "worker-3"})`
* Picture → a folder (the slice) holding ID cards (the structs)

```
nodes
 ├── 0 → [ worker-1      | v1.29 ]
 ├── 1 → [ worker-2      | v1.30 ]
 └── 2 → [ control-plane | v1.30 ]
```

### Reading from it

```go
fmt.Println(nodes)            // [{worker-1 v1.29 false} {worker-2 v1.30 false} {control-plane v1.30 false}]
fmt.Println(nodes[0].Name)    // worker-1 → item 0, then its Name
for _, n := range nodes {
	fmt.Println(n.Name, n.Version)
}
```

* `nodes.Name` → error → `nodes.Name undefined (type []Node has no field or method Name)` → the list has no fields, only each item does
* Read `nodes[0].Name` left to right → in nodes · item 0 · its Name

### Collect matches into a new list

```go
var behind []string                       // 1. start empty (nil is fine)

for _, n := range nodes {                 // 2. each node
	if n.Version != "v1.30" {             // 3. doesn't match?
		behind = append(behind, n.Name)   // 4. collect its name
	}
}

fmt.Println(behind, len(behind))          // [worker-1] 1
```

* Start empty → loop → `if` → `append` the item's **own** data (`n.Name`), not fixed text
* The core pattern of any audit/check tool → "list everything that doesn't match"

## Lists of lists

```go
clusters := [][]string{
	{"worker-1", "worker-2"},
	{"worker-3", "worker-4", "worker-5"},
}
fmt.Println(clusters)        // [[worker-1 worker-2] [worker-3 worker-4 worker-5]]
fmt.Println(len(clusters))   // 2 → counts the inner lists, not all items
```

* `[][]string` → "a list, where each item is a list of strings"
* Same pattern as `[]Node` → each item is a `[]string` instead of a `Node`
* Picture → a cabinet (outer list) with drawers (inner lists) holding papers

### Two indexes

```go
clusters[1]                    // [worker-3 worker-4 worker-5] → one drawer
clusters[1][2]                 // worker-5 → drawer 1, paper 2
len(clusters[0]), len(clusters[1])   // 2 3
```

```
clusters
 ├── [0] → [ worker-1 | worker-2 ]
 │             [0][0]    [0][1]
 └── [1] → [ worker-3 | worker-4 | worker-5 ]
               [1][0]    [1][1]    [1][2]
```

* Like a C 2D array (`a[i][j]`) with one difference → each row can have a **different length** (jagged) and grow on its own

| | C `int a[2][3]` | Go `[][]T` |
|---|---|---|
| Shape | rectangle | rows can differ |
| Size | fixed | each row can `append` |
| Access | `a[1][2]` | `s[1][2]` |

* Go also has a fixed rectangle → `[2][3]int` (array of arrays) → rare

### Nested loops

Build it up from one drawer:

```go
for _, node := range clusters[0] { fmt.Println(node) }   // drawer 0
for _, node := range clusters[1] { fmt.Println(node) }   // drawer 1 → same loop, new number
```

Let an outer loop change the number:

```go
for i := range clusters {               // i = 0, then 1
	for _, node := range clusters[i] {  // the same inner loop
		fmt.Println(node)
	}
}
```

Shorter form → the outer loop hands you the drawer directly:

```go
total := 0
for i, cluster := range clusters {      // clusters = cabinet · cluster = one drawer
	fmt.Println("cluster", i)
	for _, node := range cluster {      // papers in this drawer
		fmt.Println("  ", node)
		total++                         // once per node
	}
}
fmt.Println(total)                      // 5
```

* Outer loop runs once per inner list · inner loop runs once per item in that list
* Watch the names → `clusters` (all) vs `cluster` (one) → rename to `drawer` / `paper` if it helps
* A counter in the **inner** loop counts items (5) → in the **outer** loop it counts lists (2)

| Symptom | Cause | Fix |
|---|---|---|
| Loop changed items but the slice is unchanged | modified the range copy `v` | `s[i].Field = …` |
| Every collected item is identical | appended fixed text | append the current item's data (`n.Name`) |
| `cannot use i (variable of type int) as string value in argument to fmt.Printf` | format string missing | `fmt.Printf("%d\n", i)` or `Println` |
| `"worker[i]"` printed literally | variables aren't expanded inside quotes | `fmt.Sprintf("worker-%d", i)` |
| `syntax error: unexpected newline in composite literal; possibly missing comma or }` | missing comma after the last item | add the trailing comma |
| `nodes.Name undefined (type []Node has no field or method Name)` | used a field on the whole list | `nodes[i].Name` or loop |
| `declared and not used: i` | range index not needed | `for _, v := range s` |
| Count is too small in a nested loop | counter in the outer loop | move it to the inner loop |

!!! tip "Quick revision"

    * `for i, v := range s` → 1st index, 2nd value (a copy) · `_` to skip · `for i := range s` for index only
    * Modify items through `s[i]`, never through `v`
    * `Sprintf` returns a string · `Printf` needs the format string first
    * `[]Node{ {…}, {…}, }` → list of structs → comma after every item
    * Collect → `var out []T` + loop + `if` + `out = append(out, item.Field)`
    * `[][]T` → list of lists · `s[i][j]` · rows can differ in length
    * Nested loop → outer per list, inner per item

!!! question "Interview points"

    * What does range return for a slice? → the index and a copy of the element
    * Why doesn't changing the range variable modify the slice? → it's a copy; assign through the index instead
    * Is `range` a function? → no, it's a keyword used in a for clause
    * Difference between Printf and Sprintf? → Printf writes to stdout; Sprintf returns the formatted string
    * How do you write a slice of structs literal? → `[]T{ {...}, {...} }`, the element type may be omitted inside
    * How is `[][]int` different from a C 2D array? → each inner slice is independent, so rows can have different lengths and grow
    * How do you count all items in a slice of slices? → nested range loops with the counter in the inner loop
