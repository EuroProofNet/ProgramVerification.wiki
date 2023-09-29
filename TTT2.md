The Tyrolean Termination Tool 2 (TTT2) is a tool for automatically proving (and disproving) termination of term rewrite systems. It is the completely redesigned successor of TTT. 

## What inputs are supported?

TTT2 accepts the input format for Term Rewrite Systems as specified in [TPDB](https://termination-portal.org/wiki/TPDB) (XML and old TRS format). Moreover, also several variations for relative termination or strategy annotations (innermost rewriting,...) are accepted.

## What properties can be verified?

termination and non-termination

## What are the tool’s main techniques for the supported (input, property) pairs?

Dependency Pair framework, various interpretation methods, transformation methods, ...
(for a complete list call the executable with ```./ttt2 --processors```)

## What external tools are used? (e.g., compilers, SMT solvers)

* SAT solvers: [MiniSat](http://minisat.se/MiniSat.html), [MiniSat+](http://minisat.se/MiniSat+.html), PicoSAT
* SMT solvers: [MiniSMT](http://cl-informatik.uibk.ac.at/software/minismt/) (which is part of TTT2), in some cases [Z3](https://www.microsoft.com/en-us/research/project/z3-3/) (others can be used via flags if installed on user system)
* nonreachability analysis: [nonreach](https://bitbucket.org/fmessner/nonreach/src/master/) can be used in the strategy to improve edge estimation

## What is the tool’s URL?

* website: [http://cl-informatik.uibk.ac.at/software/ttt2/](http://cl-informatik.uibk.ac.at/software/ttt2/)
* repository: [http://cl2-informatik.uibk.ac.at/mercurial.cgi/ttt2/](http://cl2-informatik.uibk.ac.at/mercurial.cgi/ttt2/)
* web interface: [http://colo6-c703.uibk.ac.at/ttt2/web/](http://colo6-c703.uibk.ac.at/ttt2/web/)

## Example(s)

The termination community maintains a database with thousands of examples, called [Termination Problem DataBase (TPDB)](https://termination-portal.org/wiki/TPDB).

## Other relevant information

For some methods (LPO, KBO, polynomial interpretations, matrix interpretations, weighted path order) TTT2 can [check specific handwritten
proofs](https://doi.org/10.48550/arXiv.1806.05040) and verify them afterwards with [CeTA](http://cl-informatik.uibk.ac.at/software/ceta/). Furthermore, via a config file one
can specify complex strategies for TTT2 (see ```./ttt2 --help``` for more information). In case of bugs please contact the mailing list
[ttt2 at informatik dot uibk dot ac dot at](mailto:ttt2@informatik.uibk.ac.at).

## References

* Martin Korp, Christian Sternagel, Harald Zankl, and Aart Middeldorp<br>
Tyrolean Termination Tool 2<br>
*In Proceedings of the 20th International Conference on Rewriting Techniques and Applications (RTA 2009)*, LNCS 5595, pp. 295 – 304, 2009.
[DOI](https://doi.org/10.1007/978-3-642-02348-4_21)

