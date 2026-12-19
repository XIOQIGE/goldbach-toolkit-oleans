# goldbach-toolkit-oleans

Prebuilt `.olean`s (plus sources) of two general-purpose modules of
[`goldbach-grh-circle-toolkit`](https://github.com/goldbach-proofs-resources/goldbach-grh-circle-toolkit),
compiled with the `goldbach-proofs` pinned environment so they can be imported directly:

- Lean `4.36.0` (commit `611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9`)
- Mathlib `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`

| bundle | sha256 |
|---|---|
| `goldbach-toolkit-oleans-2026-12-19.tar.gz` | `3122366f390439d81e2f2b610f7c8cfaca6171ca99bcfd2a1c138ac2edf9c6a7` |

Modules:

- `GoldbachCircleToolkit.SingularSeriesBoundsKit` — the Goldbach singular-series factor
  `∏_{p | m, p > 2} (p - 1)/(p - 2)`: `1 ≤`, `> 0`, `= 1` at `m = 1`, monotone under
  divisibility, multiplicative on coprime arguments.
- `GoldbachCircleToolkit.DigitSumKit` — base-`b` digit sum: value below the base, invariance
  under `b ^ k`, congruence mod `b - 1`, `≤ n`, positivity.

`MANIFEST.md` in the bundle lists the per-file SHA-256. The bundle was produced for the
dependency adaptation window (goldbach-proofs issue #12599).
