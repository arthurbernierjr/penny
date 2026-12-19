# Phase 10 · Coins 002–010

December 18, 2026 · Linux x64 · Node 24.13.0 · local only

All nine [draft projects](../docs/series.md) completed the guided creation, unsigned preview, simulated issue, lost-response recovery, website repair and duplicate receipt checks. Six exercise the issuer lock. Three exercise a replenishable issue. The 104-coin public register remains unchanged. No funded account or live network transaction was used.

## Paired throughput

The same Node process loaded the saved Phase 9 build and the Phase 10 build. The updated harness checks report equality before timing. Each value is the median rate per second over nine warmed batches. The nine-project rotation uses 216 calls per batch, or 24 passes over each project. It times the SDK after reading the drafts. It excludes network, wallet, disk and website delays.

| Operations per second | Phase 9 | Phase 10 | Change |
| --- | ---: | ---: | ---: |
| 002–010 consequence preview | 7,483 | 6,935 | −7.32% |
| 002–010 release verification | 7,078 | 6,836 | −3.42% |
| SPUD consequence preview | 7,529 | 7,529 | 0.00% |
| SPUD release verification | 7,105 | 7,252 | +2.07% |
| Varied SPUD previews | 6,805 | 6,706 | −1.45% |
| Varied SPUD verification | 6,354 | 6,327 | −0.42% |
| Kofu SPUD page render | 17,203 | 17,215 | +0.07% |
| Single plan with hash | 25,195 | 25,807 | +2.43% |
| Varied plans | 24,631 | 25,038 | +1.65% |
| Amount round trips | 10,298,766 | 10,222,579 | −0.74% |
| Varied amount round trips | 8,524,847 | 8,415,852 | −1.28% |

The nine-project workloads showed the largest losses. A byte comparison of the compiled directories found differences only in cli.js, site.js, page.js and site.css. Neither measured release function changed. The result warrants checking the order of the two implementations in a future benchmark before attributing the slowdown to a code change. The direct SDK built 24,161 single payments per second. Penny measured 6.81% higher for that case.

To repeat the comparison, run `npm run bench -- --compare /path/to/built-phase-9` with a trusted baseline. The harness also reports unpaired signature checks, SPUD evidence replay and full site exports.

## Repetition and friction

- Each new draft used the same eight fields and one save choice. The quantity is suggested. A duplicate source name, ticker or domain can be corrected at the prompt.
- The project folders contain public inputs only. Test accounts, approvals and receipts stayed in disposable directories. The simulator now reads the actual payment amount instead of assuming 104.
- The first gallery test found an extensionless path that could not be served. Explicit HTML paths fixed the links. All 27 story choices passed in Chromium. Layout checks passed at 320, 390, 768, 820 and 1,440 pixels.
- The nine drafts share a Kofu choice interaction. The artwork, writing, style, quantities and allocation labels are provisional test material. The gallery is a local checkout tool. None of the pitches was promoted to a public release.
- 95 acceptance tests, 107 current tests, five browser tests, 106 legacy acceptance tests and 121 legacy coverage tests passed without skips. Suites overlap. Both measured module sets reached 100% lines, branches and functions. The packed CLI and SDK passed isolated installation.
