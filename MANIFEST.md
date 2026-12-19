# MANIFEST — GoldbachCircleToolkit modules for dependency adaptation (2026-12-19, v2)

- Built with the project's pinned environment: Lean 4.36.0 (commit 611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9), Mathlib fc4f59e577feb1a4956671bc04ac18aaaf8cd842.
- Rebuild command: `lake env lean -R <root> -o <out>/GoldbachCircleToolkit/<Module>.olean <root>/GoldbachCircleToolkit/<Module>.lean` (6/6 exit 0, 2026-12-19).
- Modules import only `Mathlib`; no project-internal imports.
- No `sorry`; axioms only `[propext, Classical.choice, Quot.sound]`.
- Module names: `GoldbachCircleToolkit.DigitSumKit`, `GoldbachCircleToolkit.DivisorFilterReindexKit`, `GoldbachCircleToolkit.DivisorsOddCountKit`, `GoldbachCircleToolkit.FrobeniusNumberKit`, `GoldbachCircleToolkit.PeriodicSumBoundKit`, `GoldbachCircleToolkit.SingularSeriesBoundsKit`.
- Sources are sha256-identical to the modules in the toolkit PRs: #579 (merged), #893, #896, #897, #898, #900 (open, both gates green when packaged).

| file | bytes | sha256 |
|---|---:|---|
| GoldbachCircleToolkit/DigitSumKit.lean | 4216 | `f2423b4d4cdee4c62299ab5e271b1b74231fffb433c87b9a3b2587f395a07e48` |
| GoldbachCircleToolkit/DigitSumKit.olean | 181208 | `8b9a00b12aa8faaed861ed553944bcb441010b25574eb872981b5a8ceeb92d04` |
| GoldbachCircleToolkit/DivisorFilterReindexKit.lean | 4900 | `3b46bc3f7cc5f38accb435dbce1ee5bf990ce703cd052c1ac87042e11ec2c6dc` |
| GoldbachCircleToolkit/DivisorFilterReindexKit.olean | 75376 | `cb4629d090ac4e9b04c4d017f1fd0d4c922e54c40af851a56a1e90631d08a4f2` |
| GoldbachCircleToolkit/DivisorsOddCountKit.lean | 2553 | `e3e74b388026991efc0cf42901a1ae5f4cd08f9dff2b6f957a719ce39dde80a6` |
| GoldbachCircleToolkit/DivisorsOddCountKit.olean | 87584 | `ef1ade5e7b97b6ef356f641aca26e596f82b74cb739bcde48caed4257ba5bede` |
| GoldbachCircleToolkit/FrobeniusNumberKit.lean | 4415 | `1985b136f9e0de7151b5aaa939a14b9b78c9e2efba8d69e979a81ec3367bcd70` |
| GoldbachCircleToolkit/FrobeniusNumberKit.olean | 487360 | `69d14ad3099abc4155452cb9af1242e714cb5d6ca87b6c8c8b98d65caa527e4e` |
| GoldbachCircleToolkit/PeriodicSumBoundKit.lean | 3548 | `1c0958b371fe45e4fd44f2a08f26d2d46b9ae695afc1ed27327055ef82e7c707` |
| GoldbachCircleToolkit/PeriodicSumBoundKit.olean | 100592 | `763c370ca40c9c4ea93358d6e5728f0e1c8e8dead314720d27f2df50fdabccd9` |
| GoldbachCircleToolkit/SingularSeriesBoundsKit.lean | 4252 | `4716900ae365a17fac22c3be5f393c358964adeb3a8eb25ee849af61f3f2cb88` |
| GoldbachCircleToolkit/SingularSeriesBoundsKit.olean | 113304 | `7f6cc4e04cd20c1de3c87172606b54066a188bcb1bf325e3e0ebfd290ac59e0f` |
