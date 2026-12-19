# Penny · SPUD performance before Phase 5

December 18, 2026 · Node 24.13.0 · Linux x64 · Stellar SDK 17.5.0 · Kofu 2.0.4

## Same-run comparison

The previous build and the revised build used the same dependencies, input fixtures and Node process. The harness rotated the starting workload on each of nine measured passes after warmup. Rates are median operations per second. The fixed planning case is the expired, unsigned 104 SPUD payment to Goat Cafe.

| Workload | Phase 4 baseline | Revised Penny | Throughput change |
| --- | ---: | ---: | ---: |
| Four reference amounts, round trip | 3,216,686 | 10,045,255 | 3.12× |
| Build and hash the SPUD preview | 22,655 | 26,067 | +15.1% |
| 512 varying amounts, round trip | 2,718,537 | 8,143,760 | 3.00× |
| 512 varying amounts and sequences, build and hash | 21,457 | 25,290 | +17.9% |

The direct high-level Stellar SDK builder produced 25,395 equivalent previews per second. The prior implementation trailed it by 10.8%. The new planner finished 2.6% ahead in this run. Treat this small lead as approximate parity. It applies only to this one-operation preview. Penny itself uses the Stellar SDK for typed XDR, serialization and hashing.

Amount handling now shifts validated decimal digits directly. The planner creates the typed payment and envelope from exact integers. It validates the issuer once through the asset helper, checks the distributor separately, and computes the next sequence without mutating an SDK account. It caches no plans, credentials or balances.

## Other workloads

| Workload | Recorded Phase 4 | This run |
| --- | ---: | ---: |
| Parse project | 131,578 | 140,397 |
| Parse and preview | 9,301 | 10,428 |
| Rebuild, compare and decode | 19,598 | 22,473 |
| Wallet check and quote | 62,761 | 70,344 |
| Kofu HTML render | 17,437 | 17,237 |
| Full site bundle with PNG and TOML | 17 | 16 |

The last table compares separate runs with different workload rotations. Both site measurements were lower. No Kofu rendering or site-generation code changed. The full site rate is rounded to a whole number with only two builds per batch.

## Reproduce and verify

Use `npm run bench` for the normal suite. For a paired run, first build a trusted Phase 4 checkout with the same locked dependencies. In the revised checkout, run `npm run bench -- --compare /path/to/phase-4`. The comparison loads that checkout’s compiled module. It checks all 512 varying inputs before timing, then verifies the checksum of every measured batch.

The separate SPUD acceptance suite compares 240 envelope and hash combinations with the SDK’s high-level TransactionBuilder. The amount suite checks 4,096 deterministic values plus decimal and int64 boundaries against independent BigInt arithmetic. All 40 acceptance tests and all 52 current tests passed. The historical runs passed 106 acceptance tests and 121 full tests. Both compiled suites retained 100% line, function and branch coverage. Kofu passed both themes at five viewport sizes. No live network or signed transactions were needed.
