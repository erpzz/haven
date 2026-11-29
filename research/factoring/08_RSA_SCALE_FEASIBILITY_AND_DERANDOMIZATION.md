# RSA-Scale Factoring Research — Feasibility, Barriers, and Safe Next Directions

Status: research note, 2026-11-28.
Scope: theoretical algorithm research and public/synthetic benchmarking only. This note does not provide an operational procedure for compromising real third-party RSA keys.

## Executive result

No practical classical method for factoring RSA-2048 or RSA-3072 was found.

The current phase-3 Haven result remains mathematically interesting because it isolates a specific nonuniform shortcut in Cogentic's deterministic search: a short perturbation list exists for every bit length and can simultaneously cover all eligible inputs of that length, conditional on the manuscript's analytic success estimates. The unresolved problem is making such a list explicit within a uniform time budget.

The main conclusion of this round is that there are now **three distinct targets**, and they should not be conflated:

1. **Uniform deterministic asymptotic improvement** — construct enough successful Cogentic candidates within exp(O((ln N)^(2/3))) total work.
2. **Practical factoring improvement** — reduce the actual finite-size cost of factoring public/synthetic RSA-style moduli.
3. **RSA-2048/3072 consequence** — reach an algorithm whose constants and asymptotics beat current GNFS at deployed sizes.

Target 1 would be a genuine theoretical advance. It would not, by itself, achieve target 3.

## Current public baseline

As of 2026-11-28:

- recent RSA challenge records are still GNFS engineering achievements rather than new asymptotic algorithms;
- Cognition reports RSA-260 required about 4,900 GPU-days (~13.5 GPU-years);
- Cognition estimates RSA-1024 at roughly $30M using standard GNFS scaling and states RSA-2048 is about a billion times harder than RSA-1024 for that implementation family;
- Google/Cogentic has published an unrefereed claimed Las Vegas complete-factoring algorithm with expected time L_N[1/3,105];
- Cogentic has separately published an unrefereed claimed deterministic exp(O((ln N)^(3/4))) algorithm;
- the claimed Lean artifacts for those November 25 manuscripts were not public when checked.

The L_N[1/3,105] result, even if correct, is asymptotically important but has a constant far too large to threaten deployed RSA.

## Finite-size reality check

Let L = ln N.

For RSA-2048:

- L ≈ 1419.6;
- heuristic GNFS L[1/3,(64/9)^(1/3)] exponent proxy ≈ 116.9 bits;
- Cogentic L[1/3,105] exponent proxy ≈ 6382 bits;
- claimed deterministic 3 L^(3/4) exponent proxy ≈ 1001 bits;
- a unit-constant exp(L^(2/3)) proxy ≈ 182 bits;
- the phase-3 remaining L^.64 log L term with unit constant is still ≈ 1090 bits at this finite size.

For RSA-3072:

- heuristic GNFS proxy ≈ 138.7 bits;
- Cogentic L[1/3,105] proxy ≈ 7575 bits;
- deterministic 3 L^(3/4) proxy ≈ 1357 bits;
- unit-constant exp(L^(2/3)) proxy ≈ 239 bits;
- unit-constant L^.64 log L proxy ≈ 1492 bits.

These are asymptotic-function comparisons, not runtime estimates. Unknown constants and implementation factors matter enormously.

They make one point clear:

> A 3/4 -> 2/3 deterministic exponent improvement can be mathematically major while remaining irrelevant to practical RSA-2048/3072.

To produce real cryptographic consequences, a new method probably needs one of:

- exponent below 1/3 with sane constants;
- L[1/3,c] with c materially below the GNFS constant ~1.923;
- a qualitatively new special-structure attack applicable to deployed RSA key generation;
- or polynomial/quasipolynomial behavior with practical constants.

## What phase 3 actually bought us

The important structural observation is nonuniform.

Conditional on the Cogentic analytic estimates, there exists for each sufficiently large binary length n a short advice object containing O(n) perturbation candidates per parameter group that succeeds simultaneously for every eligible n-bit input and all required good primes.

This implies:

- the enormous deterministic enumeration is not information-theoretically necessary;
- one fixed candidate family can, in principle, cover an entire bit length;
- the unresolved barrier is explicit uniform construction.

This is a sharper research target than searching for arbitrary new factoring formulas.

## Relax the target further

The existential advice proof is stronger than the downstream factoring algorithm requires.

The downstream algorithm does not need every good factor-base prime to be hit.

It only needs sufficiently many successful primes for each N.

Therefore the uniform target should be weakened from:

> explicit list hits every successful (N, ell) pair

to:

> explicit/input-dependent list produces enough successful ell for every N.

This potentially changes the combinatorics substantially.

It suggests studying **aggregate coverage** rather than pointwise hitting.

Define informally:

    coverage_N(t) = number of factor-base primes ell for which candidate t makes TryPair succeed.

A deterministic candidate generator need not reproduce the probabilistic optimum. It only needs enough total coverage within the exp(O(L^(2/3))) budget.

## Speculative route A — classify the TryPair predicate

The most promising abstract route is to prove that the success predicate seen by the perturbation coordinates belongs to a pseudorandomness-friendly class.

Relevant existing toolkits include:

- PRGs for low-degree polynomial threshold functions under Gaussian measure;
- bounded/low-degree polynomial PRGs;
- read-once / branching-program hitting sets;
- explicit samplers / epsilon-approximations;
- limited-independence constructions.

A concrete example already exists in the literature: Kane constructed a polylogarithmic-seed PRG for degree-2 threshold functions under Gaussian measure.

2026 complexity work also contains new explicit hitting sets for restricted algebraic branching programs and improved PRGs for low-degree polynomials.

None of those results automatically applies to Cogentic's TryPair.

The key missing theorem is:

> reduce or approximate the full success predicate — including congruence, smoothness, rank, acceptance guards, and Gram conditions — by a function class that an explicit sampler can provably fool.

If this succeeds, the candidate family could become explicit without enumerating the whole four-dimensional Gaussian box.

## Speculative route B — derive a pessimistic estimator

The classical method of conditional expectations would construct one candidate coordinate at a time if we had an efficiently computable lower bound on the number/probability of successful completions.

The current phase-3 note correctly identifies why the published density estimates are insufficient: high marginal density does not imply that a chosen pair of coordinates intersects the joint success set.

The research target should therefore be:

> construct an efficiently evaluable pessimistic estimator for conditional TryPair failure.

Possible sources of structure to inspect:

- Gram-matrix positivity;
- smoothness probability bounds conditioned on partial coordinates;
- arithmetic-progression equidistribution with coordinates fixed;
- monotone lower bounds on extractor acceptance;
- aggregate success across many factor-base primes rather than one fixed prime.

If a conditional lower bound survives partial fixing, deterministic construction becomes much more plausible.

## Speculative route C — input-dependent coverage search

The nonuniform universal list is stronger than necessary.

A uniform algorithm may exploit N directly.

For a fixed N the system can:

- know the relevant factor-base range;
- test completed candidate tuples;
- maintain which primes have already succeeded;
- stop when the downstream threshold is met.

The hard part is generating a small enough structured candidate space.

This shifts the research question from universal derandomization to:

> can N-specific arithmetic relations create a structured family of exp(O(L^(2/3))) or fewer candidates with guaranteed aggregate coverage?

This is especially attractive because the polynomial-dictionary obstruction from phase 3 explicitly leaves N-specific relation operations open.

## Speculative route D — exploit operations outside the polynomial-dictionary obstruction

The phase-3 negative theorem kills a broad class of shortcuts based only on prime support already present in a small length-dependent collection of f(N) values.

It does not rule out operations that create new support from N-specific relations.

Candidate mathematical objects worth studying at the theorem level include:

- determinants of relation matrices depending on N;
- resultants of N-dependent polynomial pairs;
- gcd-derived integers;
- continued-fraction invariants;
- lattice kernels / minors;
- modular remainders subsequently lifted to integers;
- relation extraction from the same arithmetic structure used by TryPair.

The research principle is:

> stop searching for a clever static menu of N±1-style values; search for structures generated by relations specific to the input.

## Speculative route E — attack practical constants separately

A theoretical 2/3 deterministic result and practical RSA factoring are different research programs.

For practical public/synthetic benchmarks, ask whether any Cogentic-derived relation mechanism can improve:

- relation yield;
- polynomial-selection quality;
- linear-algebra sparsity;
- candidate rejection cost;
- parallel efficiency;

without assuming that its asymptotic deterministic proof is the right practical implementation.

This work should be benchmarked only on public challenge numbers or self-generated synthetic moduli.

A constant-factor improvement in GNFS would be operationally interesting but still nowhere near enough for RSA-2048.

## Speculative route F — quantify the model of success

There are several increasingly strong outcomes:

### F0 — nonuniform theorem

Already obtained conditionally from the manuscript:

    short advice exists.

### F1 — randomized setup, deterministic online

Sample one list for bit length n, then use it deterministically for all n-bit inputs.

The union-bound proof suggests this should work with overwhelming setup probability, again conditional on the manuscript's success estimates.

This is not a uniform deterministic algorithm, but it is conceptually stronger than per-input luck.

### F2 — explicit uniform sampler

Construct the list from n alone within sub-L^.75 work.

### F3 — input-specific deterministic sampler

Construct enough successful candidates from N within exp(O(L^(2/3))) total work.

This is sufficient for the proposed deterministic 2/3 result.

### F4 — break the downstream saturation bottleneck

Even after F3, the L^.64 log L downstream term and splitter structure must be improved to approach the 1/2 region.

### F5 — enter the 1/3 regime

Only here does the research begin to approach the asymptotic class of GNFS.

### F6 — practical RSA consequence

Need a useful constant and finite-size implementation competitive with or better than GNFS.

## High-value falsification questions

Before investing heavily in a derandomization construction, answer:

1. Does TryPair success remain constant-density after conditioning on one coordinate?
2. After two coordinates?
3. Can the published one/two-point Gaussian bounds be upgraded to conditional versions?
4. Can the smoothness/rank portion be bounded by low-degree moments?
5. Is the success predicate approximable by low-degree polynomial threshold functions under the actual discrete Gaussian?
6. What is the empirical VC/pseudodimension of success sets on synthetic small instances?
7. Does a k-wise-independent replacement preserve observed success rates?
8. Does a low-discrepancy deterministic lattice sample preserve success?
9. Does aggregate ell coverage concentrate more strongly than individual-pair success?
10. Can N-specific relation-derived candidates outperform length-only deterministic samples?

These experiments do not prove theorems, but they can identify which proof direction is worth pursuing.

## Safe experimental ladder

Use:

- tiny exact instances where exhaustive enumeration is possible;
- self-generated semiprimes with known factors;
- already-solved public RSA challenge numbers for validation;
- synthetic key sizes chosen for tractable controlled experiments.

Do not use third-party production public keys as targets.

For each test family measure:

- candidate-list size;
- success density;
- aggregate factor-base coverage;
- correlation between candidates;
- effect of limited independence;
- effect of deterministic low-discrepancy replacement;
- time spent in candidate generation vs downstream stages.

## What would count as a real breakthrough

### Theoretical

A proof of uniform deterministic complete factoring in:

    exp(O((ln N)^(2/3)))

using the existing downstream Cogentic structure would materially improve the claimed deterministic exponent.

### Major

A rigorous general factoring algorithm below the L[1/3] exponent barrier.

### Cryptographically consequential

An algorithm demonstrated to factor RSA-2048-class public challenge/synthetic moduli with realistic resources, or a rigorously supported complexity/cost model that makes that feasible.

### Catastrophic to RSA

A practical polynomial/quasipolynomial algorithm or another general method making RSA-2048/3072 inexpensive.

Nothing in the current research reaches the latter two levels.

## Recommended next research attack

The best next step is **not** to attempt RSA-2048 directly.

It is to characterize the actual TryPair success predicate well enough to answer:

> Is its constant-density Gaussian success derandomizable by an explicit structured sampler substantially smaller than the published enumeration?

Suggested order:

1. derive exact symbolic dependence of every TryPair acceptance test on the four perturbation coordinates;
2. separate deterministic algebraic tests from smoothness/random-looking tests;
3. identify the minimum independence/moment information used by each analytic lemma;
4. test k-wise / low-discrepancy / algebraic sample families on small exact instances;
5. attempt a conditional-success lower bound or pessimistic estimator;
6. only then attempt an explicit sub-L^.75 hitting family proof.

The real mathematical bottleneck is now sufficiently narrow to attack directly.

## Sources

- Haven phase-3 research note, "Integer factoring, phase 3: what information must the search use?"
- Google Research / Cogentic, "Unconditional Integer Factorization in Time L_N[1/3, O(1)]" (2026, unrefereed).
- Google Research / Cogentic, "Unconditional Deterministic Subexponential Integer Factoring and Quadratic Nonresidue Construction" (2026, unrefereed).
- Eric Lu / Cognition, "Factoring RSA-260" (2026).
- Daniel M. Kane, "A Polylogarithmic PRG for Degree 2 Threshold Functions in the Gaussian Setting", CCC 2015.
- 2026 ECCC work on explicit hitting sets / PRGs for restricted algebraic computation.
