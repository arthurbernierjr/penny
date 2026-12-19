# Project 001 · Emotional Support Potatoes

The series aims for 104 distinct Stellar mainnet assets, each with a story and a working public website. The first potato sits next to a developer who's been debugging for two hours. It can't fix the bug. It's staying until they do.

## Current milestone · test Penny and document the workflow

Start with the [offline walkthrough](first-run.md). A new developer should be able to explain the issue, identify a hold and recover a simulated launch without help. Record confusing steps and fix the workflow or guide before planning the content. Reserve the real SPUD issue for filming day, with separate approval then.

### Framework checks

- [x] Create, edit, cancel and reopen a public draft in the guided terminal.
- [x] Check the complete CLI JSON preview against the compiled SDK.

- [x] Give the project an original name, code and proposed amount.
- [x] Keep the demonstration accounts separate from the token description.
- [x] Construct exactly one unsigned SPUD issuer payment to the cafe.
- [x] Independently check the network-specific transaction hash, issuer, amount, destination, fee field, bounds and sequence.
- [x] Rehearse the separate trustline and holder payment operations without sending either.
- [x] Hold the supply-cap verdict at unverified. A proposed payment alone proves no limit.

- [x] Compare the [SPUD wallet examples](wallets.md) before and after opening the receiving trustline. Account for each payer, including any separate activation wallet.
- [x] Check public testnet addresses on demand and report reserve shortfalls, authorization and capacity. Keep the public project free of wallet credentials.

- [x] Render SPUD with Kofu and open the [wallet metadata and PNG](site.md) independently over local HTTPS. Exercise an existing website and a second design.
- [x] Check the website against simulated testnet issuer records. Hold on wrong metadata, image or missing back-link.
- [x] Repeat on an owner-controlled staging hostname with a real testnet issuer before relying on a domain binding.

- [x] [Read the release rehearsal](release.md) with independent payer sequences, costs, a proposed lock and a later gift.
- [x] Check alternate signing power and administrator evidence. Keep unknowns visible and reject a hidden payment even with an updated digest.
- [x] Reject a quote in the terminal without changing the draft or a wallet.

- [x] Test a single external signature on the exact SPUD issue and lock. Hold if the network, account, operations or fee changes.
- [x] Kill the submitting process during a simulated send, [recover in another terminal](recovery.md) and reopen the original receipt without sending again.
- [x] Exercise missing, conflicting, expired and failed evidence with a simulated RPC service.

- [x] [Issue and lock 104 SPUD on testnet](rehearsal.md), then approve a separate one-unit gift. Recover both hashes and check the 103/1 split and remaining powers independently.
- [x] Reject the changed icon and broken domain. Verify the corrected site against the unchanged supply.

## Public review

- [x] Review SPUD's [story, artwork, allocation and open decisions](qualification.md). Keep release approval separate.
- [x] Exercise fresh account bindings, private metadata, budgets, stale state, changed instructions, controls and wallet refusal with simulated public providers.
- [x] Independently reconstruct the issue envelope using typed XDR. Test the packed SDK and CLI away from the checkout.

## Phase 9 rehearsal

- [x] Exercise the [guided launcher](mainnet.md) with disposable accounts and simulated funding, wallet responses and network providers.
- [x] Interrupt submission after a simulated ledger close. Recover the original issue, verify the treasury, repair the site and export the same release twice.
- [x] Refuse duplicate series slots and count only completed local receipts. No fixture updates the real series register.

## Phase 10 · repeat the workflow

- [x] Recreate [drafts 002–010](series.md) from the previous draft without copying its identity or approvals.
- [x] Verify each draft against a disconnected simulated ledger, including the lost response, site repair and receipt replay.
- [x] Open all nine original Kofu stories, check the illustrations and try all 27 choices locally.

## Filming day · what will count as a launch

For a collection rehearsal, follow [the season handbook](season.md). The ten drafts are checked against their revisions. Local simulations exercise opening, repair and archive recovery without changing the public count.

These decisions can wait until filming. They do not block framework testing or documentation.

- [ ] Review the story, original artwork, project domain, allocation, distribution terms, permissions and costs.
- [ ] Prepare real account bindings and an independently checked recipient trustline. Confirm the website's asset metadata and issuer home domain before any irreversible lock.
- [x] Rehearse on testnet and exercise a lost response in the interruption test. Confirm the control policy separately from the initial amount.
- [ ] Review the real public transaction and obtain specific approval in the wallet. Reconcile its result by hash. Never repeat the issue to fix a site or an ambiguous result.
- [ ] Verify the mainnet asset, confirmed initial issue and transaction hash independently. Record the ledger and relevant remaining powers.
- [ ] Publish the working site and confirm its metadata identifies the same issuer and code. If the site fails, repair it independently of the transaction.
- [ ] Record the release evidence and reviewed project version. Count the episode once.

The original counting contract in `test/series.mamba` uses imaginary events. The launch tests in `test/launch.mamba` exercise the SDK register against isolated simulated journals. The testnet audit and the public preflight alone cannot count an episode. A transfer, website alone, interrupted launch, replay or passing regression test earns no new episode. Duplicate episode numbers, tickers or sites are conflicts under the editorial rules.

The historical 104 challenges are separate test data. This project has made **zero public releases**.
