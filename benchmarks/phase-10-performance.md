# Penny after Phase 10 · preview and release verification

December 18, 2026 · Linux x64 · Node 24.13.0 · Stellar SDK 17.5.0

The nine drafts beat the Phase 10 baseline in every paired preview and verification round. Adding Emotional Support Potatoes kept the gains above 26% for both paths. These are local SDK calls per second. Wallet prompts, remote providers and ledger settlement are outside this measurement.

| Workload | Phase 9 control | Phase 10 baseline | Updated | Change vs Phase 10 | Faster rounds vs Phase 10 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 002–010 preview | 7,749 | 7,716 | 9,763 | +26.53% | 18/18 |
| 002–010 verification | 7,336 | 7,263 | 9,105 | +25.36% | 18/18 |
| 001–010 preview | 7,823 | 7,683 | 9,720 | +26.51% | 18/18 |
| 001–010 verification | 7,071 | 7,007 | 8,904 | +27.07% | 17/18 |
| SPUD preview | 7,890 | 7,786 | 9,834 | +26.30% | 18/18 |
| SPUD verification | 7,385 | 7,271 | 9,232 | +26.97% | 18/18 |
| Varied SPUD preview | 6,950 | 6,804 | 8,744 | +28.51% | 18/18 |
| Varied SPUD verification | 6,515 | 6,495 | 8,193 | +26.14% | 18/18 |

The table compares throughput at each build's median batch time using the displayed rates. The log also shows a different statistic, the median of within-round percentage changes. For 002–010 those paired gains were 27.43% and 24.98%.

## Why the change helped

In the ten-coin CPU profile, 4,010 of 5,563 samples under preview involved transaction construction. The SDK's ordinary hash path makes a defensive transaction copy and derives the network ID on each call. A single preview usually has four transactions.

[release.mamba](../src/release.mamba) now decodes the exact emitted envelope once with the SDK. It reads the payer, sequence, fees, expiry and operations from that decoded transaction. It uses the SDK's typed signature payload and hash with a shared testnet ID. This reader is specific to Penny's locally constructed expired, unsigned V1 envelopes. Live signing and submission code is unchanged. Every review rebuilds the entire report from independent inputs and compares every field. No reports, wallet state or hashes of transactions are cached.

## How reliable was the original drop?

The [previous measurement](phase-10.md) showed losses of 7.32% and 3.42%. The compiled release code in the two original builds was identical. Under balanced ordering the older builds differed by 0.43% and 1.00% on the nine drafts. The original magnitude did not repeat. These observations cannot establish how much was caused by order, machine load or runtime variation.

The [offline harness](offline.mamba) warms each build, checks complete reports before timing and checks every batch checksum. In one process, all six orders of the three builds run three times each. The workload order also rotates. Each batch exercises every draft 24 times, with 216 calls for nine drafts or 240 for ten. SPUD uses 200 calls. The varied set uses 48 combinations of fees, amounts, authorization and sequence numbers repeated four times.

To repeat with trusted built snapshots, run the following from the Penny checkout.

```sh
npm run bench -- --compare /path/to/phase-10 --control /path/to/phase-9
```

Omit the control to alternate two builds. Omit both flags to measure only the current checkout.

## Other measurements

The ten-batch secondary comparisons showed two small losses. Varied plans went from 25,822 to 25,508/s (−1.22%) and fixed amount round trips from 10,555,458 to 10,528,614/s (−0.25%). The fixed plan gained 3.67%, varied amounts gained 1.95% and Kofu HTML rendering gained 0.58%. Only release.js changed in the compiled output. A single run cannot establish a persistent change for these other workloads.

## Correctness checks

- 640 full reports matched the saved Phase 10 build across all ten projects. The 2,240 envelopes covered both supply policies, four amount cases including the minimum and maximum, optional consent, matching or changed domains, and optional transfers.
- The [ten-coin regression test](../test/episodes.mamba) independently decodes the receipts through the SDK transaction API, checks each digest and rejects a substituted one. The [builder tests](../test/release.mamba) check byte equality with the high-level SDK.
- 96 acceptance tests, 108 current tests, 106 legacy acceptance tests, 121 legacy coverage tests and five Kofu browser tests passed with no skips. The suites overlap. Both measured builds reported 100% lines, functions and branches. Chromium exercised 27 story choices and the SPUD receipt. The offline package installation passed.
- All rehearsals were local. No live transaction was submitted.
