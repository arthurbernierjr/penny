# Your first five minutes with Penny

Goat Cafe wants to receive 104 Emotional Support Potatoes. Before you open a wallet, can you tell which account needs to do something first, and how much it costs? You can answer both questions with the installed package.

## Get the CLI

Start in an empty directory with Node 24 or newer and npm. These examples use a POSIX shell. The first install may need a connection for dependencies. Point npm to the downloaded file. Once installed, the exercise runs offline.

```sh
npm init -y
npm install --ignore-scripts /path/to/codecomeup-penny-0.1.0-beta.1.tgz
penny=./node_modules/.bin/penny
examples=node_modules/@codecomeup/penny/examples
"$penny" --version
"$penny" review "$examples/spud"
```

Expect `0.1.0-beta.1`, then the following lines among the output.

```text
Initial issue      104 SPUD  ·  1040000000 raw units
First recipient    Goat Cafe treasury
OFFLINE   /   UNSIGNED   /   EXPIRED
Testnet payment to a sample account. Supply cap unverified.
```

One SPUD divides into ten million raw units. The payment describes how many units the cafe would get. A different operation controls whether the issuer can make more. That’s why the words “limited edition” on the brief and “unverified” on the payment can both be right.

## Find the missing step

```sh
"$penny" wallets "$examples/spud" --sample
"$penny" wallets "$examples/spud" --prepared
```

Look under **Distributor**. In the first example the cafe needs a trustline, a record that says it accepts SPUD from this issuer. In the second, the line already exists.

| Fictional quote | Operations | Estimated fees | Additional reserve |
| --- | ---: | ---: | ---: |
| Cafe still needs a trustline | 4 | 0.00004 XLM | 0.5 XLM |
| Trustline already exists | 3 | 0.00003 XLM | 0 XLM |

The fee pays for an operation. The reserve stays in the account while the line needs it. The second quote has no **additional** reserve because the account already carries that cost. These figures belong to the example.

## Follow a potato

```sh
"$penny" consequences "$examples/spud" --sample --json
"$penny" series "$examples"
"$penny" qualify "$examples/spud"
```

Look for `later.remaining` in the JSON. Giving one potato to a friend leaves the cafe with 103. The friend has one. The total is still 104. The collection should have ten drafts and no archived issues. Qualification prints **PUBLIC LAUNCH ON HOLD** and exits with status 3. The domain is a placeholder and the release decisions are still open. This is the correct stopping point.

Try the same exercise with `"$examples/plate"`. If there is only one plate, what should the treasury have after giving it away?

## Make a draft you own

```sh
"$penny" new my-coin
"$penny" review my-coin
```

Follow the [draft guide](drafts.md). Save before reviewing. Use original material. Leave package examples alone because reinstalling can replace them. Never put passwords, secret keys or signed transactions into a draft. For an app that uses Git, add these lines to its own `.gitignore` **before** starting any wallet work.

```gitignore
.penny/
.env
.env.*
secrets.mamba
*.key
*.keys
*.pem
```

Penny reads a restricted set of fields from `penny.mamba` as data. You do not need to install a global compiler. The commands in [the source workshop](first-run.md) use a different directory layout. For installed commands in the other guides, replace `./dist/cli.js` with `"$penny"` and `examples/spud` with `"$examples/spud"` in the same shell. Run commands that write files only in a project you own.
