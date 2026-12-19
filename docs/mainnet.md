# The first public issue

**Real funds and irreversible changes are possible.** The SPUD example has no public launch approval. For development, use the [offline walkthrough](first-run.md). The existing testnet potato has a public website. That website and the two testnet payments give no permission to issue anything with real funds. The commands below describe the launch tooling. No mainnet deployment has been verified.

## Start with the question that matters

If your laptop shuts down after the wallet opens, which button would you press next? Use **`penny recover-public <folder> --json`** for a mainnet issue. For a testnet opening use `penny recover <folder>`. For a testnet gift use `penny recover-gift <folder>`. The wallet might have signed and the network might have accepted the payment before you saw the reply. Keep the original folder. The saved transaction hash lets Penny ask what happened.

Try the three cases on the [offline Kofu page](http://127.0.0.1:4387/#recovery) after running `npm run preview:qualify`. The proposed opening sends all 104 SPUD to Goat Cafe treasury. The one-potato gift belongs to the testnet story alone.

## Before opening a wallet

1. Work from a trusted, backed-up local project. Keep the rehearsal unchanged. Set the permanent HTTPS domain, artwork, story, allocation and issuance policy in the public draft. Review the [decision record](qualification.md) and get explicit approval for the final terms and rights.
2. Use a fresh, funded issuer and a separate funded treasury with the right authorized trustline and enough room for the full issue. Set the issuer home domain and prepare the built-in Stellar Asset Contract. Account creation, trustline setup, contract deployment and domain changes are separate actions. The launcher will not do them for you. This version supports one master signer per account, at most 197 prior issuer operations for a limited edition or 198 for a replenishable one, counting creation and no other issuer assets.
3. Run `penny qualify <folder>`. Compare the revision with the reviewed project. A hold is expected. Qualification cannot grant permission. Never enter seed phrases or secret keys.
4. Run `penny launch <folder> --stage` in your terminal. Enter only the two public G addresses. Upload the contents of the printed directory to that domain. Include the hidden `.well-known` directory. Serve the TOML as `text/plain` with `Access-Control-Allow-Origin: *` and the logo as `image/png`. A private status in the TOML still leaves the files publicly readable.
5. Set `PENNY_STELLAR_RPC` in your local environment to a trusted HTTPS mainnet RPC endpoint. Keep credentials outside the project. Penny also checks Horizon. Decide your total transaction fee ceiling and the maximum issuer XLM balance you accept leaving inaccessible. The second limit checks the whole issuer balance before fees. It is a snapshot. Avoid concurrent changes and never send additional funds to an issuer you intend to lock.

## Only after approval

**The next command can spend real XLM and permanently disable the issuer.** Run `penny launch <folder> --mainnet` only for the separately approved release. Enter the same two public addresses, your fee limit and your exposure limit in decimal XLM. Read the full destination, amount, policy, home domain, fee, expiry and hash. Enter stops at either decision.

Typing the displayed review phrase reserves the original hash. In your wallet verify the public network and exact details independently. Use sign-only mode and paste only the signed transaction envelope into a private terminal. Anyone with those signed bytes could submit them before expiry. Pause screen recording and screen sharing before opening the wallet. Keep signed bytes and credentials off camera. Penny hides the signed input in the interactive terminal. After verification, read the new prompt and type the full issue phrase with its six-digit number. This permits one submission. Pasting additional answers can cancel the session. The number guards against accidental input and does not authenticate a wallet. A limited edition disables the issuer key in the same transaction. The replenishable option leaves issuance open.

The quote lasts three minutes. A rejection, interruption or expired quote after reservation leaves the request on hold. Never delete the journal or copy the project elsewhere to bypass the hold.

## Recover, publish, verify

Run `penny recover-public <folder> --json` from the original checkout with the same RPC setting. This command cannot send a transaction.

| Result | Next action |
| --- | --- |
| `held` · exit 3 | Keep the original hash. Check again once readers have caught up. If records disagree or remain unavailable, investigate with the wallet and providers. |
| `repair-site` · exit 3 | The opening was verified. Inspect the generated files, get publication approval and upload **only** the contents of `uploadOnly`. Preserve hidden directories, use the correct MIME types and disable automatic HTML rewriting. Run recovery again. |
| `verified` · exit 0 | Save the returned `release` object with the public project revision. Compare its issuer, transaction, ledger, fee, website and opening allocation to the proposal. |
| Command error | Check the provider setting, original folder, draft and journal integrity. Restore reviewed files from backup if needed. Stop before any new wallet request. |

Penny compares the signed envelope, operation results, fee, successful inclusion and ledger across Horizon and RPC, then checks the issuer history, treasury balance, outstanding supply, signer controls and contract administrator. Keep the opening allocation unchanged until this succeeds. [RPC transaction history is bounded](https://developers.stellar.org/docs/data/apis/rpc/api-reference/methods/getTransaction). Recover promptly. A missing record cannot prove failure.

The first confirmed snapshot stays in `.penny/mainnet/opening`. Later website repairs use that snapshot and the original reviewed files. A release requires the exact HTML, stylesheet, two fonts, wallet image and [SEP-1 metadata](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0001.md) on the approved host. Keep `.penny` private. Never deploy the entire project. The [SDK register](sdk.md#opening-a-public-issue) counts the stored release once. A later sale, liquidity deposit or gift needs a separate plan.
