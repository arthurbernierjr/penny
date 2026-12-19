# Your first penny.mamba

Imagine you are making Emotional Support Potatoes for Goat Cafe. The goal of this rehearsal is to write down the project clearly enough that someone else can reproduce the exact same proposed payment.

## Fill in the draft

Run `penny new spud` or open an existing project with `penny .`. The field hints are examples. You can leave optional fields blank. On an edit, Enter keeps a saved value and a single dash clears an optional field.

| Question | SPUD answer | Meaning |
| --- | --- | --- |
| Token name | Emotional Support Potatoes | Public display name |
| Asset code | SPUD | 1–12 ASCII letters or digits. Keep the case consistent. Penny reserves XLM. |
| Initial supply | 104 | Amount you want the first payment to issue. Up to seven decimal places. |
| Who can issue more? | Limited edition | Your desired policy. The preview does not enforce it. |
| Who receives the first issue? | Goat Cafe treasury | A public description of your intended allocation. No funds move. |
| Logo file | art/spud.png | Project-relative artwork reference |
| Story file | story.md | Project-relative copy reference |
| Website domain | spud.example | Hostname without a protocol or path. The example is fictional. |

If you plan to replenish the supply, choose **Replenishable**. If you're unsure, choose **Decide later**. In all cases the receipt must still say the cap is unverified. The site, logo, story, policy and allocation are notes. The command does not open the referenced files, change any account or contact a server.

## Read the preview

The project holds two kinds of information. The proposed Stellar payment encodes the asset code and amount against the same fixed demonstration accounts as the SDK. Editorial fields such as the name and website have no effect on the payment hash. Change the supply to 24 and the hash will change. Rename the potato and the hash will stay the same.

An existing draft opens directly in review. You can change a field, check the result, then change another. The original file stays in place until you select **Save penny.mamba**. If you edit the file elsewhere before saving, Penny checks its contents again and refuses a stale edit. Avoid concurrent writers. The CLI stages a replacement beside the original and uses a rename when editing. New drafts use an exclusive link. Filesystems must support these operations.

## Edit by hand

```coffee
# Project 001 · public creative brief. Issuance and allocation are intent.
coin =
  name: 'Emotional Support Potatoes'
  code: 'SPUD'
  issue: '104'
  policy: 'limited-edition'
  allocation: 'Goat Cafe treasury'
  image: 'art/spud.png'
  story: 'story.md'
  site: 'spud.example'
share coin
```

Start with `coin =`, indent each field by two spaces, quote values with single quotes and end with `share coin`. Escape apostrophes as `\'` and backslashes as `\\`. Ordinary whole-line comments beginning with # and blank lines are supported. The three required fields are name, code and issue. A three-field Phase 1 draft opens with an undecided policy. The next guided save writes all eight fields.

Penny reads a restricted data format. It never loads a draft as a JavaScript or MambaScript module. Calls, dynamic expressions, extra statements, unknown keys and duplicate fields are rejected. Keep the file under 8 KiB and each field at most 240 characters. Never put secrets in it, even in comments. The checks for credentials cannot detect every possible secret.

## Use from a terminal or script

`penny review --json` is read-only. Its output matches `client.preview(readProject(text))` in the SDK. It prints a single JSON object on stdout. Diagnostics go to stderr. Run `penny review path/to/folder` for a human-readable summary. Use `NO_COLOR=1` to disable gold headings. Redirected input uses numbered choices.

A successful review or save exits with 0. Invalid files and write failures return 1. Incorrect command usage returns 2. Cancel with Ctrl-C or `/cancel` for exit 130. End-of-input before a decision cancels the draft. Draft editing and review cannot submit transactions.

Select **Check wallets and costs** to inspect an unsaved edit before you decide whether to keep it. **Back** returns to the draft. Reopen the saved version with `penny wallets . --sample`. Public wallet selections last only for the check and are never written into the draft. The [wallet guide](wallets.md) explains testnet access and exit codes.

## Start from a previous quantity

Run `penny next <previous-folder> <new-folder>` with a new destination outside the source project. Enter keeps the previous quantity. Supply a new name and code. A fresh draft starts with an undecided issuance policy and blank optional fields. Save creates only `penny.mamba`. The [series exercise](series.md) shows how to check what changed.
