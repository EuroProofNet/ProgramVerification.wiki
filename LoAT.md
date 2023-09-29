Short description of [LoAT](https://loat-developers.github.io/LoAT/).

## What inputs are supported?

The following input formats are supported:

* Integer Transition Systems
  * the format that is used in the category ["Complexity of Integer Transition Systems"](https://aprove.informatik.rwth-aachen.de/eval/IntegerComplexity/) at the [Termination and Complexity Competition](https://termination-portal.org/wiki/Termination_Competition), including some [extensions](https://loat-developers.github.io/LoAT/)
  * the format that is used in the category ["Termination of Integer Transition Systems"](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/SMTPushdownPrograms.pdf) at the [Termination and Complexity Competition](https://termination-portal.org/wiki/Termination_Competition)
* [C Integer Programs](https://termination-portal.org/wiki/C_Integer_Programs)
* [Constrained Horn Clauses (CHCs)](https://chc-comp.github.io/format.html)

## What properties can be verified?

* Transition Systems / C Integer Programs
  * non-termination
  * lower bounds on the worst-case runtime complexity
* CHCs
  * (un)satisfiability

## What are the tool’s main techniques for the supported (input, property) pairs?

LoAT is based on the [ADCL calculus](https://arxiv.org/abs/2303.01827), whose implementation is built upon our [calculus for modular loop-acceleration](https://doi.org/10.1007/978-3-030-45190-5_4).

## What external tools are used? (e.g., compilers, SMT solvers)

* SMT solvers
  * [Z3](https://github.com/Z3Prover/z3)
  * [Yices](https://yices.csl.sri.com/)
* the recurrence solver [PURRS](https://www.cs.unipr.it/purrs/)
* the automata library [libFAUDES](https://fgdes.tf.fau.de/faudes/faudes_about.html)
* [GiNaC](https://www.ginac.de/) for symbolic computations

## What is the tool’s URL?

[https://loat-developers.github.io/LoAT/](https://loat-developers.github.io/LoAT/)

## Example(s)

For examples of Transition Systems and C Integer Programs, consider the following categories of the [Termination Problem Data Base](https://termination-portal.org/wiki/TPDB):
* [Complexity_ITS](https://github.com/TermCOMP/TPDB/tree/master/Complexity_ITS)
* [Integer_Transition_Systems](https://github.com/TermCOMP/TPDB/tree/master/Integer_Transition_Systems)
* [C_Integer](https://github.com/TermCOMP/TPDB/tree/master/C_Integer)

For examples of CHCs, consider the examples from the category [LIA-Lin of the CHC competition 2022](https://github.com/chc-comp/chc-comp22-benchmarks/tree/main/LIA-Lin).

## References

The publications on LoAT can be found [on LoAT's website](https://loat-developers.github.io/LoAT/).