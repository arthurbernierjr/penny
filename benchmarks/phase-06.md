# Penny · Sign once and recover safely

December 18, 2026 · Node 24.13.0 · Linux x64 · Stellar SDK 17.5.0 · Kofu 2.0.4

## Emotional Support Potatoes

Penny verified **1,031 wallet responses per second** for an expired two-operation issue and lock signed by a temporary key. Verification decodes both transactions, compares their exact bodies, checks the source and signature hint, hashes for Stellar testnet and verifies the signature. This excludes wallet interaction, disk syncing, network and ledger time. It does not measure chain throughput.

## Same-process comparison

Median operations per second over nine rotating passes after warmup. The saved Phase 5 build used the same runtime, dependencies and fixtures.

| Workload | Phase 5 | Phase 6 | Change |
| --- | ---: | ---: | ---: |
| Four reference amounts | 10,001,738 | 10,265,228 | +2.63% |
| Single payment and hash | 25,634 | 25,492 | −0.55% |
| 512 varied amounts | 8,496,307 | 8,460,794 | −0.42% |
| 512 varied plans | 24,878 | 24,851 | −0.11% |
| Full consequence preview | 4,106 | 4,064 | −1.02% |
| Full release verification | 4,115 | 4,122 | +0.17% |

The direct Stellar SDK builder measured 24,929 equivalent single payments per second. Penny finished 2.26% ahead in this run. Treat the small differences as approximate parity until repeated measurements show a trend.

Other rates per second were 143,252 project parses, 10,220 reads with previews, 21,673 single reviews, 71,412 wallet quotes, 17,484 public Kofu page renders and 17 complete site bundles with PNG and metadata. Run `npm run bench -- --compare /trusted/phase-5/checkout` against a compiled checkout to repeat the comparison.

## Recovery evidence

All 73 current tests passed including 61 acceptance tests. All 25 compiled modules reached 100% lines, branches and functions. Both legacy suites and both Chromium tests passed. In the crash test a simulated RPC endpoint took the signed SPUD issue and killed the CLI process before acknowledging it. A second CLI found the saved digest and matched the exact signed envelope. Reopening returned the same receipt. A separate clean package install recovered another simulated interruption. No live transactions were sent.
