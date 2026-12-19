# Penny 0.1.0-beta.1

This first npm candidate includes ten Stellar drafts, the MambaScript SDK, the guided terminal and Kofu pages. Start with the offline commands in the [README](README.md).

- Wallet handoff now hides signed input from terminal echo, rejects queued answers and requests a fresh confirmation for each submission.
- Public preflight reserves space for the issue in the bounded issuer history. Recovery locates the opening by hash. Both readers must corroborate the transaction result and fee.
- The limited-edition testnet receipt checks whether the issuer lock happened in the same transaction as the issue.
- The release register treats ticker case variants as conflicts. The CLI reports its version and offers safe recovery hints.

The example collection contains drafts. The historical SPUD testnet record is separate. No example is evidence of an actual mainnet issue.
