# Sign once and recover safely

You signed a payment for 104 SPUD. Your terminal went blank. The cafe has no receipt. Should you send another payment?

**Keep the original project directory. Open a second terminal and look up the first transaction.**

```sh
cd /path/to/your/project
penny recover
```

From a Penny source checkout, use `./dist/cli.js recover /path/to/your/project` instead. You can recover even when the draft has changed. Recovery needs neither the signing wallet nor its secret. It never broadcasts.

For a testnet treasury gift, use `penny recover-gift <folder>`. For a public issue, use `penny recover-public <folder> --json`. Each reads a different record. An empty result from the wrong command tells you nothing about the payment.

## Read the answer

| Answer | What to do |
| --- | --- |
| Confirmed | Save the transaction hash and ledger number. An issue closes this launch. If this was setup, review the new account state before explicitly requesting the next step. |
| Held, missing or unreachable | Keep the folder intact and check again later. Compare the exact hash against the wallet’s activity and an independent testnet history source. Never authorize another issue to find out whether the first worked. |
| Wallet handoff only | Penny had no dispatch marker. Check whether the external wallet sent the transaction independently. Penny keeps this request on hold. |
| Failed on the ledger | Inspect the result, fees, sequence and balances. This version stops here. It has no automatic replacement or reset command. |
| No local request | Make sure you are in the original folder. An empty copy says nothing about a previous submission. |

[Stellar RPC submission](https://developers.stellar.org/docs/data/apis/rpc/api-reference/methods/sendTransaction) can acknowledge a queue entry before the ledger closes. A duplicate acknowledgement also needs a ledger lookup. [Transaction lookup](https://developers.stellar.org/docs/data/apis/rpc/api-reference/methods/getTransaction) has a bounded history. A missing record could be new, too old or never sent. Expiration alone cannot tell you which happened. If the evidence stays ambiguous, preserve the records for investigation.

## Start a new testnet step

Practice first with the [Kofu exercise](http://127.0.0.1:4386/#recovery) after running `npm run preview:release`. Nothing in that page signs or sends. The included addresses and `spud.example` are teaching placeholders. For a real testnet step use a separate project, dedicated testnet accounts that you control and a signing-only wallet that can import and return transaction XDR. XDR is the encoded transaction that the wallet reads. Keep your keys and recovery words inside the wallet.

1. Add `.penny/` to the project’s Git ignore file. Keep the project on a trusted local disk that supports atomic hard links and directory sync. Back up its private journal. Never publish that directory.
2. Check the [wallets and costs](wallets.md), then run `penny consequences . --testnet`. Resolve funding, control and capacity warnings. A limited edition needs matching [website evidence](site.md) and confirmed issuer control of the asset contract before the lock. A missing contract or mismatched ledger can block that step.
3. Run `penny sign . --testnet`. Enter the public issuer and distributor addresses. Review the next step. A single invocation can handle a treasury trustline, issuer authorization, domain binding or issuance. A requested master-key lock shares the issue transaction. Any later gift requires a separate workflow.
4. Check the asset issuer, account, destination, exact amount, fee ceiling, sequence, expiry and all instructions. **Stop here** declines without opening a wallet. **Reserve and show unsigned XDR** records the request first. From that point, an interruption can leave the project on hold.
5. In the external wallet select Stellar testnet and sign only. Verify the displayed hash and operations. Use a private terminal without recording or screen sharing. Paste only the signed base64 envelope. Treat that text as sensitive while valid. Penny accepts one master signature for the source account. Multisignature and fee-bump envelopes are outside this release.
6. Use an interactive terminal for the handoff. Penny hides the pasted envelope. Once the signature checks out, type **SEND TESTNET** followed by the fresh six-digit number shown on your screen to approve that operation. Press Enter alone to hold. Extra pasted answers can cancel the session. The five-minute window starts when preparation begins. Penny checks the draft and account state again before sending. Holding, cancelling or failing verification after handoff leaves the request reserved. Run `penny recover` for its status.

The CLI returns 0 for confirmation, 3 for an empty, declined, held or failed result, 2 for usage errors and 1 for other errors. Cancellation before handoff returns 130. If the process dies, always check the original folder before doing anything else.

## Where the evidence lives

Inside `.penny/testnet/`, each step gets a numbered `.request` containing the unsigned envelope and testnet hash. A `.dispatch` records that Penny reached the send boundary. A `.receipt` records a matching confirmed or failed ledger result. A dispatch alone never establishes success. Penny checks the signed envelope and hash returned by RPC before saving the receipt.

The files contain public addresses and launch details. They contain no private keys or signed envelopes. Checksums detect accidental damage. They cannot protect against a malicious local writer. Two terminals using the same local project compete for one slot. Separate copies, another machine or a deleted journal cannot share that protection. Do not delete the journal to clear a hold.

## Give away one potato

Start from the original project after the issue is confirmed. The recipient must already have an authorized trustline with room for the gift. Run `penny gift . --testnet`. Enter the guest’s public address and `1`. Check that the source is the cafe, the destination is the guest, the asset has the right issuer and the only instruction is a payment. Review and sign with the treasury wallet.

Run `penny recover-gift .` to check the gift. Run `penny recover .` to check the issue. The two records live separately under `.penny/testnet-gift/` and `.penny/testnet/`. This rehearsal allows one gift per launch. The CLI reopens the original receipt before requesting any new details. The SDK rejects a conflicting recipient or amount for a reserved gift. Keep the folder intact.
