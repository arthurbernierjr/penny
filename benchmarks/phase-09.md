# Phase 9 · Emotional Support Potatoes

**December 18, 2026 · Local tooling verified. Mainnet on hold.** The real project retains its placeholder domain. No mainnet funds were used, no public transaction was submitted, no site was uploaded and the series register remains at zero.

## End-of-phase performance

Linux x64, Node 24.13.0. The updated benchmark harness loaded the saved, optimized Phase 8 build and Phase 9 in the same process. Each number is the median throughput over nine warmed batches. The variable release workloads use 48 different inputs. These are local operations per second, excluding provider latency and wallet interaction.

| Workload | Phase 8 | Phase 9 | Change |
| --- | ---: | ---: | ---: |
| Full consequence preview | 6,872 | 6,964 | +1.34% |
| Full release verification | 6,744 | 6,523 | −3.28% |
| Varied consequence preview | 6,037 | 6,228 | +3.16% |
| Varied release verification | 5,670 | 5,960 | +5.11% |
| Single payment with hash | 23,305 | 23,878 | +2.46% |
| Varied plans | 22,846 | 22,930 | +0.37% |
| Amount round trips | 9,730,147 | 9,789,650 | +0.61% |
| Varied amounts | 8,108,375 | 7,990,230 | −1.46% |

Fixed release verification and varied amount conversion lost ground in this run. The corresponding varied release and fixed amount results went the other way. The underlying rehearsal and amount modules did not change. Keep both cases in the next comparison. One run cannot establish a persistent regression.

The direct Stellar SDK single payment measured 22,665/s. Penny was 5.35% ahead on that workload. The new issuer signature and exact public envelope check reached 922/s using an expired envelope and a disposable key. Independent public construction and readback reached 14,176/s. Kofu rendered 16,455 pages/s. A complete export with image and metadata reached 16/s. Evidence replay reached 3,349/s.

## What passed

- Strict MambaScript build and compilation of scripts, examples, tests and benchmarks.
- 84 acceptance tests, 96 current tests and four browser tests. Acceptance is a subset. The browser covered widths of 320, 390, 768, 820 and 1,440 pixels.
- 100% measured line, branch and function coverage across all 36 compiled Penny modules. The legacy suites separately passed 106 and 121 tests and their coverage gate.
- Isolated offline installation of the private tarball and CLI/SDK checks. The package contained 100 files and measured 603,310 bytes.
- Live read-only testnet verification at ledger 6,324,386. Outstanding supply was 104 SPUD. The treasury held 103, the guest held one and further issuance was blocked. Hosted metadata and wallet artwork matched.

## Limits of the evidence

Mainnet-format tests used unfunded disposable keys and simulated readers, transport and hosting. The dropped-response test accepted one simulated payment, then verified the original transaction, repaired a bad image, rechecked the published bytes and recovered the same record. Replaying a project never increased its series count. No actual issuer wallet or production RPC endpoint was qualified.

The [operator guide](../docs/mainnet.md) covers the remaining owner decisions. The [SDK reference](../docs/sdk.md#opening-a-public-issue) describes the trust boundary and the recovery contract.
