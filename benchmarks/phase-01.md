# Phase 01 · first Stellar baseline

18 December 2026 · Node 24.13.0 · Linux x64 · @stellar/stellar-sdk 17.5.0

Run `npm run bench` from the package root. The same unsigned SPUD bytes and testnet hash are required from both builders before timing begins. Each row is a warm median. No wallet, submission or network timing is included.

```text
Amount round trips · 3433253/s · median of 9 · 100000 per batch
Direct SDK build + hash · 25907/s · median of 9 · 1500 per batch
Penny plan + hash · 23713/s · median of 9 · 1500 per batch
Penny rebuild + compare + decode · 20343/s · median of 9 · 1000 per batch
```

Penny handled 8.5% fewer plans per second than the direct SDK control, about 3.6 extra microseconds per plan. This is the initial baseline for the validated path. The previous cross-chain exercises measure different work.
