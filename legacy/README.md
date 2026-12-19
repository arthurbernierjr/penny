# Penny · Who can make potato 105?

Someone promises there are exactly 104 Emotional Support Potatoes. You count them and get 104. The assistant who wrote the announcement was also handed the key to make another potato. Would you publish?

Penny is an offline MambaScript lab for comparing a claim, an observation and the power someone still holds. The first acceptance project is **104 Stupid Coins**. The original Solana Token Program and Base Sepolia ERC-20 lessons have separate fictional assets. No wallet, RPC, network credentials or funds are needed to play. Nothing is issued. The package is private.

## Try the first reveal

Use Node 24 and npm in the Penny directory. The first install downloads MambaScript 2.0.4, the only direct dependency. Everything afterward runs locally.

```sh
npm ci --ignore-scripts
npm run show -- 3 --question
npm run show -- 3
```

The first command after installation shows the evidence. Pause there. Two people in the room should each say who can create more potatoes and which record supports their answer. The second command reveals the result.

```text
Supply    match · exact-supply
Expected  10400 base units
Observed  10400 ÷ 10^2 = 104
Mint      open   Upgrade  not-applicable
Key       demo:chef
Writer    excess-power · matching-key-link
```

The supply is correct. The writer controls the mint key in this exercise, despite a rule forbidding minting. We have evidence of excess power. We have no evidence that coin 105 was created.

## Run a short class

| Episode | Ask before revealing |
|---|---|
| 1 and 2 | Two signs say 104. Why does the second jar actually contain a million? |
| 3 | How can the number be right and the permission be wrong? |
| 40 through 43 | Does silence about a key mean the key was revoked? Whose mint did you actually inspect? |
| 53 through 56 | Four contracts display a million. What can change in each one? |
| 100 | Both amounts display as one. What other part of the promise differs? |
| 103 | Can the contract issue more today and also change its rules tomorrow? |
| 104 | What can you conclude about the new potato from what you knew about the original? |

For the remix, change the quoted amount in [examples/penny.mamba](examples/penny.mamba) to `'24'` and run episode 1 again. The observation still contains 10,400 base units. Restore `'104'` before the full test run, which checks the original lesson file. Episode 2 has its own claim. [The acceptance suite](test/coins.mamba) applies the remix to both mints separately.

## Use the library

Run `npm run build` first. This example belongs in a MambaScript file in the project root.

```mamba
grab {readClaim,review,checkNoMint} from './dist'
grab {readFileSync} from 'node:fs'
claim = readClaim readFileSync('examples/penny.mamba','utf8')
facts =
  network: 'solana-devnet'
  asset: 'demo:emotional-support-potato-a'
  raw: '10400'
  decimals: 2
  program: 'spl-original'
  mintAuthority: 'demo:chef'

console.log review(claim,facts).supply
console.log checkNoMint(claim,facts,'demo:writer').comparison
```

Expect `match` and `unknown`. A key exists. Nothing here links the writer to that key. Compare with the separate testimony in [the presenter](src/lesson.mamba).

## Check the build

```sh
npm test
npm run acceptance
npm run coverage
npm run bench
```

The coverage gate checks lines, functions and branches in every compiled module from [src](src) at 100% with Node's test runner. The worked examples, test sources, benchmark driver and third-party compiler sit outside that denominator. The classroom tests render all 104 questions and answers. [The benchmark](benchmarks/offline.mamba) measures exact round trips, review throughput on each fixture family, the mixed series and parsing. It measures warmed local operations only.

Read [the verification contract](docs/contract.md) before adding a network adapter. The project cannot inspect a wallet, validate an arbitrary smart contract, sign, deploy, revoke a real credential, or enforce a rule. Never paste a key into a lesson file.
