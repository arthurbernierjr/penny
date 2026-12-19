# How Penny decides what it can claim

Suppose you see a Kofu page with “104 SPUD” at the top. Did someone type that number into a file? Did a wallet authorize it? Did a ledger record it? Each question has a different source of evidence. This is the shortest path through the code for answering them.

## Follow the number from disk to screen

```text
penny.mamba + story + PNG
        │
        ├── project → plan → expired example payment
        │                └── decoded amount and transaction hash
        │
        ├── qualification → revision of the reviewed brief
        │                └── Kofu decision page
        │
        └── wallets → release → simulated stages and costs
                           └── Kofu receipt and practice exercise
```

Open [the SPUD draft](../examples/spud/penny.mamba). `issue` is text. [project.mamba](../src/project.mamba) reads the restricted draft and [amount.mamba](../src/amount.mamba) converts it into exact units. [classic.mamba](../src/classic.mamba) creates Stellar SDK objects. [plan.mamba](../src/plan.mamba) builds the proposed payment and checks that its decoded fields agree with the intended plan.

Change the story in your own copy. A payment for 104 stays a payment for 104, so its example transaction hash can stay the same. The revision from [qualification.mamba](../src/qualification.mamba) changes. That distinction matters when someone approves the artwork and the amount together. A pin detects a change only if you kept a trustworthy copy of the expected value.

[wallets.mamba](../src/wallets.mamba) asks whether the wallets have capacity and enough XLM. [release.mamba](../src/release.mamba) orders the proposed changes and tracks sequences by payer. [receipt.mamba](../src/receipt.mamba) turns those choices into a rehearsal. [site.mamba](../src/site.mamba) packages public files. [hosting.mamba](../src/hosting.mamba) serves those files without mounting your private project directory.

## Follow a signature across an interruption

```text
review the terms → reserve the hash on disk → external wallet
                                                    │
               check the exact signed envelope ←────┘
                               │
                   fresh approval and rechecks
                               │
                   one submission attempt
                               │
              read original hash and ledger evidence
                     ├── inconclusive → hold
                     ├── opening proved, site wrong → repair files
                     └── evidence and site agree → verified release
```

On testnet, follow [signing.mamba](../src/signing.mamba), [journal.mamba](../src/journal.mamba) and [settlement.mamba](../src/settlement.mamba). A separate [gift](../src/gift.mamba) spends the treasury’s existing tokens. [audit.mamba](../src/audit.mamba) distinguishes a lock in the original payment transaction from a later change of authority. The latter cannot support a claim that issuance and locking happened together.

For the public path, start at [public-launch.mamba](../src/public-launch.mamba). [public-review.mamba](../src/public-review.mamba) decides whether the proposed release fits the user’s limits. [public-read.mamba](../src/public-read.mamba) reads the network and the issuer’s history. [public-wire.mamba](../src/public-wire.mamba) reconstructs the intended transaction. [public-proof.mamba](../src/public-proof.mamba) checks the signed envelope, fee, operation results and opening state. [public-site.mamba](../src/public-site.mamba) handles the website evidence. Replacing a broken website does not require another issue.

The journal prevents a second attempt only while the trusted record is available to everyone operating that project. Separate folders and machines do not share a lock. Never run parallel launch copies. A locally recorded checksum cannot establish who controls the wallet, whether an operator altered every file or whether two providers are independent. Keep backups private. Store the original pin separately.

## What survives after the opening?

[archive.mamba](../src/archive.mamba) rebuilds the historical bundle from a completed record. [series.mamba](../src/series.mamba) checks the slots listed in [series.json](../examples/series.json). It will not discover other folders automatically. A receipt can remain valid after the cafe distributes its potatoes. Read the current balances separately before claiming the cafe still holds them.

## Change something without risking funds

Work in the full source checkout. Install with `npm ci --ignore-scripts`. The compiler produces CommonJS in `dist/`. Edit MambaScript in `src/` and the corresponding tests in `test/`. Kofu styles live beside the page code. The build copies styles, variable fonts and their licenses. The installed entry point is [index.mamba](../src/index.mamba) compiled to JavaScript. The CLI starts in [cli.mamba](../src/cli.mamba).

1. For an amount or operation change, add a case where the proposed value and decoded payment disagree. Run `npm run acceptance` with OpenSSL available.
2. For recovery, use the in-memory adapters in `test/support/`. Simulate a lost reply after inclusion and check both the number of submissions and the eventual receipt.
3. For a page change, run `npm run preview:series` and inspect a short and a long story. Install Playwright Chromium if needed and run `npm run test:browser`.
4. Install the separate historical dependencies with `npm ci --prefix legacy --ignore-scripts`. Run `npm run check` for the current and historical coverage gates. The current gate covers the compiled first-party modules. It does not measure test helpers, development scripts, browser pixels or upstream libraries.
5. Run `npm run test:packed` with dependencies in the npm cache. It installs the package in an isolated consumer, checks documentation links and exercises the shipped examples. Finish with `npm run bench` for offline timings.

Keep test fixtures fictional. Never substitute live provider credentials or a real wallet for the simulated adapters.
