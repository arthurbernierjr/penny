# One recipe, ten different jokes

Start with [the series checklist](season.md) to inspect every draft. Try [the SPUD walkthrough](first-run.md) first. Then start the collection from the source checkout with Node 24 and the locked dependencies installed.

```sh
npm run preview:series
```

Open [the local gallery](http://127.0.0.1:4390/), pick **The Last Plate** and follow **The story**. Ask Uncle Ray, Cousin Dee and Auntie what happened. Switch to **Asset details**. The proposed issue is one PLATE. If that plate changes hands, how many plates exist? One. Giving it away changes the holder.

The choices use native browser controls and Kofu-rendered HTML. Nothing is submitted, and there is no vote tally. The gallery checks the pinned entries in `examples/series.json` on startup. Each card opens a story or a separate expired receipt. Restart it after editing files.

## What each draft exercises

Amounts, treasury names and issuance policies below are test inputs. Every domain ends in `.example`. A lock means that the draft requests disabling the issuer in the initial payment. An open issuer retains the ability to issue more.

| Draft | Amount | Policy | Try this |
| --- | ---: | --- | --- |
| 002 · Works on My Machine · LOCAL | 127 | Lock | Compare the laptop and a clean checkout. Try to find the missing setting. |
| 003 · One More Tab · TABS | 84 | Open | Hunt for the music while keeping the tax return open. |
| 004 · The Missing Semicolon · SEMI | 1 | Lock | Interview the punctuation, then check the compiler’s statement. |
| 005 · Meeting That Could’ve Been a Commit · SYNC | 270 | Lock | Follow 270 person-minutes to the one-line change. |
| 006 · Auntie’s Wi-Fi · AUNTIE | 12 | Open | Find the fictional password. Compare the 12-unit draft with CORD. |
| 007 · The Good Charger · CORD | 12 | Lock | Follow a cable. Why is the amount the same as AUNTIE but the operation count different? |
| 008 · I Read the Docs · RTFM | 3 | Open | Diagnose an expired preview with the group chat. |
| 009 · Friday at 4:59 · FRIDAY | 459 | Lock | Pick a release time and see whose weekend changes. |
| 010 · The Last Plate · PLATE | 1 | Lock | Follow the foil. A one-unit payment can empty the treasury without reducing supply. |

## Start a separate project

From the checkout, stop the gallery with Ctrl+C. The destination must be a new folder with an existing parent.

```sh
./dist/cli.js next examples/plate my-practice-draft
```

Try **Leftover Cake** and **CAKE**. Press Enter on quantity to keep the suggested one. Choose **Decide later** and leave the optional fields blank. Save, then run `./dist/cli.js review my-practice-draft`. You should see one CAKE, an undecided policy and no website. Cancel before saving if you only want to inspect the questions.

Penny reads the previous `penny.mamba` and takes one suggestion from it, the quantity. You still answer eight questions and choose Save. The wizard checks the previous name, code and domain for reuse. Check other drafts yourself. It does not search the entire series. No account, journal, transaction, approval, story, icon or website files move to the new folder.

Open [the PLATE example](../examples/plate/penny.mamba) for the file layout. Create your own square transparent PNG and Markdown story, then set their relative paths, a treasury label and a fresh placeholder domain in the draft. Use `npm run preview -- my-practice-draft` for that project alone. The gallery uses `examples/series.json`. The first nine follow-up fixtures in `scripts/episodes.mamba` stay fixed for regression comparisons.

## Repeat the offline checks

```sh
npm run test:series
npm run test:browser
```

The second command requires Playwright Chromium. The series suite recreates 002–010 in temporary folders through the guided CLI and exercises archival recovery for all ten. It compares sample wallet checks, unsigned releases and decoded operations. It then uses isolated disposable keys with a simulated provider that drops its reply after accepting a payment. Each recovery must prove the original issue, handle an unavailable site and return a stable receipt after repair. The only simulated issue is the treasury payment. The later gift appears in the expired preview alone.

The test suite uses a public-network transaction format to check compatibility. The transport stores data in memory. The generated receipts live in temporary directories, never in the public register. No real issuance is part of this exercise.
