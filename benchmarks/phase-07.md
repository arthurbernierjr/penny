# Penny Phase 7 · Emotional Support Potatoes

December 18, 2026 · Node 24.13.0 · Linux x64 · Stellar SDK 17.5.0 · Kofu 2.0.4

The new [audit](../docs/rehearsal.md) replayed **3,533 distributions per second** from recorded testnet evidence. Each pass parses the two transaction envelopes, checks their hashes and operations, decodes the issuer, contract and both trustlines, reconciles outstanding supply and asserts the 103/1 split. The measurement includes simulated Fetch responses and JSON decoding. It excludes live network latency and ledger settlement.

## Same-process comparison

The compiled Phase 6 snapshot shared the runtime, dependencies and inputs with Phase 7. Rates are median operations per second from nine rotating passes after warmup. The audit runs separately in serial batches of 150 after one warmup batch.

| Workload | Phase 6 | Phase 7 | Change |
| --- | ---: | ---: | ---: |
| Four reference amounts | 9,736,990 | 10,081,046 | +3.53% |
| Single payment and hash | 23,556 | 23,388 | −0.71% |
| 512 varied amounts | 8,031,087 | 8,115,667 | +1.05% |
| 512 varied plans | 23,078 | 23,360 | +1.22% |
| Full consequence preview | 3,785 | 3,851 | +1.74% |
| Full release verification | 3,758 | 3,734 | −0.64% |

The equivalent direct SDK builder measured 23,161 payments per second. Penny was 0.98% ahead. The two small declines versus Phase 6 are worth tracking. This one run cannot establish a sustained slowdown or advantage.

Other rates per second were 133,334 project parses, 9,499 reads with previews, 20,384 single reviews, 65,348 wallet quotes, 983 signature checks, 16,564 Kofu page renders and 16 full site exports with PNG and metadata.

Run `npm run bench -- --compare /trusted/phase-6/checkout` against a built snapshot. Without a snapshot run `npm run bench`. Neither command contacts Stellar.

## Checks

All 79 current tests passed, including the 67-test acceptance selection. All 27 compiled modules reached 100% lines, branches and functions. Both historical suites passed with 106 and 121 tests, as did both Chromium tests. A separate HTTPS check of the live receipt passed at 320, 390, 768 and 1,440 pixels. The installed tarball reproduced the offline preview and independently checked the live evidence.
