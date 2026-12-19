# Reading Penny from the outside in

The package exports two paths. `stellar({network:'testnet'})` builds a testnet client. Its `checkWallets`, `checkRelease`, `verifySite`, `audit`, `rehearsalSite` and `recover` methods can read the network. **Both `signNext` and `give` can submit on testnet.** Separately, the top-level **`launchPublic` can submit on mainnet** through the adapters you provide. A testnet client cannot constrain a separate top-level call. The account and payment builders take amounts and sequence numbers as text. Do not supply secrets, untrusted executable modules, proxies or live objects with side effects.

1. `src/amount.mamba` validates the text, shifts the decimal point with string operations and checks the result against the signed 64-bit maximum. When two canonical digit strings have equal length, their alphabetical and numerical order agree. This keeps every digit exact without converting through a floating-point number. Seven fractional places give each raw unit a value of 0.0000001. Positive classic amounts stop at 922337203685.4775807 per field. Conversions allow a zero balance. Payment and trustline builders require positive inputs to avoid accidental trustline removal.
2. `src/classic.mamba` validates public G addresses and uses SDK snapshots. The supplied sequence is the account's current sequence. The SDK account helper returns a fresh snapshot. The planner checks the same sequence limit and computes the successor as an exact integer. Ordinary payments exclude the issuer at both ends so issuance and redemption cannot hide inside a gift.
3. `src/plan.mamba` accepts a coin with exactly name, code and issue, plus a separate object with issuer, distributor and sequence. It builds a single payment with a fixed illustrative 100-stroop fee and a deliberately expired time bound. For this expired rehearsal alone, Penny builds the payment and envelope using the Stellar SDK’s typed XDR classes. The SDK serializes the envelope and hashes it for testnet. There is no cache of wallet state, payments or hashes. The display name lives outside the transaction. A transaction hash cannot authenticate it.
4. Review reconstructs the expected envelope from your independent inputs, compares the network label, XDR and network-specific digest, then decodes the payment through the SDK. XDR is the binary format Stellar uses for transactions. Its base64 representation is safe to compare verbatim here because Penny accepts only its own canonical preview format. The network passphrase enters the hash separately.

Try this from the root of a [built source checkout](first-run.md). Save the example as `read-spud.mamba` and run `npx mamba read-spud.mamba`. The first half makes a preview and the second reads it with the Stellar SDK.

```coffee
grab {TransactionBuilder,Networks} from '@stellar/stellar-sdk/base'
grab {readFileSync} from 'node:fs'
grab {stellar,readProject} from './dist'

coin = readProject readFileSync('examples/spud/penny.mamba','utf8')
client = stellar {network:'testnet'}
result = client.preview coin
tx = TransactionBuilder.fromXDR result.draft.xdr,Networks.TESTNET
console.log tx.operations[0].amount
```

Expect `104.0000000`. The separate acceptance test checks the underlying integer field and a pinned hash. It also compares the envelope and digest to the SDK’s high-level `TransactionBuilder` across 240 combinations of code, amount, issuer, recipient and sequence. A substituted amount and recomputed hash still fail when reviewed against the original inputs.

A preview does not query balances, fees, active signers, trustline capacity or history. Its checks establish consistency with the proposed payment. They cannot establish a real issue, identity ownership or maximum supply. This preview has no signing or submission path. The separate testnet workflow requires explicit wallet and submission decisions.

## Follow a wallet check through the source

Start at `walletGuide` in `src/wallet-ui.mamba`. Sample mode builds two illustrative account rows in `src/sample.mamba`. Testnet mode asks for two public keys in memory. Both paths call the same cost calculator. Neither replaces the sample identities in the Phase 2 payment envelope.

Use `client.checkWallets(project, pair)` for live reads. The optional third argument accepts a Fetch-compatible function for testing. In `src/testnet.mamba`, Horizon and RPC must both identify as testnet before account lookup. Both account responses must name the same ledger as the latest Horizon ledger record. Penny retries a mismatch once. The ledger must be at most 90 seconds old and at most 30 seconds ahead of the local clock. RPC fee statistics must be within five ledgers. Every HTTP call has an eight-second timeout and refuses redirects.

For offline analysis, `client.quote(project, pair, snapshot)` takes the following plain data. The caller is responsible for the authenticity and freshness of offline inputs.

- `pair` holds distinct public address strings named `issuer` and `distributor`.
- `snapshot.passphrase` is the SDK testnet passphrase. `snapshot.ledger` supplies numeric `sequence`, `base_reserve_in_stroops` and `base_fee_in_stroops`.
- `snapshot.stats` is the RPC fee result, including numeric `latestLedger` and decimal string `inclusionFee.p90`.
- `snapshot.issuer` and `snapshot.distributor` contain Horizon account records. Use `null` only for a confirmed absent account. Unknown data must never be translated to zero funds.

In `src/wallets.mamba`, `inspectAccount` computes the existing reserve, `receiving` measures usable trustline capacity, and `budget` calculates each payer’s deficit. Read `checksPassed` alongside `fixes`. The [worked example](wallets.md) describes what a pass actually covers.

## Website integration

```coffee
grab {createServer} from 'node:http'
grab {readFileSync} from 'node:fs'
grab {stellar,readProject} from '@codecomeup/penny'

client = stellar {network:'testnet'}
folder = 'examples/spud'
project = readProject readFileSync(folder + '/penny.mamba','utf8')
draft = client.site folder,project
server = createServer client.handler(draft)
server.listen 4384,'127.0.0.1'
```

`client.site(folder, project, issuer, theme)` builds public files in memory. Omit the issuer for an example, or pass an explicit public G address. Choose `sunny`, `ink` or `existing`. The last choice omits the page and styling. Use `client.handler(bundle)` with a trusted build. It serves GET and HEAD requests for named files only.

`src/site.mamba` validates public inputs, builds SEP-1 metadata and prepares a clean PNG. `src/page.mamba` renders the Kofu component on the server. `src/hosting.mamba` supplies the response headers. `src/site-ui.mamba` connects them to the terminal. No browser runtime is needed.

`client.verifySite(folder, project, issuer)` rebuilds the expected metadata and icon, checks both HTTPS endpoints, then reads the testnet issuer. Inspect `linked`, `observed`, `domain`, `active` and `ledger` on the returned report. An optional fourth argument accepts a Fetch-compatible transport for isolated tests. See the [site guide](site.md) for hosting requirements and limits.

## Review a whole release

The single-payment API is unchanged. Use the following MambaScript from the checkout root for a [complete release rehearsal](release.md).

```mamba
grab {readFileSync} from 'node:fs'
grab {stellar,readProject} from './dist'
client = stellar {network:'testnet'}
project = readProject readFileSync('examples/spud/penny.mamba','utf8')
{pair,snapshot,gift} = client.exampleRelease project
report = client.previewRelease project,pair,snapshot,gift
candidate = JSON.parse JSON.stringify(report)
verified = client.reviewRelease candidate,project,pair,snapshot,gift
console.log verified.transactions.length,verified.later.remaining,verified.cap
```

Expect `4 103 unverified`. Omit the gift in both calls to model launch alone. A gift has exactly two fields, a public holder address in `recipient` and a positive decimal string in `amount`. The caller supplies the expected project, addresses, evidence and gift independently of the received report. Treat reports as plain JSON data. Use the freshly rebuilt return value. An attacker who can replace the trusted inputs as well as the report can change the expected outcome.

- `src/wallets.mamba` validates the project, issuer and treasury once per preview and shares them with its cost calculation. Every review starts over with the supplied snapshot.
- `src/release.mamba` advances a separate sequence for each payer. It wraps SDK operations in a typed, unsigned XDR envelope with an expiry of one second after the Unix epoch. The SDK decodes those exact bytes for the displayed operations, fees and testnet hash. The release tests rebuild the same steps through the high-level SDK builder as a cross-check. Review compares the entire report, including exact XDR, order, fees, descriptions and warnings. A new digest for a different payment cannot make that payment part of the original plan.
- `src/controls.mamba` reads Horizon thresholds, signers, flags and the public contract administrator. For offline review extend the wallet snapshot with account sequence strings, issuer signers, thresholds and flags. Optional `snapshot.sac` carries `contract`, `admin` and numeric `ledger`. A contract mismatch or a different ledger yields unknown. Supplied evidence is an input assumption.
- `client.checkRelease(project, pair, gift, request)` returns a promise for a fresh testnet rehearsal. Gift defaults to null and request defaults to Fetch. The read can cross a ledger boundary before the administrator simulation returns. Retry later for fresh evidence. A failed simulation cannot clear the warning.
- `src/release-ui.mamba` presents the terminal decisions. `src/receipt.mamba` renders only fictional inputs through `client.sampleReceipt(folder, project)`. The normal Kofu site exporter never includes the release review.

The release-level verdict is always unverified. `costs.checksPassed` applies only to the narrower wallet quote. No Phase 5 result authorizes spending.

## External wallet adapter

Use `client.signNext(folder, pair, adapter)` with a trusted local folder containing the saved project. The pair contains the issuer and distributor public G addresses. Each adapter method can return a promise.

| Method | What the application must do |
| --- | --- |
| `review(step)` | Display the exact asset, source, destination, network, sequence, fee, expiry, operations, warnings and hash. Return the full digest only after approval. This copy omits XDR. |
| `sign(step)` | Have the external wallet sign `step.xdr` with `step.passphrase` for `step.source`. Return the signed envelope as canonical base64, without submitting it. |
| `submit(step)` | Ask separately whether to send this specific verified transaction. Return its digest only after explicit approval. |

`client.recover(folder)` returns the last recorded outcome or queries the original digest. A confirmed receipt includes network, code, issuer, phase, digest and ledger. Only a confirmed non-issue step allows another explicit call to advance. Results can also be `empty`, `declined`, `held` or `failed`. See [recovery instructions](recovery.md).

The optional final argument of both calls is a trusted Fetch-compatible transport for testing. It sees signed bytes when sending and controls the evidence used for reconciliation. Keep the default in normal use. Never take a transport or wallet adapter from a draft.

Follow the flow through `src/sign-ui.mamba` for prompts, `src/signing.mamba` for fresh plan construction and approval, `src/journal.mamba` for durable exclusive records and `src/settlement.mamba` for signature verification, submission and read-only settlement checks. The isolated acceptance example in `test/recovery.mamba` uses temporary test keys with an in-memory network.

## From treasury payment to public receipt

- `client.give(folder, recipient, '1', adapter)` requires the original confirmed issue. It checks both holders, liabilities, fee budget and receiving capacity before signing and again before dispatch. The treasury signs this payment. To read the saved gift use `client.recover(folder, globalThis.fetch, true)`.
- `await client.audit(project, proof)` accepts the public proof object in [the SPUD example](../examples/spud/testnet.json). It compares the initial issue and a single gift with the specified original distribution. It expects these two holders to account for the full outstanding batch. After other transfers it can reject a perfectly valid asset because the balances no longer match this rehearsal.
- `await client.rehearsalSite(folder, project, proof)` runs that check and builds a static Kofu receipt only when the home domain matches and both mint paths are blocked. It returns the same public file map as `client.site`. Check the deployed files separately with `client.verifySite(folder, project, proof.issuer)`.

See [the ledger walkthrough](rehearsal.md) for the actual run. Each read depends on trusted providers. Only pass a replacement Fetch implementation in trusted tests.

## Public qualification

The package exports the following functions separately from the testnet client. Qualification never submits. Mainnet issuance uses the separate launch API below. In a trusted host application, review the draft and keep bindings outside the project.

```coffee
grab {qualification,candidateFiles,reviewPublic} from '@codecomeup/penny'

# Inspect the local revision before selecting accounts.
sheet = qualification folder
console.log sheet.revision,sheet.holds

# Supply independently reviewed values. Never auto-approve a new revision.
bindings = {
  network:'mainnet'
  issuer:publicIssuer
  distributor:publicTreasury
  revision:reviewedFingerprint
  domain:approvedHost
  maxFeeXlm:feeLimit
  maxLockedXlm:exposureLimit
}
staging = candidateFiles folder,bindings

# After separate staging and account setup, check the same bindings.
check = ->
  report = waitForIt reviewPublic(folder,bindings,adapters)
  console.log report.status,report.authorized
```

- Both limits are decimal XLM strings. The fee covers the whole initial issue transaction. The lock limit covers the entire issuer balance before fees, conservatively. It can be zero for a replenishable issue. Neither amount approves setup, a gift or a sale.
- `candidateFiles` returns the reviewed PNG and a [SEP-1](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0001.md) draft with status `private`. This label is metadata. Anyone with the URL can still read hosted files. Serve the exact bytes with the [required headers](site.md). This path supports one dedicated asset per domain.
- `adapters.request(url, options)` is trusted Fetch for the approved HTTPS host and Horizon. `adapters.rpc(method, params)` returns the unwrapped result from a trusted public Stellar RPC provider for getNetwork, getLedgerEntries and getFeeStats. Set a deadline on that adapter. Never read provider URLs or adapters from a coin file.
- `adapters.confirm(message)` must display the complete one-time review and obtain an explicit issuer wallet decision. It returns a raw Ed25519 signature over the exact UTF-8 message as a Uint8Array, or null to decline. This is a Penny-specific message adapter. A wallet that only signs transactions or adds a prefix cannot be used as-is. Never paste a seed into Penny. No payment envelope is sent to the adapter.
- Matching checks before and after that decision return `reviewed` and `authorized: false`. The unique message, public network, 180-second window, account data, issuer sequence, recipient, policy, budgets and draft fingerprint belong to one review. A new review requires fresh consent. No review, cached journal or testnet signature authorizes a public transaction.

Preflight supports up to 197 prior issuer operations for a limited edition and 198 for a replenishable asset. Count creation as the first operation. Only trustline and account settings changes may follow before the opening. This leaves room for the issue in a 200-operation page with a slot to spare. If additional trustlines arrive before inclusion, recovery can read up to five ascending pages within one ledger snapshot. A missing cursor or a ledger change can leave the result on hold. It checks a single zero-supply asset row and the canonical contract administrator. The supported accounts have one weight-one master and thresholds at most one. Restricted, delegated and multisignature policies stop here. Providers can omit history or disagree. A user must separately confirm account provenance and control. See the simulated adapters in `test/support/public.mamba` in the source checkout.

## Opening a public issue

Read [the operator guide](mainnet.md) first. `launchPublic(folder, bindings, adapters)` uses the same seven binding fields as `reviewPublic`. It rechecks the project, accounts, website, fees and contract before requesting a signature and again before submission. Never call it from a page render, retry loop or unattended build.

Supply trusted `request` and `rpc` readers as above, including the RPC method `getTransaction`. The host implements four additional callbacks.

| Callback | Contract |
| --- | --- |
| `approve(review)` | Display the complete proposal. Return the digest only on a deliberate decision to reserve that exact issue. |
| `sign(unsignedXdr, review)` | Ask an external single-master wallet for a signed envelope on the public network. Keep broadcasting disabled in the wallet. |
| `authorize(review)` | Ask separately whether to spend real XLM and apply this policy now. Return the digest on approval. |
| `submit(signedXdr)` | Deliver once through the trusted provider. Disable transport retries. A successful response alone gives no credit. |

A host application controls these callbacks. Penny cannot establish that a human saw a screen in a third-party adapter. Never implement decisions by automatically returning the supplied digest. The CLI implements the interactive path in `src/launch-ui.mamba`.

For recovery, provide readers alone. The following example never opens a wallet.

```coffee
grab {recoverPublic,releaseRegister} from '@codecomeup/penny'

resume = (folder,readers) ->
  outcome = waitForIt recoverPublic(folder,readers)
  if outcome.status is 'verified'
    console.log outcome.release.transaction
    console.log releaseRegister([{episode:1,folder:folder}])
  otherwise
    console.log outcome.status
```

A `repair-site` result includes the verified opening facts and a public Kofu bundle in memory. The CLI stages that bundle on disk. A `held` response contains the original digest and grants no further action. The register reads trusted local journals and rejects conflicting episodes, codes, sites and hashes. It counts historical launches even if the site later goes down. Recheck current hosting separately. Checksums detect local corruption. They cannot authenticate a journal supplied by a stranger.


## What a reader must return

For the historical check Penny compares the [Horizon transaction](https://developers.stellar.org/docs/data/apis/horizon/api-reference/resources/transactions/object) and [Stellar RPC getTransaction](https://developers.stellar.org/docs/data/apis/rpc/api-reference/methods/getTransaction) records. Include the original envelope and the base64 result in both responses. A parsed summary by itself will fail. The result fields are `result_xdr` and `resultXdr` respectively. Penny decodes the common result with the Stellar SDK, checks each operation’s success in order and matches its actual fee to Horizon’s `fee_charged` in stroops and the reviewed ceiling. Missing history is unresolved. Keep the original journal and seek a reader that retains the required ledger.
