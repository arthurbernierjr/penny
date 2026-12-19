# Can Goat Cafe receive 104 SPUD?

Imagine the cafe has plenty of XLM, Stellar’s native currency. You send the first batch of potatoes and the payment fails. What did the cafe forget?

A Stellar account has to agree to hold someone else’s asset. That agreement is a **trustline**. It names the issuer, the asset code and the most the account will hold. A trustline for another project called SPUD won’t help. See [how Stellar identifies an asset](https://developers.stellar.org/docs/learn/fundamentals/stellar-data-structures/assets).

## Try the two examples

From the project checkout after `npm run build`, run these commands in order.

```sh
./dist/cli.js wallets examples/spud --sample
./dist/cli.js wallets examples/spud --prepared
```

The first shows a missing trustline. The second shows what you would see if Goat Cafe had opened it already. These commands switch between two fictional snapshots. Nothing is sent, created or saved.

| Who | Before the trustline | After the trustline |
| --- | --- | --- |
| Issuer | Set the home domain, issue 104 SPUD and request a permanent lock | Same three planned operations |
| Goat Cafe, the distributor | Add a trustline. Reserve another 0.5 XLM and pay an estimated 0.00001 XLM | Already reserves 1.5 XLM in total. Can receive 104 SPUD |
| Both wallets combined | Four operations remaining, estimated fees of 0.00004 XLM | Three remaining, estimated fees of 0.00003 XLM |

The cafe starts with 2 XLM. One XLM is already reserved. Opening the line ties up another 0.5 XLM. Only the fee is spent. The second snapshot assumes that step has already happened, so the estimate covers only the three remaining operations.

The issuer starts with 1.1 XLM. After its three estimated fees, **1.09997 XLM could become inaccessible** if all signing power is permanently removed. That includes its 1 XLM minimum. Keep operating funds elsewhere. Use a dedicated issuer and verify the website, signers and remaining powers before considering any lock. Penny never locks an account in this version.

## Check your own accounts

1. Switch your Stellar wallet to **testnet**. Choose a dedicated issuing account and a different receiving account you control. Use the wallet’s receive or account details view to copy each public address. Each begins with G and has 56 characters. A public address alone cannot tell you which network you are using.
2. Run `./dist/cli.js wallets examples/spud --testnet`. Enter the issuer first, then the distributor. Never paste a secret key, wallet file or recovery phrase. Type `/cancel` to leave.
3. Compare the two addresses in the report with the ones in your wallet. The allocation label is your description. Penny cannot prove that a particular address belongs to Goat Cafe.
4. Read **Next steps before issuance**. Make any intended changes separately in your testnet wallet, then run the check again. Never send funds to the example addresses.

Testnet checks and signing send public addresses to Stellar’s testnet Horizon service. Wallet checks keep no wallet file. The [signing journal](recovery.md) records public transaction details locally. Your terminal history, screen recordings and any saved JSON may expose public addresses and balances. Treat those reports as private.

## Read a hold

- **Not active** means the account needs activation. A separate funded wallet pays for account creation. Penny shows that wallet’s operation fees separately. The starting XLM goes into the new account and counts toward its reserve. Avoid counting the deposit twice.
- **Shortfall** is the extra XLM needed after existing reserves, planned reserves, sell offers and estimated fees. If an offer is tying up funds, review it before deciding to add more.
- **Receiving room** is the limit minus the current token balance and outstanding buy commitments. With a limit of 109, three potatoes in hand and open offers to buy two, the cafe can accept exactly 104 more. Raising an existing limit requires an operation but adds no new trustline reserve.
- **Authorization required** means the issuer must allow full payments. Permission to maintain existing offers alone won’t let the cafe receive SPUD.
- **Unverified data** means the services, ledger or clock disagree, or the read failed. Check the clock and connection and retry. An unavailable balance is never evidence that an account is empty.

## Understand the estimate

Penny multiplies the ledger’s base reserve by two plus subentries and sponsored obligations, minus entries sponsored for the account. Newly opened lines in this model are self-funded. See [Stellar’s reserve rules](https://developers.stellar.org/docs/build/guides/transactions/sponsored-reserves).

Each modeled operation uses the larger of the ledger minimum and the recent 90th percentile of classic [inclusion fees](https://developers.stellar.org/docs/data/apis/rpc/api-reference/methods/getFeeStats). One stroop is 0.0000001 XLM. The estimate assumes each role pays for its own operations, one operation for a requested issuer lock, and no fee bumps or retries. Actual fees and signer requirements may change. A passing check cannot prove ownership, signing authority, a fixed supply or a successful transaction.

## Use the SDK or a pipeline

From the SPUD example directory in a MambaScript program, reuse the same draft as the CLI.

```coffee
grab {readFileSync} from 'node:fs'
grab {stellar,readProject} from '../../dist'
project = readProject readFileSync('penny.mamba','utf8')
client = stellar {network:'testnet'}
before = client.sampleWallets project
after = client.sampleWallets project,yes
console.log before.fixes,after.trustline.room

# Call only with public testnet addresses you have checked.
inspect = (issuer,distributor) ->
  pair = {issuer:issuer,distributor:distributor}
  report = waitForIt client.checkWallets(project,pair)
  console.log report.checksPassed,report.fixes
```

Append `--json` to an explicit mode for one JSON report on stdout. Prompts go to stderr. A completed sample returns 0 even when demonstrating a hold. In testnet mode 0 means the modeled checks passed and 3 means action is needed. A read or project error returns 1, a usage error returns 2 and cancellation returns 130. The guided draft menu returns to editing after a report. Use the standalone command for automation.
