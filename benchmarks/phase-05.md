# Penny · Phase 5 release rehearsal

December 18, 2026 · Node 24.13.0 · Linux x64 · Stellar SDK 17.5.0 · Kofu 2.0.4

## Emotional Support Potatoes

The offline rehearsal built and decoded **4,180 complete reports per second**. Each report includes the treasury trustline, home domain, atomic issuance and lock, and a later one-potato gift. Independent rebuild and comparison verified **4,046 reports per second**. These are new workloads. They include no network round trips or signing and do not measure Stellar network capacity.

## Same-process comparison

The harness checked identical wire output and rotated workloads over nine measured passes after warmup. Values are median operations per second. The earlier checkout includes the Phase 4 performance fixes.

| Workload | Before Phase 5 | Phase 5 | Change |
| --- | ---: | ---: | ---: |
| Four reference amounts | 10,004,396 | 9,981,276 | −0.23% |
| One SPUD issue plan and hash | 25,466 | 26,065 | +2.35% |
| 512 varying amounts | 8,346,600 | 8,449,529 | +1.23% |
| 512 varying plans | 24,848 | 25,271 | +1.70% |

The direct high-level Stellar SDK builder reached 24,825 equivalent single payments per second. Penny measured 5.0% higher in this run. The comparison applies only to building and hashing one expired unsigned payment. Penny uses the SDK internally. Small changes in either direction can be runtime variation.

Other rates per second were 140,772 project parses, 10,372 read-and-preview cycles, 21,825 single payment reviews, 70,626 wallet quotes, 17,499 Kofu site HTML renders and 17 full site exports with PNG and metadata. The single-payment review was 2.9% below the previous separate run of 22,473 per second. This workload had no same-process baseline.

## Verification

Use `npm run bench` or `npm run bench -- --compare /path/to/trusted/prior/checkout` with a compiled prior build. Use `npm run acceptance`, `npm run check` and `npm run test:browser` for correctness. The 50 acceptance tests are included in the current 62 tests. All 21 compiled modules reached 100% line, branch and function coverage. Both Chromium checks passed at 320, 390, 768, 820 and 1440 pixels. Both legacy suites passed separately.

The public example addresses were also read on testnet at ledger 6,323,461. The distributor was inactive and the administrator unknown. Penny built no envelopes in that read. The four-envelope rehearsal uses fictional balances and permissions. No funds moved.
