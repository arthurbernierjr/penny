# Could somebody make potato 105?

Goat Cafe wants to give away the first of 104 Emotional Support Potatoes. Before the cafe tells anyone there will only ever be 104, it has to answer two questions. Who can create another potato? What would the cafe lose by taking that power away?

## Read the rehearsal

From the Penny checkout, run `npm run build` and then `./dist/cli.js consequences examples/spud`. Pick **Offline example**. For the illustrated version run `npm run preview:release` and open [the local Kofu receipt](http://127.0.0.1:4386/). Select a fee to jump to that transaction’s payer, sequence, decoded instructions and hash.

The example invents balances and permissions. Its addresses are placeholders and may coincide with real accounts. Never send them funds. All four envelopes are unsigned and expired. The sample has no network requirement.

| Decision | What changes if it succeeds | Sample fee |
| --- | --- | ---: |
| Treasury opens a trustline | Goat Cafe agrees to hold up to 104 SPUD from this issuer. Another 0.5 XLM must stay in the treasury while the line is open. | 100 stroops |
| Issuer sets its home domain | The account points to `spud.example`. A real deployment must also serve the [matching asset metadata and icon](site.md). | 100 stroops |
| Issuer pays and disables its master key | The treasury receives 104 SPUD. The master key loses all signing weight. Both operations share one transaction, so neither can succeed alone. | 200 stroops |
| Treasury gives one away later | A separate recipient would get one SPUD. The treasury would keep 103 from this batch. The gift creates no new potatoes. | Another 100 stroops |

One XLM is ten million stroops. The three launch transactions cost an estimated **0.00004 XLM** together. The reserve stays in the account. It limits what the treasury can spend. The optional gift would cost another 0.00001 XLM at the same rate, before any setup the recipient needs. The sample never checks that third wallet.

Each transaction stands on its own. If the issue fails, an earlier trustline or domain change can remain. A failed issuance does not undo those steps. The planned gift still needs separate consent, a new quote and a check of the recipient’s trustline.

## Stop at the lock

In this example the issuer starts with 1.1 XLM and pays 0.00003 XLM. If nobody can use the account after the lock, **1.09997 XLM** could be stranded. A typo in the home domain might be permanent. A second asset sharing that issuer could lose its operator too.

1. Check the list of [signers and their weights](https://developers.stellar.org/docs/learn/fundamentals/transactions/signatures-multisig). The proposed lock disables the master key. It leaves other signers in place and preserves thresholds above one. If another signer or combination of signers still has enough weight, the account may retain control.
2. Check the [Stellar Asset Contract administrator](https://developers.stellar.org/docs/tokens/anatomy-of-an-asset). If that role belongs to another account or contract, it may still mint. An unavailable or stale answer leaves the question open. Stellar’s [mint-lock example](https://developers.stellar.org/docs/build/smart-contracts/example-contracts/mint-lock) illustrates why that role matters.
3. Ask whether the issuer must authorize each recipient. Locking the account before someone joins could leave them unable to receive their potato. Also look for revocation, clawback, outstanding entries and sponsorships.

The receipt says **Fixed supply unverified**. The rehearsal proves neither existing supply nor the final state of any authority. A treasury limit of 104 does not prevent the issuer from paying another holder.

Choose **Reject quote**. Expect exit status 3 and an unchanged draft. **Close without approval** exits the review normally. Neither choice opens a wallet. A zero exit status means the review ran, even if it found problems.

## Inspect your public testnet accounts

Run `./dist/cli.js consequences examples/spud --testnet` and supply two public G addresses. Leave the later recipient blank to omit the gift. Penny sends the account addresses to Horizon and uses the public issuer and asset contract for an [RPC simulation](https://developers.stellar.org/docs/data/apis/rpc/api-reference/methods/simulateTransaction) of `admin()`. The optional recipient stays local. Never paste a secret or recovery phrase.

Missing accounts produce activation estimates and no envelopes. A known domain or adequate trustline can remove a step. A restricted trustline can add an authorization step. An undecided policy, insufficient trustline capacity beyond the field limit, or missing signer evidence for a lock prevents a complete plan. Other warnings can accompany expired envelopes. Resolve them and refresh all evidence before relying on anything.

For machine-readable output use `./dist/cli.js consequences examples/spud --sample --json` or replace `--sample` with `--testnet`. Redirected JSON contains public addresses and the transaction bytes. Keep it separate from the public website. See [the SDK guide](sdk.md#review-a-whole-release) for independent verification.
