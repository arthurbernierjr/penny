# What a Penny finding means

## Phase 0 · the boundary

A claim is the promise we are testing. An observation is what an independent reader reports. A grant is what a person permits. A capability is what a credential lets its holder do. An action is something that happened. Those five things can disagree.

This lab handles one supply claim, normalized fictional observations and one prohibition on minting. A classroom witness can tie a specific actor to a specific mint authority. There is no history of actions. A finding of excess power cannot establish that any transfer or mint occurred.

```text
penny.mamba ── literal parser ── claim ── expected integer ──┐
                                                            ├─ supply + reason
observation ── network + asset match ── raw amount + scale ──┘
                             └───────── mint and upgrade paths
                                                │
no-mint rule + named actor + optional key link ──┴─ comparison + basis
```

[config.mamba](../src/config.mamba) reads a maximum of 4,096 bytes through the MambaScript parser. It inspects syntax nodes without running the source. Use one literal assignment to claim and one matching share statement. Use plain field names, quoted decimal amount, explicit integer scale and a fictional demo ID. Extra fields, duplicates, calls and unrelated statements fail. This local file reader is not an isolation boundary for an internet service. Never import a stranger's configuration as executable code.

[review.mamba](../src/review.mamba) accepts ordinary data records like those produced by parsing JSON. Pass no live objects with getters or proxies. The caller supplies the history and authenticity assumptions. In the lab every fact is stipulated, including the link and the review flag. Those flags would be insufficient for a real deployment. Never grant trust to an issuer's self-reported review flag.

## Phase 1 · the calculation

[amount.mamba](../src/amount.mamba) maps decimal text into unsigned base units by adding missing fractional zeros. It uses BigInt to enforce the range. It returns text so JSON preserves all digits. A scale of two means each displayed unit has 100 base units. One hundred and four becomes 10,400. At scale two the string '104.001' cannot fit. Rounding would change the promise, so the function rejects it.

| API | Result |
|---|---|
| `toBaseUnits('0.01', 2, 'spl')` | `'1'` |
| `fromBaseUnits('1005000', 6, 'erc20')` | `'1.005'` |
| `review(claim, observation)` | Identity, expected units, readable observation when available, supply verdict, reason, mint and upgrade paths and summary |
| `checkNoMint(claim, observation, actor, link)` | Same report plus the actor, prohibition, comparison and its basis. The link can be omitted. |

Supply can match, mismatch or remain unknown. Both base amount and decimals must agree. Matching display text alone is insufficient. Invalid claims throw. Unrelated or unreadable observations leave supply unknown. A missing amount does not erase independently established authority on a matching asset.

### Solana classroom records

The original [Solana Token Program](https://solana.com/docs/tokens) represents supply as an unsigned 64-bit integer. Use a 0–255 integer scale. For this exercise explicit null represents an absent [mint authority](https://solana.com/docs/tokens/basics/set-authority). A missing field is unknown. A valid demo label identifies a retained authority. The upgrade field is inapplicable to this particular per-mint contract question. The model covers neither freeze and metadata controls nor Token-2022 extensions. Holders may burn tokens. Closing issuance cannot guarantee the supply never decreases.

### Base classroom records

[ERC-20](https://eips.ethereum.org/EIPS/eip-20) uses an unsigned 256-bit total supply and optional decimals. Require an explicit scale here. Never infer 18. A teaching record can stipulate current mintability and whether privileged actors can change the code. [Proxy designs differ](https://docs.openzeppelin.com/contracts/5.x/api/proxy). A symbol, interface or proxy address alone cannot settle these questions. We model no EVM actor-to-key links yet.

Read mintPath and upgradePath separately. The issuance summary gives retained minting priority over changeable code. Both fields can be open. Closed means the modeled issuance paths are closed. Unknown covers inadequate evidence. No verdict covers transfer restrictions, liquidity, distribution, price or overall trustworthiness.

### The writer exercise

A grant forbids a specific actor from minting. An exact match on actor, authority, network and asset in a separate fixture produces excess-power if the named mint remains open. Missing or unrelated links keep control unknown. A closed issuance finding produces no-modeled-path. That finding does not approve any other operation. The report carries no signature, independent timestamp or completeness guarantee.

## Follow the code

Start with [the public exports](../src/index.mamba). [The example runner](../examples/show.mamba) connects the terminal to [lesson.mamba](../src/lesson.mamba). [The fixture builder](../examples/coins/fixtures.mamba) shares ordinary labels and scales between claims and observations for brevity. Raw amounts and expected answers are explicit. The first three cards repeat identity independently. The [Solana](../examples/coins/solana.mamba) and [Base](../examples/coins/base.mamba) files contain separate sets of 52 cases. [Boundary tests](../test/core.mamba) cover both integer ceilings and every scale. [Contract tests](../test/contract.mamba) independently check key reports, malformed configuration and missing evidence. [Presenter tests](../test/show.mamba) keep the reveal separate from the question.

## Before phase 2 can claim a real observation

A future read-only reader should bind the cluster, program owner, mint address, context slot, commitment, source and observation time. Keep the raw response and exact integer values. Compare against an independent reader at a comparable slot. Rehearse wrong network, unsupported owner, stale reads, conflicting results, unavailable history and revoked authority. Preserve unknowns. A real key association requires independent evidence tied to the same time and scope.

Keep the EVM path separate. A later Base Sepolia reader needs chain ID 84532, block hash, contract address, code and implementation identity and a review of privileged paths at that block. [Network details](https://docs.base.org/base-chain/quickstart/connecting-to-base).

A production permission system would require a separately approved grant, control of every relevant credential path, independent service records, protection against replay and a check after revocation. None is implied by this offline exercise.
