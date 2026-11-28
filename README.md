# Modular Hadamard orders in arithmetic progressions

This work is preserved in the [supporting research archive](https://github.com/4ndrxxs/formal-combinatorics/blob/main/archive/README.md#further-modular-hadamard-results). The related active repository addresses [Kuperberg’s Conjecture 5.1](https://github.com/4ndrxxs/kuperberg-modular-hadamard).

For a fixed positive odd modulus m, when does every arithmetic progression through n contain arbitrarily large orders of modular Hadamard matrices?

## Theorem

This happens exactly when n is congruent modulo m to a sum of gcd(n,4) squares. For an individual progression n modulo A with A > 0, arbitrarily large odd supported orders occur exactly when A or n is odd and n is a square modulo gcd(A,m).

## Proof

The main Lean files are listed in reading order.

- [Statements.CompositeSquareNormStatement](Statements/CompositeSquareNormStatement.lean)
- [Quantum.Hadamard.TorusOddCompositeProgressions](Quantum/Hadamard/TorusOddCompositeProgressions.lean)

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

## Sources

- [Reference 1](https://doi.org/10.1016/j.disc.2005.02.021)
- [Reference 2](https://doi.org/10.5281/zenodo.24421216)

The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
