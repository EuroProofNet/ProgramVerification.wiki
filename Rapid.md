Rapid is a program verifier that works by taking the program's axiomatic semantics expressed in first-order logic and using it to prove partial correctness with respect to a user supplied specification.

## What inputs are supported?

Rapid currently takes as inputs programs in a simple language While.
Assertions can be added using the full expressivenes of first-order logic in SMT-LIB syntax. 

## What properties can be verified?

Rapid can verify the partial correctness of a program with respect to a user supplied specification

## What are the tool’s main techniques for the supported (input, property) pairs?

Invariant generation, first-order theorem proving

## What external tools are used? (e.g., compilers, SMT solvers)

Vampire theorem prover which in turns makes use of Z3 SMT solver and MiniSAT SAT solver.

## What is the tool’s URL?

[https://github.com/vprover/rapid](https://github.com/vprover/rapid)

## Example(s)

Assorted example can be found at:

[https://github.com/vprover/rapid/tree/main/examples](https://github.com/vprover/rapid/tree/main/examples)

## References

Georgiou, Pamina, Bernhard Gleiss, Ahmed Bhayat, Michael Rawson, Laura Kovács, and Giles Reger. <br>
The RAPID Software Verification Framework. <br> 
FMCAD 2022, p. 255. 2022. <br>
[paper](https://library.oapen.org/bitstream/handle/20.500.12657/58896/E-Book_Proceedings%20of%20the%2022nd%20Conference%20on%20Formal%20Methods%20in%20Computer-Aided%20Design%20%E2%80%93%20FMCAD%202022.pdf?sequence=1#page=268)
