# NTR token contract

FunC source code for the NyteriaTON (NTR) jetton on TON.

Standard [TEP-74](https://github.com/ton-blockchain/TEPs/blob/master/text/0074-jettons-standard.md) implementation, no modifications.

## Contract

| | |
|---|---|
| Address | `EQDq-5duCCE7Txjka0t6mGR8VYFi5BYSP_q6KyGE9g0r8Q1I` |
| Supply | 1,000,000,000 NTR |
| Decimals | 9 |
| Verified | [verifier.ton.org](https://verifier.ton.org/EQDq-5duCCE7Txjka0t6mGR8VYFi5BYSP_q6KyGE9g0r8Q1I) |

[TonViewer](https://tonviewer.com/EQDq-5duCCE7Txjka0t6mGR8VYFi5BYSP_q6KyGE9g0r8Q1I) · [Tonscan](https://tonscan.org/address/EQDq-5duCCE7Txjka0t6mGR8VYFi5BYSP_q6KyGE9g0r8Q1I)

## Tokenomics

| Allocation | NTR | % |
|---|---|---|
| Founder | 200,000,000 | 20 |
| Staking pool | 400,000,000 | 40 |
| Team & dev | 150,000,000 | 15 |
| Liquidity | 100,000,000 | 10 |
| Reserve | 150,000,000 | 15 |

## Files

```
contracts/
  jetton-minter.fc          -- minter (master)
  jetton-wallet.fc          -- wallet
  imports/
    op-codes.fc             -- opcodes
    params.fc               -- workchain params
    jetton-utils.fc         -- address calc helpers
```

Based on [ton-blockchain/token-contract](https://github.com/ton-blockchain/token-contract).

## Build

```
func -o output.fif -SPA jetton-minter.fc imports/stdlib.fc jetton-utils.fc params.fc op-codes.fc
```

Compiler: func 0.4.1

## Metadata

```
https://app.nyteria.com/metadata/ntr.json
```

## Links

- [nyteria.com](https://nyteria.com)
- [app.nyteria.com](https://app.nyteria.com)

## License

MIT
