# Penny for Stellar · 0.1.0-beta.1

Build an unsigned Stellar payment in MambaScript and read back exactly what it says. The first project is **Emotional Support Potatoes**. Imagine Goat Cafe receives 104 SPUD. Can someone still make potato 105?

The offline demo proves which payment you prepared. The separate signing and recovery commands record testnet outcomes. No preview establishes a supply cap. The preview deliberately expires one second after the Unix epoch. No wallet, keys, XLM, account lookup or network connection are used by the demo.

## Start here · Try the npm candidate

Use Node 24 or newer. From an empty project directory, install the candidate file you received. Substitute the actual path to the tarball. The next three commands run offline.

```sh
npm install --ignore-scripts /path/to/codecomeup-penny-0.1.0-beta.1.tgz
./node_modules/.bin/penny --version
./node_modules/.bin/penny review node_modules/@codecomeup/penny/examples/spud
./node_modules/.bin/penny series node_modules/@codecomeup/penny/examples
```

Look for 104 SPUD, ten drafts, zero archived issues and 94 open slots. Follow [Your first five minutes](docs/install.md) to compare wallet readiness and read a hold. The example stories and artwork are reserved. Use your own for a new project.

**This build includes a real mainnet submission path.** Stay with the offline commands for this beta exercise. You never need a secret key, wallet signature or paid transaction to finish it. The [command guide](docs/operations.md) separates offline work, network reads, signing and recovery. The [architecture guide](docs/architecture.md) traces the code behind each decision.

## Working from a source checkout

Follow the [first-run walkthrough](docs/first-run.md) to inspect a SPUD payment, compare two fictional wallets and practice recovering from a website outage. You can finish without creating accounts, buying XLM or publishing anything. The offline checklist ends at **PUBLIC LAUNCH ON HOLD** by design.

## Rehearse all ten coins

Run `./dist/cli.js series examples` after building. Expect ten drafts, 94 open slots and zero recorded issue fees. The [series handbook](docs/season.md) walks through a rehearsal, a portable archive and a read-only check after a site outage.

Run `npm run preview:series` in the source checkout and open [the Kofu collection](http://127.0.0.1:4390/). Each draft has its own story and artwork. The nine follow-ups also have interactive choices. Run `npm run test:series` to rehearse all ten openings and rebuild their sites entirely offline. The [series guide](docs/series.md) explains the examples and how `penny next` starts a fresh draft.

## Try the guided terminal

Use Node 24 or newer. From this checkout, install the locked dependencies, compile the MambaScript sources and open the SPUD example.

```sh
npm ci --ignore-scripts
npm run build
./dist/cli.js examples/spud
```

Select **Edit one field**, choose **Initial supply**, enter `24`, and look at the new hash. **Cancel without saving** keeps the original 104-potato acceptance fixture intact. Select **Done** when reviewing an unchanged project. Use ↑ and ↓ then Enter, or type a menu number and press Enter.

To make your own copy from scratch, run `./dist/cli.js new my-potatoes`. To add Penny to an existing app, pass its directory to the executable. The CLI creates only `penny.mamba` after you choose Save. It asks for public details only. No local credentials or session files are needed.

From the root of an app with Penny installed locally, use the executable under `node_modules`.

```sh
penny="$PWD/node_modules/.bin/penny"
"$penny" new spud
"$penny" spud
"$penny" review spud
"$penny" review spud --json
```

The [draft guide](docs/drafts.md) covers each question and the exact file format. No global installation is required for the checkout commands.

## Who pays for those 104 potatoes?

Open **Check wallets and costs** in the draft menu or compare the two offline examples.

```sh
./dist/cli.js wallets examples/spud --sample
./dist/cli.js wallets examples/spud --prepared
```

In the first example Goat Cafe has enough XLM but has never agreed to receive this issuer’s SPUD. In the second it has made room for exactly 104. Watch what happens to the reserve and the fee estimate. Both examples use fictional balances. Never fund the example addresses.

For a read-only check of your own public addresses, run `./dist/cli.js wallets examples/spud --testnet`. Keep secret keys and recovery words in your wallet. Read the [wallet guide](docs/wallets.md) before choosing accounts. This command leaves the expired preview and the project file untouched.

## Give SPUD a home

Run `npm run preview` and open [the Kofu site](http://127.0.0.1:4384/). For a standalone draft export, run `./dist/cli.js site examples/spud --sample`. Choose **Prepare or check a website** in the guided CLI to try another layout, connect an existing site or verify a hosted draft against the testnet issuer.

Read the [site guide](docs/site.md) before hosting. The default issuer is an example. Staging writes local files only.

## Preview every consequence

Choose **Preview every consequence** in the guided terminal or run `./dist/cli.js consequences examples/spud --sample`. Follow the 104 potatoes to Goat Cafe, then see what giving one away would change. Select **Reject quote** to end the review without writing anything.

Run `npm run preview:release` for the [local Kofu receipt](http://127.0.0.1:4386/). The [release guide](docs/release.md) explains which powers can survive a master-key lock, why the supply stays unverified and how to inspect public testnet accounts.

## Sign once and recover safely

If a terminal disappeared during a submission, **keep the original project folder**. For a testnet opening, run `penny recover <folder>` to check without sending again. For a testnet gift use `penny recover-gift <folder>`. For a mainnet issue use `penny recover-public <folder> --json`. Missing evidence leaves the request on hold.

For a new step, read the [external wallet guide](docs/recovery.md) before using `penny sign <folder> --testnet`. This can broadcast a real **testnet** transaction. The included SPUD draft uses a placeholder domain and example addresses. Use the [interactive recovery exercise](http://127.0.0.1:4386/#recovery) with `npm run preview:release` to practice offline.

## Use the same preview in MambaScript

Run `npm run show` to print [the example](examples/spud/show.mamba) without a menu. The following code runs from the example directory in the checkout.

```coffee
grab {stellar,readProject} from '../../dist'
grab {readFileSync} from 'node:fs'

project = readProject readFileSync('penny.mamba','utf8')
client = stellar {network:'testnet'}
result = client.preview project
console.log result.payment.code,result.payment.raw
```

Expect **SPUD** and **1040000000 raw units**. Use `result.draft` to inspect the proposed payment. The CLI's JSON output contains the same project, draft and decoded payment.

To use the compiled module from an installed tarball, import `@codecomeup/penny` instead of the relative build path. The compiled library needs no global MambaScript compiler. It wraps the [official Stellar JavaScript SDK](https://github.com/stellar/js-stellar-sdk). 

| Call | What comes back |
| --- | --- |
| `client.sampleWallets(project, true)` | An offline example after opening the trustline |
| `client.quote(project, pair, snapshot)` | A cost breakdown using supplied ledger and wallet data |
| `client.checkWallets(project, pair)` | A promise for a read-only testnet report |
| `client.asset('SPUD', issuer)` | A native SDK Asset bound to a specific issuer |
| `client.account(issuer, '10')` | A fresh SDK Account snapshot using a supplied current sequence |
| `client.trustline(spud, cafe, '104')` | A changeTrust operation for the cafe to authorize |
| `client.payment(spud, cafe, student, '1')` | A holder-to-holder payment operation |
| `client.plan(coin, accounts)` | A testnet preview with the unsigned transaction in base64 XDR and its digest |
| `client.review(draft, coin, accounts)` | A decoded summary after exact comparison with an independent expected plan |
| `client.toBaseUnits('0.0000001')` | The string `'1'` |
| `client.fromBaseUnits('1040000000')` | The string `'104'` |

A trustline is an account's agreement to hold a particular asset. Its limit does not set a global supply cap. The project uses a separate issuer and distributor so distributing a potato doesn't create one. See [Stellar's asset model](https://developers.stellar.org/docs/learn/fundamentals/stellar-data-structures/assets).

## Explore the evidence

- [Read the testnet rehearsal](docs/rehearsal.md) to see why Goat Cafe kept 103 SPUD and a guest received one. The optional `npm run verify:spud` command reads the existing testnet evidence and hosted files online.
- [Review the public draft](docs/qualification.md) to see which questions a technical test cannot answer. The [mainnet operator guide](docs/mainnet.md) is a separate reference for a deliberately approved real release.

## Check the work in a source checkout

| Command | Scope |
| --- | --- |
| `npm run acceptance` | SPUD, process interruption and recovery, local HTTPS with OpenSSL and the public series counting contract |
| `npm run test:browser` | Both Kofu themes, the receipt, launch practice and a simulated mainnet page at five widths in Chromium |
| `npm test` | Current SDK, boundaries, coverage inventory and acceptance |
| `npm run coverage` | Enforce 100% lines, branches and functions in all compiled CLI and SDK modules |
| `npm run legacy` | Run the archived offline challenges and their separate coverage check |
| `npm run test:packed` | Install the tarball into an isolated consumer using the npm cache. Compare CLI and SDK output and reject unattended mainnet launches. |
| `npm run check` | Both coverage gates and the historical acceptance run |
| `npm run bench` | Offline measurements of exact quantities, direct SDK construction, Penny planning, review, four-envelope release verification, wallet signature validation, wallet estimates, Kofu rendering, site generation and SPUD evidence replay |

Read the [launch checklist](docs/launch.md) for what counts toward 104 and [SDK design notes](docs/sdk.md) for the wire contract. The archived exercises in the source checkout’s `legacy` folder retain the original source and dependency lock. They are excluded from the package and never count as mainnet launches.

## Rights and release history

The [MIT license](LICENSE) covers Penny’s code and documentation. The example stories, artwork and brand materials remain reserved. The packaged fonts have separate upstream licenses in `dist/licenses.txt`. See [what changed in this beta](CHANGELOG.md).
