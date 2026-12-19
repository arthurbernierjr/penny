# SPUD · Phase 3 checks and benchmark

December 18, 2026 (New York) · Node 24.13.0 · Linux x64 · Stellar SDK 17.5.0

Run `npm run bench` from the Penny checkout. Each workload runs in nine rotating batches after warmup. The median is reported below. The direct SDK and Penny must build identical unsigned envelopes and hashes.

| Local operation | Phase 2 per second | Phase 3 per second | Change |
| --- | ---: | ---: | ---: |
| Amount round trips | 3,437,871 | 3,425,222 | −0.4% |
| Direct SDK build and hash | 25,824 | 26,720 | +3.5% |
| Penny plan and hash | 23,098 | 24,870 | +7.7% |
| Parse SPUD draft text | 126,564 | 133,045 | +5.1% |
| Parse and preview | 9,270 | 9,598 | +3.5% |
| Penny rebuild, compare and decode | 19,841 | 20,910 | +5.4% |
| SPUD wallet check and quote | — | 62,927 | First baseline |

Penny planning trailed direct SDK construction by 6.9% in this run, compared with 10.6% in Phase 2. The small arithmetic dip needs more evidence before calling it a regression. The new wallet benchmark alternates between fictional pre-trustline and prepared accounts, including sample construction, validation and cost arithmetic. No benchmark includes terminal input, disk access, network latency or signing.

## Verification

- 29 current acceptance tests passed. The complete current suite passed 39 tests with 100% lines, branches and functions across all 12 compiled modules. These counts overlap.
- From a clean install, the archived suite passed 106 acceptance tests and 121 full tests, with 100% lines, branches and functions. No skipped tests.
- Installed the packed CLI in a separate consumer without a local MambaScript compiler. Tested both offline examples and read public test fixtures on Stellar testnet. At ledger 6,322,991 the issuer address was active and the distributor address was inactive. Penny returned exit 3 with activation and trustline guidance. Asset issuance, account ownership and supply caps remain unverified. No funds moved.
