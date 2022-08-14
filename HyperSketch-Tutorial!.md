Welcome to the sketch-backend wiki!

HyperSketch Tutorial:

Hello world:
```
hypersketch main() {
    print("Hello World!").
}
```

hypersketch_console.out:

> Hello World!

Most basic program:

.data file:

Spec: each row is a different input:

values type spec:

allows ints and arrays of ints

example, consider the following harness spec:

> harness sketch_main(int n, int[n] ints, int out);

the corresponding .data file needs to have this form:
```
let row = n : int { int, int, .. n ints .. } int

row
row
...
```

e.g.

sum.data
```
3 { 0, 1, 2 } 3
4 { 0, 1, 2, 3 } 6
2 { 4, 8 } 12
```

Another example:
> harness sketch_main(bit n, bit[n] bits, bit out);

nand.data file:
```
2 {0, 0} 1
2 {0, 1} 0
2 {1, 0} 0
2 {1, 1} 0
```

.sk file:

For the sketch below
```
@FromFile("path-to-data.data")
harness sketch_main(...) { ... }
```
.hsk file:
```
hypersketch main_call_cegis()
{
    // file_name is available in the namespace as of Aug 12.
    //It's asserted that all harnesses in the .sk file share the same file path if any.
    file = File(file_name, sketch_main__Wrapper);
    solution = SATSolver(sketch_main__Wrapper, file);
    ret = sketch_main__Wrapper.produce_executable(solution);
    return ret;
}
```