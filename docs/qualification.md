# SPUD public launch review

**SPUD is reserved for filming day.** During development, finish the [offline walkthrough](first-run.md) with a hold. The [testnet story](rehearsal.md) ends with a gift. The proposed public issue ends with the entire batch in a single treasury. Nobody has approved a public gift.

## Read the brief

Run these commands from the checkout after installing the dependencies. The CLI returns 3 because the release is on hold. You can run the preview separately.

```sh
npm run build
./dist/cli.js qualify examples/spud
npm run preview:qualify
```

Open [the Kofu review sheet](http://127.0.0.1:4387/). The fingerprint should match the terminal. It covers the source text of `penny.mamba`, the story and the re-encoded wallet PNG. Compare it again after any edit. It doesn't cover the rights to the design or convey permission to use a name. Keep the source SVG and any license records alongside the review.

## What I found in project 001

| Item | Finding and next decision |
| --- | --- |
| Story | The [rubber-duck debugging joke](../examples/spud/story.md) offers a concrete debugging exercise. The last question teaches the difference between a balance and minting power. The copy promises no returns, listing or liquidity. Keep the testnet results visibly separate from future public claims. |
| Art | The [source vector](../examples/spud/art/spud.svg) draws the potato, heart and Code Come Up lettering in the file. I found no external image references. The exported wallet PNG passed the transparency and size checks. The bundled Fraunces and DM Sans font notices travel in `penny/licenses.txt`. Confirm permission for the art, name and marks before release. The file inspection cannot establish ownership. |
| Identity | The template uses `spud.example`. The testnet issuer uses `spud.mastersinhustle.com`. Both are excluded from public qualification. Choose a permanent domain you control and plan for renewal. A locked issuer cannot fix a typo or follow a move. |
| Allocation | The draft assigns 104 of 104 SPUD to Goat Cafe treasury. Confirm who controls the account, its recovery arrangements and whether it represents creator holdings. Publish the concentration clearly. No distribution schedule, sale, liquidity deposit or public recipient has been approved. |
| Controls | The proposed limited edition pays the treasury and disables issuer signing atomically. A completed lock can strand the issuer’s XLM. Retaining issuance requires a different draft and disclosure. Review the [contract administrator](https://developers.stellar.org/docs/tokens/stellar-asset-contract) separately from account permissions. |
| Obligations | Document the issuer, intended jurisdictions, recipients, consideration, promotional claims and any ongoing promises. Have a qualified reviewer assess the actual offer and any later transfer, including disclosure, sanctions and tax obligations that apply. The [SEC’s interpretation](https://www.sec.gov/rules-regulations/2026/03/s7-2026-09) addresses assets and transactions separately. This engineering review gives no legal clearance. |

## What the technical tests cover

The qualification path has **no broadcast function**. It covers the final initial payment for an already funded, dedicated issuer, a prepared treasury and the built-in Stellar Asset Contract. Funding, creating trustlines, deploying the contract and setting a domain are separate actions with costs of their own. They require separate decisions. The `qualify` command only reads the local brief. The [separate launch command](mainnet.md) requires its own decisions. A developer can exercise the [read-only SDK](sdk.md#public-qualification) with trusted providers.

The high-level SDK builder and a second implementation using typed XDR must agree on the entire unsigned envelope. Both use Stellar's SDK. This is a second construction method within one codebase. Independent human review remains useful before signing anything. See [Stellar's transaction model](https://developers.stellar.org/docs/learn/fundamentals/transactions/operations-and-transactions) for network signatures and expiry.

An unavailable provider, older history without account creation, unexpected activity, a different contract administrator, a changed website or mixed ledgers stops the review. A wallet refusal ends the attempt. If you close the review window, start a new read. There is no pending public payment to recover in this phase. For an interrupted **testnet** submission use [the original journal](recovery.md).

Run `npm run test:packed` to check the actual npm tarball without publishing. Run `npm run check` for coverage and the legacy exercises. The public-provider fixtures use fresh, unfunded keys and simulated responses. These checks cannot certify a live mainnet wallet or account that has yet to be selected.
