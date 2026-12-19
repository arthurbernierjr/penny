# Your first Penny rehearsal

Goat Cafe wants 104 Emotional Support Potatoes. Your job is to answer three questions. Can the cafe receive them? Can the issuer make potato 105? What would you do if the website failed just after the payment?

If you installed Penny from npm, begin with the [installed CLI exercise](install.md). The local preview servers in this longer workshop require the source checkout.

Use the Penny source checkout with Node 24 or newer. The links in this guide open hosted copies of the exercises. To see your own changes, use the address printed by each preview command. Leave `spud.example` in place. You can complete the entire exercise without a wallet, XLM, a domain or a Stellar provider. Installing dependencies may require internet access. Everything below that step works locally.

## 1. Inspect the order

Start from the directory where you keep projects. Skip the first two lines if you are already in the Penny checkout.

```sh
git clone https://github.com/arthurbernierjr/penny.git
cd penny
npm ci --ignore-scripts
npm run build
./dist/cli.js review examples/spud
```

You should see **104 SPUD**, **Goat Cafe treasury** and **OFFLINE / UNSIGNED / EXPIRED**. Open [penny.mamba](../examples/spud/penny.mamba) beside the output. The file describes the proposed issue. The long hash identifies the prepared transaction. Nothing has been paid.

## 2. Can the cafe receive the potatoes?

```sh
./dist/cli.js wallets examples/spud --sample
./dist/cli.js wallets examples/spud --prepared
```

A trustline tells Stellar which issuer’s SPUD the cafe agrees to hold and how much it can accept. These two commands compare fictional versions of the same wallet.

| Look for | Before the trustline | With the trustline |
| --- | --- | --- |
| Treasury | Needs a trustline | Room for 104 SPUD |
| Extra reserve needed | 0.5 XLM | 0 XLM |
| Estimated fees | 0.00004 XLM | 0.00003 XLM |

Where did the half XLM go? Look at **Reserved** on the distributor row. It rose from 1 to 1.5 XLM. The second wallet has already set that amount aside. The example also has one fewer operation to pay for.

## 3. Follow the payment

```sh
./dist/cli.js consequences examples/spud --sample
```

Find **Issue to the treasury**. The proposed transaction pays 104 SPUD and disables the issuer’s master key together. The later gift of one SPUD has its own hash and requires a separate decision. If both happened, the cafe would hold 103 and the guest would hold one.

Can anyone make potato 105? Look for **FIXED SUPPLY UNVERIFIED**. You’ve read a proposal. You still need evidence of what happened and who retains authority. If prompted, select **Close without approval**.

## 4. Practice a failed launch

```sh
./dist/cli.js qualify examples/spud
```

**PUBLIC LAUNCH ON HOLD** and exit code **3** are the expected result. Keep the example addresses and domain unchanged. Run the next command separately.

```sh
npm run preview:qualify
```

Open [Launch practice](http://127.0.0.1:4387/#recovery). If the port is busy, use `PORT=4388 npm run preview:qualify` with a free port and open the address printed by the terminal. Scroll to **Launch practice**.

Try **No reply**, **Site down**, then **Site fixed**. The first case calls for checking the original hash. In the second, the treasury has already received the issue. Repair only the website. In the third, keep the receipt. The command shown in the exercise is for a real journal. Leave it on screen. Press Ctrl+C in the terminal to stop the preview.

## 5. Prove the recovery works

```sh
node -r mambascript/register --test test/launch.mamba test/launch-ui.mamba
```

Expect every test to pass. The lost-reply test simulates a successful payment followed by a disconnected terminal. It checks that a bad image blocks publication, a corrected image passes, and recovery uses exactly one signature and one submission in the simulator.

**You’re done.** You can explain the receiving limit, why a preview cannot prove a cap and why a website outage should never trigger another payment. For more practice, [edit a draft](drafts.md) or [read the MambaScript SDK examples](sdk.md).
