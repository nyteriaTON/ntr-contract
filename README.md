# NyteriaTON (NTR) Jetton Smart Contract

NyteriaTON (NTR) is a Jetton token on the TON blockchain, built on the [TEP-74](https://github.com/ton-blockchain/TEPs/blob/master/text/0074-jettons-standard.md) standard.

## Contract Details

| Parameter | Value |
|---|---|
| **Token Name** | NyteriaTON |
| **Symbol** | NTR |
| **Total Supply** | 1,000,000,000 NTR |
| **Decimals** | 9 |
| **Standard** | TEP-74 (Jetton) |
| **Blockchain** | TON (The Open Network) |
| **Jetton Master** | `EQDq-5duCCE7Txjka0t6mGR8VYFi5BYSP_q6KyGE9g0r8Q1I` |

## View on Explorers

- [TonViewer](https://tonviewer.com/EQDq-5duCCE7Txjka0t6mGR8VYFi5BYSP_q6KyGE9g0r8Q1I)
- [Tonscan](https://tonscan.org/address/EQDq-5duCCE7Txjka0t6mGR8VYFi5BYSP_q6KyGE9g0r8Q1I)

## Tokenomics

| Allocation | Amount | Share |
|---|---|---|
| Founder | 200,000,000 NTR | 20% |
| Staking Pool | 400,000,000 NTR | 40% |
| Team & Development | 150,000,000 NTR | 15% |
| Liquidity | 100,000,000 NTR | 10% |
| Reserve | 150,000,000 NTR | 15% |
| **Total** | **1,000,000,000 NTR** | **100%** |

## Source Code

The contract is based on the official [TON Jetton standard implementation](https://github.com/ton-blockchain/token-contract) with no modifications.

### Contract Structure

```
contracts/
  jetton-minter.fc       # Jetton Master (Minter) contract
  jetton-wallet.fc       # Jetton Wallet contract
  imports/
    op-codes.fc          # Operation codes (TEP-74)
    params.fc            # Workchain parameters
    jetton-utils.fc      # Utility functions for wallet address calculation
```

### Compilation

The contract was compiled using the standard TON FunC compiler:

```
Jetton Minter: jetton-minter.fc + imports/op-codes.fc + imports/params.fc + imports/jetton-utils.fc
Jetton Wallet: jetton-wallet.fc + imports/op-codes.fc + imports/params.fc + imports/jetton-utils.fc
```

## Metadata

Token metadata is stored off-chain at:
```
https://app.nyteria.com/metadata/ntr.json
```

## Security

- The contract uses the unmodified, audited standard TON Jetton implementation
- No backdoors, hidden functions, or custom modifications
- Source code is fully open and verifiable
- Contract can be verified on [verifier.ton.org](https://verifier.ton.org)

## What is NyteriaTON?

NyteriaTON is a staking rewards token on the TON blockchain. Users stake TON and earn NTR tokens as rewards. The platform provides:

- Staking rewards in NTR
- Referral system
- Leaderboard
- Auto-payout system

## Links

- Website: [nyteria.com](https://nyteria.com)
- App: [app.nyteria.com](https://app.nyteria.com)
- Metadata: [ntr.json](https://app.nyteria.com/metadata/ntr.json)

## License

MIT License - see [LICENSE](LICENSE) for details.
