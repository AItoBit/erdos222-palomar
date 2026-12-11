# Erdős Problem 222: sums-of-two-squares gaps

Write `s(k)` for the increasing sequence of nonnegative sums of two squares,
beginning at 0. This project proves:

- `Erdos222.sumTwoSq_gap_le`: the gap is at most `2 + (64 * (s(k) + 1))^(1/4)`.
- `Erdos222.sumTwoSq_gap_isBigO`: the gaps are `O(s(k)^(1/4))`.
- `Erdos222.sumTwoSq_gap_unbounded`: for every natural `L`, some gap is at least `L`.

The upper bound preserves the exponent of
[Bambah–Chowla's theorem (1947), p. 103](https://insa.nic.in/writereaddata/UpLoadedFiles/PINSA/Vol13_1947_2_Art05.pdf),
not its sharper explicit constant. The lower result uses the Chinese remainder
theorem and primes congruent to 3 modulo 4.
[Erdős (1951), pp. 103–104](https://old.renyi.hu/~p_erdos/1951-13.pdf)
records an earlier lower bound by Turán and proves a stronger bound.
The Turán, Erdős and Richards quantitative lower bounds are not proved here.
No solution of the open question about optimal gaps is claimed.

The proof bodies are reused from
[Formal Conjectures PR #6785 (immutable input)](https://github.com/AItoBit/formal-conjectures/blob/5fc3977ba5bf5b8ca2ee699c2541b1e883db7fdf/FormalConjectures/ErdosProblems/222.lean),
under Apache-2.0. Alexander (AItoBit) authored the original formalization.
Challenge and Solution declare the same two definitions independently; the
Challenge imports only Mathlib. The only intentional proof holes are in Challenge.

## Preflight

The standalone package builds with Lean 4.35.0-rc2 and Mathlib
`065356127b1dc0016f66b7283ce0ce2c4055aa55`. All three Solution targets report
only `propext`, `Classical.choice`, and `Quot.sound` under `#print axioms`.
Independent Comparator replay is checked by the pinned Palomar reusable workflow.

On Linux with elan, Python 3, Ruby and bubblewrap:

```sh
python3 scripts/check-lean-sources.py
ruby scripts/validate-formalization.rb
scripts/verify-comparator.sh
lake build Challenge Solution
```

After preflight and provenance checks, submit a public pinned commit with
`comparator.json` at <https://submit.palomar-registry.org/>.
