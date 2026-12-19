# Penny Phase 8 · Public launch qualification

December 18, 2026 · Node 24.13.0 · Linux x64 · Stellar SDK 17.5.0 · Kofu 2.0.4

The new public issue and independent XDR check ran **15,523 times per second**. The fixture uses an expired initial SPUD payment and atomic issuer lock. The second construction checks exact envelope bytes before hashing for the public network. This excludes HTTP, wallet interaction, account review and ledger settlement.

## Comparison with Phase 7

Median operations per second from nine rotating passes after warmup. Both compiled versions ran in one process against the same dependencies and inputs.

| Workload | Phase 7 | Phase 8 | Change |
| --- | ---: | ---: | ---: |
| Four reference amounts | 9,993,353 | 10,069,443 | +0.76% |
| Single payment and hash | 25,112 | 25,638 | +2.09% |
| Varied amounts | 8,453,974 | 8,410,769 | −0.51% |
| Varied plans | 24,948 | 24,954 | +0.02% |
| Full consequence preview | 4,178 | 3,965 | −5.10% |
| Full release verification | 4,000 | 3,911 | −2.23% |

Full consequence preview lost the most ground, followed by full release verification. Track both on the next paired run. A single comparison cannot attribute those differences to a specific change. The equivalent direct SDK payment builder measured 24,565/s, putting Penny 4.37% ahead for that single-operation workload.

The other offline measures were 3,600 evidence replays, 1,056 signature checks, 17,540 Kofu page renders, 17 full exports, 71,919 wallet quotes, 141,662 parses, 10,178 reads with preview and 21,457 single reviews per second. Run `npm run bench -- --compare /trusted/compiled-phase-7` to repeat.

## Qualification evidence

The current suite passed 86 tests including 74 acceptance checks. All 32 compiled modules reached 100% lines, functions and branches. The legacy suites passed 106 and 121 tests separately. Three browser tests passed. The final isolated installation used a 91-file, 586,131-byte private tarball. The [technical review and open decisions](../docs/qualification.md) explain the limits of qualification. No mainnet transaction was signed or sent.
