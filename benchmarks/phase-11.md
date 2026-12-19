# Penny Phase 11 · the series rehearsal

December 18, 2026 · Linux x64 · Node 24.13.0 · Stellar SDK 17.5.0

Ten local drafts passed. Ninety-four slots remain open. The official release register has no new entries. No network submission or spending took place. This finishes the offline work on the final numbered phase. Its publication goal of 104 confirmed assets with working sites remains open.

## What changed

The [series handbook](../docs/season.md) explains the manifest, the commands and the boundary between local replay and corroborating a payment. The gallery pairs each of ten stories with an expired receipt. One scan of all ten pinned projects took **514.2 ms** at the median of ten warm scans. It includes local file reads, PNG validation and clean encoding, checking revisions, constructing the expired issue steps and independently rebuilding the report. It excludes network and browser work.

## Saved optimized Phase 10 build vs Phase 11

Rates are operations per second at each build's median elapsed time. Percentage changes use the displayed rates. In the same process the release tasks alternated order for 18 warmed rounds. Each build ran first nine times. Benchmarks check full reports before timing and consume a checksum on every batch. The paired median in the raw log compares ratios per round. That can differ from a ratio of medians.

| Workload | Before | Phase 11 | Change |
| --- | ---: | ---: | ---: |
| 001–010 preview | 9,448 | 9,505 | +0.60% |
| 001–010 verification | 8,634 | 8,643 | +0.10% |
| 002–010 preview | 9,573 | 9,479 | −0.98% |
| 002–010 verification | 8,648 | 8,665 | +0.20% |
| SPUD preview | 9,744 | 9,425 | −3.27% |
| SPUD verification | 8,740 | 8,978 | +2.72% |
| Varied SPUD preview | 8,654 | 8,495 | −1.84% |
| Varied SPUD verification | 7,722 | 7,783 | +0.79% |
| Kofu SPUD HTML | 17,560 | 17,707 | +0.84% |
| Fixed payment plan | 25,318 | 25,253 | −0.26% |
| Varied plans | 24,859 | 24,362 | −2.00% |
| Fixed amount round trips | 10,247,033 | 10,279,523 | +0.32% |
| Varied amount round trips | 8,654,078 | 8,351,112 | −3.50% |

Ten-coin preview won 9 of 18 rounds and verification won 8. The paired median changes were +0.75% and −0.88%. Treat the aggregate as flat. Other tasks used ten rounds. The compiled planner, amount conversion, renderer and expired preview modules were unchanged. The largest declines merit checking in the next normal benchmark. This run alone cannot establish a lasting slowdown.

Repeat with `npm run bench -- --compare /path/to/built-phase-10` using a trusted checkout with dependencies and SPUD testnet fixture intact.

## Checks

99 acceptance tests and 111 current tests passed. The legacy lab passed 106 acceptance and 121 coverage tests. Both measured sets reported 100% lines, functions and branches with no skipped tests. Suites overlap. The packed CLI and SDK passed an offline consumer install. Five Chromium tests passed, including all ten stories and receipts at five widths and all 27 choices.

The archive test simulated ten openings using disposable keys and in-memory providers. Each lost response led to one site repair, one original signature and one original dispatch. After removing the draft from its original path, each restored site matched every original byte. The fee total in temporary fixtures was 0.00017 simulated XLM. The local examples report zero recorded issue fees. No simulated evidence was copied to the official register.
