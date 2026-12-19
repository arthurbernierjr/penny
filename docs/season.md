# From a joke to a receipt

Someone took the last plate. If you give them a token for it, how many plates are there now? Open **PLATE → Story** and pick a witness. Then open **Receipt** and find the last payment. The proposed issue is one. The transfer leaves zero in the treasury. There is still only one plate.

## Run the season locally

From a built Penny checkout, run these commands in order.

```sh
./dist/cli.js series examples
./dist/cli.js series examples --json
npm run preview:series
```

Open [the gallery](http://127.0.0.1:4390/). The first line of the summary should show **10 drafts · 0 archived · 0 held · 94 open slots**. Each story has its own proposed supply, artwork and receipt. All accounts in these views are fictional. No wallet or connection to Stellar is needed.

Try **CORD** and **AUNTIE** side by side. Each treasury starts with 12 units. The extra operation on CORD disables the issuer's master key. In the rehearsal, an extra operation changes the estimated fee. The reserve shown separately is the balance needed to keep the receiving trustline open.

## Add a draft when the joke is ready

Make a separate collection folder and put each project in a direct subfolder. For a new draft use `penny next previous-folder new-folder`. Review the public source, story, transparent PNG and the domain. Run `penny qualify new-folder --json`. Exit 3 is expected for qualification. It means public launch stays on hold. Copy the reviewed revision into the **pin** field in your collection's `series.json`.

```json
[
  {
    "episode": 1,
    "folder": "spud",
    "code": "SPUD",
    "kind": "draft",
    "pin": "e6a2b123446cf02e42f4a8114af50746d8067a87a435ff8bef14dbf574a4d971",
    "steps": null,
    "recovery": ""
  }
]
```

Use episode numbers 1 through 104. Leave unselected episodes out. Record the number of human decisions in `steps` or use null if nobody counted. The nine follow-up drafts count eight answers and one save choice each. Use `recovery` for a short public note such as “Lost the response. Checked the original hash and replaced the broken icon.” Keep private details out of these files.

Run `penny series my-collection` after each edit and every Penny update. Exit 0 means the listed local checks passed. Exit 3 identifies held rows and lets the others finish. Compare the folder against the reviewed version before changing a pin. Exit 1 means the manifest or archive export needs attention. Exit 2 means the arguments were wrong. A checked draft never counts as an issue.

## Preserve an opening you already completed

Only a project with a completed local release journal can export a record. The ten source examples have none. The command below is for a future completed project. Choose a **new** archive folder, keep your private journal safe and never serve the project directory.

```sh
mkdir saved-001 && penny archive finished-project --json > saved-001/archive.json
```

Check the exit status before using the file. Review the story, artwork and public identifiers before sharing it. The export contains a normalized creative brief, public transaction inputs, receipt, story and cleaned PNG. It excludes wallet secrets, signatures, approval data and project comments. Preserve the JSON unchanged. Put the returned pin in a separately trusted copy of your manifest, change the kind to `archive` and use `saved-001` as the folder. Keep one row per episode. Keep the archive and its trusted pin backed up separately.

The report totals the opening fees recorded in archives only. Setup costs, reserves, later gifts and estimated draft fees stay outside that total. Each archive identifies the Penny version recorded at the wallet request. Older journals use “unknown”. A pin detects changes against a trusted copy. Anyone can write a new file and calculate a new pin. Local replay alone cannot prove publication or ledger inclusion.

## Use MambaScript to check the evidence

```coffee
grab {seriesReport,replayArchive,recheckArchive} from '@codecomeup/penny'
grab {readFileSync} from 'node:fs'

report = seriesReport 'my-collection'
row = report.rows.find (item) -> item.episode is 1
{record} = JSON.parse readFileSync('my-collection/saved-001/archive.json','utf8')
{bundle} = replayArchive record,row.pin
console.log Object.keys(bundle.files)

check = (readers) ->
  result = waitForIt recheckArchive(record,row.pin,readers)
  console.log result.payment,result.siteMatches
```

Replay rebuilds the unsigned transaction and the Kofu site in memory using the installed renderer. The site can change if the renderer changes. Compare its output with your original publication before deploying anything. Keep the original static files if you need exact historical pixels.

Only call `check` with trusted read adapters for a reviewed origin. Supply `request(url, options)` returning a Fetch Response and `rpc(method, params)` returning the decoded Stellar RPC result. The SDK checks the original transaction through both readers, including the recorded ledger, issuer signature and fee. A later transfer can change the balance without changing that payment. The check cannot tell you today's supply.

- **matched** with **siteMatches false** means inspect the hosted page, metadata, artwork and fonts. Repair the website. Leave the issue alone.
- **unavailable** means inclusion could not be corroborated. A reader may lack the requested history or disagree with the other reader. Preserve the hash and investigate.
- **fee-mismatch** means the observed charge differs from the archive. Compare the original receipt and the reader responses before relying on the cost.

No result requests a wallet or submits a payment. The separate public register remains an editorial decision. Keep simulated data out of it.
