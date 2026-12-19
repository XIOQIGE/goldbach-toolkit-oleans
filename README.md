# goldbach-toolkit-oleans

Prebuilt `.olean`s (plus sources) of general-purpose modules of
[`goldbach-grh-circle-toolkit`](https://github.com/goldbach-proofs-resources/goldbach-grh-circle-toolkit),
compiled with the `goldbach-proofs` pinned environment so they can be imported directly:

- Lean `4.36.0` (commit `611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9`)
- Mathlib `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`

| bundle | modules | sha256 |
|---|---|---|
| `goldbach-toolkit-oleans-2026-12-19.tar.gz` | 2 | `3122366f390439d81e2f2b610f7c8cfaca6171ca99bcfd2a1c138ac2edf9c6a7` |
| `goldbach-toolkit-oleans-2026-12-19-v2.tar.gz` | 6 | `a6d85c714ac06796d69f4e5ce4f872b7028740e0113a12a7d2e2b8c785f1f0ce` |

Modules in the v2 bundle:

- `GoldbachCircleToolkit.SingularSeriesBoundsKit` — the Goldbach singular-series factor
  `∏_{p | m, p > 2} (p - 1)/(p - 2)`: `1 ≤`, `> 0`, `= 1` at `m = 1`, monotone under
  divisibility, multiplicative on coprime arguments.
- `GoldbachCircleToolkit.DigitSumKit` — base-`b` digit sum: value below the base, invariance
  under `b ^ k`, congruence mod `b - 1`, `≤ n`, positivity, zero test.
- `GoldbachCircleToolkit.FrobeniusNumberKit` — the Frobenius number `a * b - a - b` of two
  coprime integers (non-representability, representability above it, `IsGreatest`).
- `GoldbachCircleToolkit.DivisorsOddCountKit` — the number of divisors of `n ≠ 0` is odd
  exactly when `n` is a square.
- `GoldbachCircleToolkit.PeriodicSumBoundKit` — for a `q`-periodic zero-mean `f` with
  `‖f n‖ ≤ D`, every partial sum has norm at most `q * D`.
- `GoldbachCircleToolkit.DivisorFilterReindexKit` — filtered divisor sums and the
  complementary-divisor reindexing.

`MANIFEST.md` in the bundle lists the per-file SHA-256. The bundles were produced for the
dependency adaptation window (goldbach-proofs issue #12599).
