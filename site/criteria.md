# What counts as a launch?

A visitor can open a beautiful website and still have no way to tell which token it describes. To count an episode, we need to connect the story to one particular asset, a confirmed first payment and a working site.

## Where the ten examples stand

Open the [collection](/examples/). Every example has an amount, a story, artwork and a rehearsal receipt. The amounts come from the drafts. No wallet signed those previews. Even a perfect rehearsal adds zero entries to the public release count.

[SPUD on testnet](rehearsal.md) goes a step further. There is evidence of an issue, a lock and a gift on that network. Its issuer and payments belong to testnet. They cannot stand in for a future public issue.

## Before anyone signs

Read the story and check the rights to every image. Identify the issuer, who controls the receiving wallet, who pays the fees and what happens to any XLM left behind if signing is disabled. Agree on the permanent domain. Review the [project checklist](qualification.md) together. Keep the public issue on hold if any decision is missing.

## What the register needs

1. Identify the asset by its code and full issuer address on the public network.
2. Check the original transaction hash, successful payment, fee and ledger. Confirm who received the batch and which powers remain.
3. Open the reviewed site. Compare the icon, metadata and issuer’s home domain. If the site failed after the issue, repair the site and use [public recovery](mainnet.md). Keep the payment intact.
4. Preserve the opening evidence and its trusted pin separately. [Replay the archive](season.md) and check for any conflicting ticker, domain or episode number.

A later gift changes the balances. It cannot create another episode. A new design for an existing site cannot create one either.

## Reproduce the checks

From a [source checkout](first-run.md), run the series tests. The test harness uses disposable accounts and simulated network responses.

```sh
npm run test:series
```

Look for the case that restores all ten sites. If a connection drops after the payment, the recovery path must recover the original issue without sending it again. See the [engineering checklist](https://github.com/arthurbernierjr/penny/blob/main/docs/launch.md) for the individual cases.
