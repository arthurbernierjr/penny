# Phase 02 · Guided draft baseline

18 December 2026 · Node 24.13.0 · Linux x64 · @stellar/stellar-sdk 17.5.0

Run `npm run bench` from the Penny checkout. Warm medians of nine samples. The same SPUD payment and testnet hash were required of both builders. The Phase 2 benchmark adds two workloads to the sample rotation.

| Local operation | Phase 1 per second | Phase 2 per second | Change |
| --- | ---: | ---: | ---: |
| Amount round trips | 3,433,253 | 3,437,871 | +0.1% |
| Direct SDK build and hash | 25,907 | 25,824 | −0.3% |
| Penny plan and hash | 23,713 | 23,098 | −2.6% |
| Penny rebuild, compare and decode | 20,343 | 19,841 | −2.5% |
| Parse SPUD draft text | — | 126,564 | First baseline |
| Parse and preview | — | 9,270 | First baseline |

In this run Penny's validated plan throughput was 10.6% below direct SDK construction, compared with 8.5% in Phase 1. The underlying plan and review implementations did not change. A single comparison does not establish a repeatable regression. The full preview includes parsing in-memory text, validating the project, building an expired transaction, rebuilding and checking the payment and decoding the result. No file I/O, command startup, human input or Stellar network requests are timed.
