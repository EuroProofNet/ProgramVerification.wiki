Short description of [KoAT](https://koat.verify.rwth-aachen.de/).

## What inputs are supported?

The following input formats are supported:

* [Integer Transition Systems (ITS)](https://koat.verify.rwth-aachen.de/getting_started/input_format/)
* [Probabilistic ITS](https://koat.verify.rwth-aachen.de/getting_started/input_format/)
* [C Integer](https://termination-portal.org/wiki/C_Integer_Programs)

## What properties can be verified?

Termination, (upper) complexity bounds, positive almost-sure termination, (upper) bounds on expected complexity.

## What are the tool’s main techniques for the supported (input, property) pairs?

Modular approach based on time and size bound computations, ranking functions, complete techniques for termination/complexity analysis, control-flow refinement, ...

## What external tools are used? (e.g., compilers, SMT solvers)

A detailed and complete description of external tools can be found [here](https://koat.verify.rwth-aachen.de/docs/).

* SMT solver: [Z3](https://github.com/Z3Prover/z3)
* Invariants: [APRON](<https://antoinemine.github.io/Apron/doc/>)
* Control-flow refinement: [iRankFinder](http://irankfinder.loopkiller.com:8081/)
* Algebraic Numbers: [SymPy](https://www.sympy.org/en/index.html)
* Transforming C-Code to ITS: [Clang](https://clang.llvm.org/) and [llvm2kittel](https://github.com/s-falke/llvm2kittel)

## What is the tool’s URL?

[https://koat.verify.rwth-aachen.de/](https://koat.verify.rwth-aachen.de/)

KoAT can be used via a web interface, via a static binary, or its Docker image.

## Example(s)

For an exhaustive example collection, consider the [Termination Problem DataBase](https://termination-portal.org/wiki/TPDB) with thousands of example inputs for the supported languages for termination and complexity. Additionally, the [web interface](https://koat.verify.rwth-aachen.de/getting_started/webinterface/) provides examples.

## References

The publications on KoAT can be found [here](https://koat.verify.rwth-aachen.de/publications/).