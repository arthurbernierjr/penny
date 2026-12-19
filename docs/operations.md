# Which command should I run?

Use `penny --help` for the syntax and `penny --version` when reporting a problem. The examples below assume Penny is on your PATH. With a local install, use [the installed binary](install.md). Replace folder names with your own paths.

## What stays local?

| Question | Command | Result |
| --- | --- | --- |
| What am I proposing? | `penny review my-coin --json` | An expired, unsigned testnet example |
| Can I change the name? | `penny my-coin` | Editing and saving stay local. The menu also offers separate network checks. |
| Can I reuse the last amount? | `penny next my-coin second-coin` | A new draft with the previous quantity suggested |
| What changes if the recipient is ready? | `penny wallets my-coin --prepared` | Fictional wallet costs |
| Who ends up with the tokens? | `penny consequences my-coin --sample --json` | A simulated sequence of operations |
| Can I see the website? | `penny site my-coin --sample` | Local Kofu files for a demonstration |
| What still needs a decision? | `penny qualify my-coin --json` | A revision and a hold |
| Can I prepare public metadata? | `penny launch my-coin --stage` | Interactive staging with public addresses. Upload is separate. |
| Which projects are recorded? | `penny series my-collection --json` | Local manifest and archive checks |
| Can I preserve a verified opening? | `penny archive my-coin --json` | An offline export for a completed public opening |

The [series guide](season.md) explains the manifest and how to preserve its trusted pins separately. Protect exported archives until you have reviewed their contents. An archive cannot replace the local journal during a pending submission.

## Which commands use the network?

`wallets --testnet` and `consequences --testnet` use public account information. `site --verify` checks hosted files. These reads can disclose addresses or a hostname to providers. A generated page alone proves nothing about a payment.

**Signing commands can send a transaction.** On testnet, `sign` advances an opening and `gift` moves a holder’s balance. Both require `--testnet`. The public launch command with the mainnet flag can spend real funds and permanently disable an issuer. Skip it throughout the beta walkthrough. See the [separate public reference](mainnet.md) for its limitations.

Use a trusted terminal with recording disabled. Inspect the network, amount, destination, fee, expiry and any lock independently in your wallet. Only paste a signed envelope at the hidden prompt. Clear the clipboard afterwards. Hiding input cannot protect it from a clipboard manager or a compromised machine.

## The terminal stopped after I opened the wallet

Keep the original folder and its hidden `.penny/` directory together. Do not delete, edit, clone or reset the journal to get another prompt. Pick the row for the transaction you were working on.

| Pending action | Check without sending again |
| --- | --- |
| Testnet setup or issue | `penny recover my-coin` |
| Testnet treasury gift | `penny recover-gift my-coin` |
| Public issue | `penny recover-public my-coin --json` with the original trusted RPC configuration |

Recovery can write local evidence and staged files. If the result says **repair-site**, the issue has been verified. Publish only the files in the indicated upload directory and recheck. If it says **held**, keep the original record and investigate reader availability, history, ledger freshness and the exact hash. A missing result can still be ambiguous after expiry. Never infer permission to resend from a missing record.

## Read the exit status

A successful command returns 0. An input or operational failure generally returns 1, invalid command usage 2 and a hold or incomplete decision 3. Cancellation can return 130. A 3 from qualification is expected. A 3 after wallet handoff needs recovery. For automation, read both the command-specific status and the structured output. Keep diagnostics on stderr separate from JSON.

Report problems with the command, version, expected result and sanitized error. Leave out wallet material, terminal histories, RPC URLs and `.penny/`. If an install fails, check Node first. If a relative file is missing, check your working directory and the case of the path. If an example fingerprint changes after an edit, reinstall the original example or use your separate working copy.
