# Penny • Emotional Support Potatoes after Phase 8

On December 18, 2026, the same-process comparison against the saved Phase 8 build showed higher throughput for both release paths. The results below measure local work in operations per second. They do not predict ledger close times, network latency or signing speed.

| Workload | Phase 8 | Updated | Change |
| --- | ---: | ---: | ---: |
| SPUD consequence preview | 3,926 | 6,951 | +77.05% |
| SPUD release verification | 3,776 | 6,836 | +81.04% |
| Varied consequence preview | 3,517 | 6,298 | +79.07% |
| Varied release verification | 3,383 | 5,697 | +68.40% |
| Single payment plan and hash | 22,805 | 22,780 | −0.11% |
| Varied payment plans | 22,900 | 22,610 | −1.27% |
| Amount round trips | 9,857,486 | 9,976,976 | +1.21% |
| Varied amount round trips | 7,825,758 | 8,116,710 | +3.72% |

The direct Stellar SDK payment builder reached 22,847/s. Penny’s single payment path was 0.29% behind it. This run cannot distinguish small planning differences from run-to-run variation. The new work targets the full launch preview and verification.

## Where the time went

Transaction construction accounted for 3,621 of 4,630 CPU samples under the original preview. SPUD typically rehearses a trustline, a home domain, issuance with an issuer lock, and a separate later gift. Repeating the SDK builder’s internal copy and decoding work for each step added up.

Penny now constructs the expired, unsigned envelope with typed SDK XDR, serializes it once and reads those exact bytes back through the SDK. The readback supplies the operations, fee, time bounds, source, sequence and transaction hash. One synchronous preview shares validated wallet and project inputs. Each review still rebuilds the report from the supplied evidence and compares the entire result. There is no cross-request cache.

## Reproduce the comparison

Keep a separate built copy of Phase 8 with its original package entry point and matching dependencies. From the updated Penny directory run `npm run bench -- --compare /path/to/built-phase-8`. The run used Node 24.13.0 on Linux x64 and Stellar SDK 17.5.0. The harness warms the tasks, rotates their starting order, checks results, and reports the median of nine batches for each task.

The fixed case uses 200 releases per batch. The varied case cycles through 48 projects four times, changing amounts, sequences, fees and authorization so that some releases have a fifth step. Both versions receive the same inputs. The harness checks report equality before timing. The two payment benchmarks use a simpler, single-operation transaction.

## Acceptance evidence

- All 76 SPUD acceptance tests, 88 current tests, 106 legacy acceptance tests, 121 legacy coverage tests and three Kofu browser tests passed. Suites overlap. Both coverage runs reported 100% of measured lines, branches and functions.
- Eight combinations matched the high-level SDK builder byte for byte and produced identical hashes. Tests also check that changing the evidence or the reviewed report invalidates verification.
- A separate baseline comparison matched all 288 reports and reviews, including 640 identical transaction envelopes.
- The isolated package check passed. A read-only testnet check at ledger 6,324,204 found 104 SPUD outstanding, 103 in the treasury and one with the recipient. Issuance was blocked and the hosted metadata and artwork matched. No transactions were submitted.
