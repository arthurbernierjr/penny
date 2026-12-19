# Where did the 104 potatoes go?

Goat Cafe had 104 SPUD. Someone gave away one. The wallet now says 103. Did we accidentally destroy a potato?

Open [the testnet receipt](https://spud.mastersinhustle.com/#asset). The guest’s account holds the missing potato. The cafe signed the second payment from its own balance. The issuer had already disabled its only signing key.

## Check the result yourself

From the Penny checkout with dependencies installed, run `npm run verify:spud`. You need a connection, no wallet. The [verification program](../examples/spud/verify.mamba) reads the original [public addresses and hashes](../examples/spud/testnet.json). The offline template keeps its reserved example domain. This program substitutes the actual staging hostname in memory.

Find `outstanding` of **104**, `treasuryBalance` of **103**, `recipientBalance` of **1** and `issuanceBlocked` set to **true**. Then look for confirmation that the hosted artwork and metadata match. A new observation can have a higher ledger number. If history has expired or a provider is unavailable, stop. A failed lookup is no reason to issue again.

To replay the captured evidence offline, run `npm run build` followed by `node -r mambascript/register --test test/audit.mamba`. This uses the archived public responses in `test/support/spud-ledger.json`. It tests the verifier against historical data. Only a fresh read can describe current state.

## Follow the actual run

These are the December 18, 2026 rehearsal’s testnet transactions. Click a ledger number to read Horizon's record. The three disposable accounts were separate from the offline sample accounts. A local MambaScript test harness used the Stellar SDK for the setup steps and supplied Penny with a signing-only test wallet. The CLI doesn't create or store keys.

| Ledger | Who acted | What changed |
| --- | --- | --- |
| [Friendbot](https://horizon-testnet.stellar.org/transactions/7248167fbea873fe1ab25f96ca3a14a2d4482a40364d1ad3d15911bcc0461f31) | Faucet | Funded the dedicated cafe account with test XLM. |
| [6,323,814](https://horizon-testnet.stellar.org/transactions/43193788cc2edf326c149e22adce6aafd3ca228410b6e001fd9ddc4e3a8b442c) | Cafe | Created the issuer with 2 test XLM and guest with 3. |
| [6,323,815](https://horizon-testnet.stellar.org/transactions/c156a41da9834ff187a3004d2d0880ec961c6b6d25b8937aa71b54615f858cba) | Cafe | Deployed the built-in asset contract so we could inspect its administrator before locking. |
| [6,323,816](https://horizon-testnet.stellar.org/transactions/c59a1397e652bba822501f8d54b1370065baa4cf74c67a876e5303c9efda3f15) | Guest | Accepted up to one SPUD from the exact issuer. |
| [6,323,834](https://horizon-testnet.stellar.org/transactions/73b65db42eae0f98a45b0c98451c345dbca5f793bff4d34ff52b061ec26c0b71) | Cafe | Opened room for 104 SPUD. |
| [6,323,837](https://horizon-testnet.stellar.org/transactions/418e9e0a5bb990008cf0566e12fe9c49cb45643de53240fccc6eb73b5ebb9cee) | Issuer | Set its home domain. Penny checked the [hosted metadata](https://spud.mastersinhustle.com/.well-known/stellar.toml) and artwork before locking. |
| [6,323,840](https://horizon-testnet.stellar.org/transactions/e92510075ab29a184d0972048084cdfa85527d40b2e89345d4d098b10f44ce34) | Issuer | Issued 104 to the cafe and disabled its master key in one atomic transaction. |
| [6,323,875](https://horizon-testnet.stellar.org/transactions/23196cb103a801ae96754d2d4252f032665061891c6ebe2e879c608b25296d63) | Cafe | Separately approved and paid the guest 1 SPUD. |

The seven transactions after faucet funding cost **0.0310477 test XLM** in charged fees. The contract deployment alone cost 0.0309677. The remaining six cost 0.00008 together. The XLM used to fund accounts is separate. These charges describe this testnet run only.

Both final submissions initially returned a missing lookup. Penny recovered the recorded hashes after the ledgers closed. Neither required a second send. A separate process interruption test simulates losing the response entirely.

## Could someone make potato 105?

For this specific issuer and asset, **no** under the observed controls. The master key has weight zero, all three signing thresholds are one, and there are no other signers. The issuer also remains the administrator of the [Stellar Asset Contract](https://developers.stellar.org/docs/tokens/stellar-asset-contract). A different administrator could have retained minting power. Locking this issuer stranded its remaining 1.9999700 test XLM and fixed the home domain. A different account could still create a different token called SPUD. Compare the issuer as well as the ticker.

Penny checks the successful transactions and their exact operations against Horizon. It reads the issuer, built-in contract and two trustlines in one Stellar RPC snapshot. It also checks Horizon's separate asset total, including pools, claimable balances and contracts. Providers can lag or disagree. This is independent of Penny's local journal and still relies on the providers for ledger data. The public page records one observation. Testnet can reset.

## Try a website repair without a second issue

We compared a second render of the original potato artwork to the real hosted PNG. Penny refused the mismatch. A deliberately broken `spud.invalid` hostname failed too. These checks used alternate local inputs, so visitors could keep using the real site. Restoring the reviewed inputs and publishing the Kofu results page passed the HTTPS check. The next independent ledger read still found 103 plus one.

If a file is wrong, correct the hosted files and check them again. If the locked issuer itself names the wrong hostname, a file upload cannot change that field. Protect the domain before you consider disabling a key.

This rehearsal counts as **zero mainnet launches**. Keep the [mainnet checklist](launch.md) separate.
