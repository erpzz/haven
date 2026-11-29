# Integer factoring research checkpoint — 2026-11-28

## Status

No practical classical algorithm for factoring properly generated RSA-2048 or RSA-3072 moduli was established in this research round.

This note records the strongest mathematical progress, the remaining bottleneck, and the results that currently appear potentially novel. It intentionally does **not** claim a practical RSA break.

Let
[
L = ln N,qquad n=lceil log_2 Nceil.
]

The current target remains a uniform deterministic improvement for general integer factoring, with polynomial time as the ultimate goal.

## 1. Short universal advice exists for the Cogentic perturbation search

Assuming the analytic success estimates in the 2026 Cogentic deterministic manuscript, the dominant four-dimensional perturbation enumeration admits a much smaller **nonuniform** replacement.

For every sufficiently large bit length (n), there exists advice of size

[
O(n^{7/4})	ext{ bits}
]

containing only (O(n)) candidate perturbation tuples per parameter group that works simultaneously for every eligible (n)-bit input and every required good factor-base prime.

The reason is that the discrete-Gaussian search distribution is controlled by a constant-size set of parameter triples ((A,U,L_0)) within one fixed bit length. Sampling (m=3n) tuples per parameter group and applying a union bound over all eligible ((N,ell)) pairs yields positive probability that one fixed list covers all of them simultaneously.

This is a nonuniform existence result. It does **not** supply an efficient deterministic constructor for the list.

### Consequence if the advice is handed to the algorithm

The manuscript's published perturbation search contributes an (L^{.75})-scale term. Replacing that search by the short advice list removes that term. The remaining downstream stages give a conservative bit-complexity upper bound of

[
exp(O(L^{.64}log L)).
]

Thus the apparent (L^{.75}) bottleneck is not information-theoretically necessary for the Cogentic search. The unresolved issue is **uniform construction**.

### Randomized-setup interpretation

The argument is stronger than an input-by-input success claim: one randomly sampled list can, with overwhelmingly high probability, work for all inputs of the same bit length simultaneously.

Conceptually, this gives a randomized-setup / deterministic-online viewpoint:

[
	ext{sample once for length }n
quadLongrightarrowquad
	ext{reuse the same list for all }n	ext{-bit inputs}.
]

At present this is mathematically interesting but not a practical cryptanalytic result.

## 2. Explicit uniform construction remains the key bottleneck

A uniform algorithm need not reproduce the optimal (O(n))-candidate advice list.

It would be enough to generate and test a family within total work

[
exp(O(L^{2/3}))
]

that preserves enough successful factor-base primes for the manuscript's downstream stages.

The correct target is weaker than pointwise hitting of every good prime.

If (operatorname{TryPair}(N,ell,t)) denotes the manuscript's success predicate for candidate tuple (t), it is sufficient to construct candidates such that, for each eligible (N),

[
#{ell:exists tin S_N, operatorname{TryPair}(N,ell,t)=1}
]

exceeds the downstream acceptance threshold.

This suggests attacking **aggregate coverage** rather than demanding a universal pointwise hitting set.

### Why ordinary density arguments are insufficient

High marginal success probability does not imply that a small explicit set hits every joint success predicate. A method of conditional expectations would require an efficiently computable conditional-failure estimate or a structural characterization of the actual arithmetic success event.

The next mathematical question is therefore:

> What limited-independence, pseudorandom, algebraic-design, or arithmetic-sampler properties are actually consumed by the Cogentic success proof?

If the proof only needs low-order correlations or a restricted predicate class, then a much smaller explicit sample space may suffice.

## 3. Polynomial-value exponent dictionaries have a general obstruction

Consider any sequence of length-dependent dictionaries of nonzero integer polynomials whose combined degree/coefficient-description budget is (2^{o(n)}).

Allow an algorithm, after seeing (N), to choose any subset of values (f(N)), add small primes up to a (2^{o(n)}) bound, and form exponents using arbitrary products, powers, LCMs, and exact cancellations, provided no new prime support is introduced.

Then there are infinitely many odd semiprimes

[
N=pq
]

for which every admissible exponent misses a required prime divisor of both (p-1) and (q-1).

The proof uses auxiliary primes, root counting modulo those primes, the Chinese Remainder Theorem, and Linnik-type prime-in-progression existence.

### Interpretation

This rules out a broad family of "clever fixed formulas in (N)" as a universal route to the needed exponents.

It does **not** exclude constructions that create new prime support from genuinely input-dependent relations, including:

- determinants of (N)-dependent relation matrices;
- gcd-derived integers;
- modular remainders reused as integers;
- resultants of input-dependent polynomials;
- continued-fraction relations;
- lattice kernels or relation extractions.

This strongly suggests prioritizing **relation generation** over larger menus of predetermined polynomial values.

## 4. Exact rank of the thresholded multiplication witness matrix

For

[
xy=N,qquad 2le xle t,
]

form the ordinary 0-1 matrix with rows indexed by (x) and columns by (y).

Its rank over every field is exactly

[
#{dmid N:2le dle t}.
]

For squarefree (N) with (k) distinct prime factors and (t=lfloorsqrt Nfloor), this becomes

[
2^{k-1}-1.
]

Thus any representation that preserves every witness continuation across the operand cut can require exponentially many states for divisor-rich inputs.

This is **not** a lower bound on the least-factor threshold decision problem itself. It only rules out one broad style of witness-preserving compression.

## 5. Current novelty assessment

These claims have not been established as formally new by a complete literature review, but the following currently appear potentially novel:

1. **Cogentic-specific universal short-advice lemma** — a polynomial-size advice string per bit length replacing the manuscript's dominant perturbation enumeration.
2. **The resulting nonuniform complexity ledger** — removal of the (L^{.75}) search term, leaving (exp(O(L^{.64}log L))) downstream work when advice is supplied.
3. **The length-dependent polynomial-dictionary obstruction** — a simultaneous CRT/Linnik construction defeating every subexponential polynomial-value dictionary in the stated model.
4. **Randomized setup / deterministic online interpretation** — one sampled advice list can cover all same-length inputs simultaneously.

The generic union-bound/advice technique itself is classical; any novelty lies in the application, quantifiers, and factoring consequences.

## 6. Highest-value next research questions

### A. Verify the manuscript dependencies independently

Before building further deductions on top of the Cogentic framework, independently verify the exact propositions used for:

- Gaussian mass in the permitted box;
- success probability of the extractor;
- density of good factor-base primes;
- rank and smoothness conditions;
- downstream saturation and splitting bounds.

### B. Derandomize only the needed aggregate coverage

Search for an explicit sample family of total construction-plus-testing cost

[
exp(O(L^{2/3}))
]

that preserves enough successful (ell)'s per input.

Candidate mathematical tools to examine:

- limited independence;
- small-bias spaces;
- orthogonal arrays;
- explicit expanders and dispersers;
- arithmetic samplers;
- deterministic discrepancy bounds;
- conditional-expectation surrogates tailored to the actual TryPair predicate.

Generic density-only arguments are insufficient; any successful construction must exploit the real arithmetic predicate.

### C. Exploit input-specific relation generators

Prioritize constructions that can introduce new prime support from (N)-dependent relations rather than fixed polynomial values.

Examples of theoretical directions:

- relation matrices whose determinants encode useful factors of (p-1) or (q-1);
- lattice-derived relations;
- continued-fraction or simultaneous-approximation structures;
- resultants of input-dependent relations;
- gcd and modular-remainder recurrences.

### D. Attack the downstream (L^{.64}log L) bottleneck

Even a successful (2/3)-scale explicit constructor would leave the saturation/splitting stages as the next barrier.

Any path toward (1/2), (1/3), or polynomial time will require new structure there as well.

## 7. Cryptographic significance threshold

The present results do **not** threaten deployed RSA-2048/3072.

A useful hierarchy is:

[
	ext{short advice existence}
ightarrow
	ext{uniform }2/3	ext{ construction}
ightarrow
	ext{improved downstream saturation}
ightarrow
L_N[1/3,c]	ext{-scale competition}
ightarrow
	ext{practical improvement over GNFS}
ightarrow
operatorname{poly}(log N)	ext{ factoring}.
]

Only the later stages would create direct real-world cryptographic consequences.

If practical factoring of ordinary RSA-size moduli were eventually achieved, the impact would extend beyond RSA encryption to RSA signatures, PKI, DNSSEC, RSA-backed authentication, Rabin/quadratic-residuosity systems, Paillier and related composite-residuosity cryptosystems, Strong-RSA constructions, RSA accumulators, and RSA hidden-order/VDF systems.

## Research integrity

No RSA-2048 or RSA-3072 modulus was factored by this work.

No polynomial-time factoring algorithm has been obtained.

No new uniform general deterministic factoring bound has yet been established.

The strongest current outcome is a sharper characterization of where the remaining search must become constructive rather than merely probabilistic.
