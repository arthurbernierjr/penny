# Penny 0.1.0-beta.1 vs Phase 11

December 18, 2026 · Linux x64 · Node 24.13.0 · Stellar SDK 17.5.0

The ten-coin workload held close to Phase 11. The beta won 10 of 18 pairs for both preview and verification. The paired changes were +0.90% and +1.92%. SPUD-only verification and 002–010 preview lost 12 of 18 pairs each. Treat these as small changes observed in one run. There is no evidence here of a large gain or a broad slowdown.

## Expired release rehearsals

| Workload | Phase 11 per second | Beta per second | Paired change | Beta faster |
| --- | ---: | ---: | ---: | ---: |
| Varied SPUD preview | 8,843 | 8,887 | +0.93% | 11/18 |
| Varied SPUD verification | 8,178 | 8,242 | +2.87% | 13/18 |
| SPUD preview | 9,966 | 10,158 | +1.85% | 10/18 |
| SPUD verification | 9,067 | 9,071 | −2.12% | 6/18 |
| 002–010 preview | 9,911 | 9,784 | −1.05% | 6/18 |
| 002–010 verification | 9,156 | 9,158 | +1.79% | 10/18 |
| All ten previews | 9,980 | 9,870 | +0.90% | 10/18 |
| All ten verifications | 9,035 | 9,103 | +1.92% | 10/18 |

Both builds ran against the same inputs in alternating order within one process. Each rate uses that build's median elapsed time. The paired change is the median of the 18 within-round changes. The two calculations can differ in sign, as they do for all ten previews. Comparing the two aggregate rates alone gives −1.10% for preview and +0.75% for verification.

## Other measurements

The following rates use the median times from ten batches each.

| Task | Phase 11 per second | Beta per second | Change |
| --- | ---: | ---: | ---: |
| Amount round trips | 10,112,751 | 10,057,506 | −0.55% |
| Varied amounts | 8,513,583 | 8,445,654 | −0.80% |
| Payment plan and hash | 25,879 | 26,206 | +1.26% |
| Varied plans | 26,147 | 25,526 | −2.38% |
| Kofu SPUD HTML | 17,920 | 17,831 | −0.50% |

A fresh scan of ten local drafts, including their artwork, took 504.1 ms at the median. The earlier Phase 11 report recorded 514.2 ms in another run. This comparison is unpaired. Recorded SPUD evidence replay ran at 3,690 checks per second. Neither workload measures live provider latency or network settlement. The release verification rates above measure expired previews. They do not measure mainnet inclusion or recovery.

## Reproduce

From the source checkout run `npm run bench -- --compare /path/to/trusted-built-phase-11`. All examples use local fixtures. No mainnet transactions or npm publication took place.

105 acceptance tests, 117 current coverage tests, 106 legacy acceptance tests, 121 legacy coverage tests and five browser tests passed with zero skips. These suites overlap. Both coverage gates measured 100% lines, branches and functions. The clean npm archive contained 139 files and occupied 1,588,360 bytes.
