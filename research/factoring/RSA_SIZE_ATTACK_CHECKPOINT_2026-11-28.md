# Integer Factoring — RSA-Size Attack Checkpoint

Status: research checkpoint / recovery note.
Date: 2026-11-28.
Scope: mathematical research only. This note records the last substantiated result after an interrupted/blocked research turn. It does **not** claim an RSA-2048 or RSA-3072 factorization.

## Executive result

No polynomial-time classical factoring algorithm was established.

No practical factorization of RSA-2048 or RSA-3072 was established.

No faster **uniform general deterministic** factoring bound was established after the prior phase-3 checkpoint.

The blocked/blank assistant turns following the request to "find a way to factor RSA-size moduli—especially 2048/3072-bit" must therefore **not** be interpreted as evidence that a factorization or new algorithm completed.

The strongest substantiated mathematical progress remains the structural reduction below.

## 1. Short universal perturbation lists exist nonuniformly

Conditional on the success estimates used from the Cogentic deterministic-factoring manuscript, one can choose a short list of candidate perturbations for each relevant parameter group that works simultaneously for all eligible inputs of the same bit length and all required good factor-base primes.

The important features are:

- only O(n) candidate perturbations per parameter group are required;
- the same advice can serve every eligible n-bit input;
- the total advice description is polynomial in n (previous analysis gives O(n^(7/4)) bits);
- with such lists supplied, the manuscript's remaining work is bounded by approximately

  exp(O((ln N)^0.64 log log N)).

This is an **existence / nonuniform-advice result**.

It is not yet a uniform factoring algorithm because no efficient deterministic procedure is known for constructing the lists.

## 2. The current bottleneck

The highest-value open target is now concrete:

> Construct, deterministically and uniformly, enough successful polynomial/perturbation pairs for a given input (or bit length) within exp(O((ln N)^(2/3))) total generation-and-testing work.

If the manuscript's downstream analytic estimates are correct, achieving that target would improve the deterministic exponent from approximately 3/4 to 2/3.

That would be a mathematical factoring improvement.

It would **not** by itself be a practical RSA-2048/3072 break: GNFS remains in the much better L_N[1/3] asymptotic regime.

## 3. Important relaxation: full universal hitting is stronger than necessary

The existence proof hits every relevant good prime.

The downstream factoring algorithm does not appear to require this much.

A weaker constructive target may suffice:

> For each N, deterministically generate a candidate family that succeeds for merely enough factor-base primes to drive the downstream splitting argument.

This suggests studying **aggregate TryPair coverage** rather than pointwise universal hitting.

For a candidate tuple t define schematically

    F_N(t) = number of relevant factor-base primes ell
             for which TryPair(N, ell, t) succeeds.

A deterministic procedure may be able to score candidate tuples against the actual N and stop after accumulating sufficient coverage.

This is weaker than reproducing the O(n)-candidate nonuniform optimum and may be compatible with a candidate family as large as exp(O((ln N)^(2/3))).

## 4. Derandomization target should match the actual arithmetic predicate

The probabilistic Cogentic argument uses considerably more randomness than a deterministic construction may need.

The next theoretical question is not "derandomize arbitrary computation."

It is:

> What pseudorandom properties are actually consumed by the TryPair success proof?

Candidate tools to investigate include limited-independence constructions, arithmetic designs, explicit samplers, small-bias families, and other structured sample spaces — but only after deriving which moments/correlations/equidistribution properties the analytic proof truly requires.

A generic density argument is insufficient.

## 5. Input-dependent relation generation remains open

A separate negative theorem from the previous phase rules out a broad class of fixed, length-dependent polynomial dictionaries: there are infinitely many semiprimes for which such values, even combined by products/LCMs and small-prime padding, miss a required hidden divisor of both p-1 and q-1.

That obstruction deliberately does **not** rule out constructions that create new arithmetic information from relations specific to N.

The surviving search space includes, conceptually:

- input-dependent gcd relations;
- modular residues reused as integers;
- resultants/determinants of N-dependent systems;
- lattice kernels from N-specific congruences;
- dynamically generated relation matrices;
- other operations that can introduce prime support not already present in a fixed value dictionary.

The negative result therefore redirects research away from ever-larger fixed menus of f(N) and toward **N-specific relations**.

## 6. Capacity/rank result

For the full equality relation xy=N, the exact matrix rank across the x|y split equals the number of eligible divisors represented on the chosen side.

This explains why preserving every possible witness can become expensive even when the threshold decision problem itself may admit a more compressed representation.

The result is diagnostic rather than a factoring algorithm.

## 7. RSA-size consequences: current status

There is presently no justified claim of practical RSA-2048 or RSA-3072 impact.

A future exp(O((ln N)^(2/3))) deterministic algorithm would still be asymptotically slower than GNFS's L_N[1/3] regime and therefore would not, by itself, constitute a practical RSA break.

The cryptographically consequential thresholds remain roughly:

1. **Uniform 2/3 construction:** important deterministic-factoring theorem, not practical RSA break.
2. **Break the downstream ~0.64/saturation barrier:** required for substantially lower exponents on this route.
3. **Approach L_N[1/3]:** enters the asymptotic regime relevant to GNFS.
4. **Improve the practical L_N[1/3] constant enough to beat GNFS:** direct RSA-security consequence.
5. **Obtain exponent below 1/3 with usable constants, quasipolynomial, or polynomial time:** major/catastrophic factoring-based cryptographic consequence.

## 8. Novelty status

The following remain plausible novelty candidates but require a dedicated literature audit before publication claims:

### A. Cogentic-specific universal-advice lemma

The observation that a polynomial-size, bit-length-universal perturbation family exists and can replace the manuscript's expensive deterministic enumeration **nonuniformly** appears new in this specific setting.

The probabilistic-method / advice pattern itself is classical.

### B. Polynomial-dictionary obstruction

The theorem excluding broad subexponential length-dependent polynomial dictionaries on infinitely many semiprimes appears potentially novel in its quantifier structure and application to this factoring route.

Its ingredients are classical; the combined theorem/application needs literature review.

### C. Exact rank formula

Useful structural observation, but likely too elementary to claim as major standalone novelty without stronger context.

## 9. Next research attack

The next phase should proceed in this order:

### R1 — Re-derive the Cogentic success predicate

Independently verify every analytic estimate needed by the advice lemma and downstream complexity ledger.

Do not inherit an unverified manuscript estimate into a claimed factoring theorem.

### R2 — Characterize the minimum pseudorandomness required

Rewrite the TryPair success proof to expose exactly:

- which coordinates need randomness;
- which pairwise/higher correlations are used;
- what arithmetic-progression equidistribution is required;
- what failure events must be simultaneously avoided.

### R3 — Search explicit families below the 2/3 budget

Attempt deterministic constructions whose complete enumeration and testing fit inside

    exp(O((ln N)^(2/3))).

The family need not be O(n) sized.

### R4 — Optimize aggregate coverage

Exploit the fact that downstream splitting needs enough successes, not necessarily success for every eligible prime.

### R5 — N-dependent relation generators

In parallel, search constructions outside the polynomial-dictionary obstruction.

### R6 — Stress finite-size relevance separately

Even if a new asymptotic bound is proved, independently estimate constants and memory/time at 2048 and 3072 bits before making any cryptographic-impact claim.

## Research integrity rule

A blank, blocked, timed-out, filtered, or otherwise missing assistant response is not a research result.

Only proofs, reproducible experiments, independently checkable calculations, or explicitly labeled conjectures should enter the factoring research record.

## Bottom line

The project has **not** factored RSA-2048 or RSA-3072 and has **not** found a polynomial-time factoring algorithm.

It has narrowed one promising deterministic-factoring route to a concrete constructive derandomization problem and established negative results that eliminate broad classes of naive shortcuts.

That is meaningful progress, but it must not be overstated.
