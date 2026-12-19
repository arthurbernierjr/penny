# SPUD · Phase 4 site and performance checks

December 18, 2026 · Node 24.13.0 · Linux x64 · Stellar SDK 17.5.0 · Kofu 2.0.4

Run `npm run bench` from the Penny checkout. Each rate is the median of nine rotating batches after warmup. Both builders must produce identical envelopes and hashes. The isolated Kofu render must reproduce the complete build's HTML exactly.

| Operation per second | Phase 3 | Phase 4 | Change |
| --- | ---: | ---: | ---: |
| Amount round trips | 3,425,222 | 2,997,461 | −12.5% |
| Direct SDK build and hash | 26,720 | 25,368 | −5.1% |
| Penny plan and hash | 24,870 | 22,847 | −8.1% |
| Parse SPUD draft text | 133,045 | 131,578 | −1.1% |
| Parse and preview | 9,598 | 9,301 | −3.1% |
| Penny rebuild, compare and decode | 20,910 | 19,598 | −6.3% |
| Wallet check and quote | 62,927 | 62,761 | −0.3% |
| Kofu HTML render | — | 17,437 | First baseline |
| Full site bundle in memory | — | 17 | First baseline |

Planning trailed direct SDK construction by 9.9%, up from 6.9% in Phase 3. Every shared workload was slower in this run, including the direct SDK. Amount conversion had the largest drop. The amount and planning implementations are unchanged. The rotation includes two new workloads, so this comparison does not isolate the cause.

Full site generation reads the project’s public inputs and bundled assets, decodes and re-encodes the 960-pixel PNG, creates TOML and renders HTML. It excludes writing the output directory and serving HTTP. Static hosting serves prebuilt bytes. Neither site number represents network throughput.

## Reproduction checks

A clean install passed 38 acceptance tests and the 48-test current suite, including 100% lines, branches and functions across 17 compiled modules. The historical acceptance and full suites passed 106 and 121 tests with their own 100% coverage gate. These totals overlap.

The browser suite verified both themes at widths of 320, 390, 768, 820 and 1440 pixels. A separate HTTPS test verified a local certificate for spud.example with simulated testnet issuer records. The installed tarball reproduced the source checkout’s example HTML exactly. No public hosting, live issuer binding or token issuance was attempted.
