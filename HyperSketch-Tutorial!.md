Welcome to the sketch-backend wiki!

HyperSketch Tutorial:

## Hello World example
```
hypersketch main() {
    print("Hello World!").
}
```

hypersketch_console.out:
```
Hello World!
```

## Running CEGIS

Synthesis checklist:
1. *.sk file, a sketch file where you ecode your program space.
2. [optional] *.data file, a data file where you provide inputs for the sketch harness.
3. *.hsk file, a hypersketch file where you describe your synthesis strategy.

We will start with simply calling Sketch's CEGIS Solver on our task and see how far we get.

### Sketch and Data Files: 

In order to demonstrate the generic nature of programs in HyperSketch, 
we will have two running examples of sketches:

- synthesis of boolean expressions over bit arrays. 
  - bitarray_synth.sk
  - bits.data
- synthesis of integer expressions over integer arrays.
    - intarray_synth.sk
    - ints.data

bitarray_synth.sk:
```
bit op(bit x0, bit x1) {
    return {| !(n0 && x1) | !(x0 || x1) | }
}
@FromFile("bits.data")
harness void sketch_main(int n, bit[n] bits, bit out) {
    assert(op(bits[??], bits[??]) == out);
}
```

bits.data:
```
2 {0, 0} 1
2 {0, 1} 0
2 {1, 0} 0
2 {1, 1} 0
```

intarray_synth.sk:
```
bit op(int x0, int x1) {
    return {| x0 + x1 | x0 - x1 | }
}
@FromFile("ints.data")
harness void sketch_main(int n, int[n] ints, int out) {
    assert(op(ints[??], ints[??]) == out);
}
```

ints.data
```
3 { 0, 1, 2 } 3
4 { 0, 1, 2, 3 } 6
2 { 4, 8 } 12
```

Notice the .data file formatting specification:
*.data:
```
row
row
...
```
where each row has space-seperated values   

that have types corresponding to the input type signature of the harness   

that will use this file for concretization of constraints.  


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