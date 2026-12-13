# Indagoris Intelligence · ETH-001

**Review copy · Publication NO-GO**

A validly signed Ethereum transaction transferred **1.78268929 ETH** on 8 December 2026 at 15:29:59 UTC, worth about **USD 2,521.60** at the Coinbase Exchange minute close. The next day, a **1.777 ETH** NEAR Intents 1Click deposit yielded **2,659.972350 USDC** on Ethereum. An intermediary passed **2,659.870000 USDC** to address F. That receipt is **CONFIRMED**. F’s attribution to Bitget is **SUPPORTED** by a dated, pre-event address list. Customer crediting and any amount recoverable are **UNRESOLVED**.

## Fund flow

![Flow from Ethereum through NEAR Intents and back to Ethereum as USDC](assets/fund-flow.svg)

| Record | UTC | Event |
|---|---|---|
| [TX-01](https://eth.blockscout.com/tx/0x0c873e402a88661ab7a630fab18dd6ee41a6de53894737984898dfdac9cc4a22) | 8 Dec 15:29:59 | Initial ETH transfer from A to B |
| [TX-02](https://eth.blockscout.com/tx/0xa63c6320ee238b8e150c485db9cf3a5d11115f1a5a5f9bae20d1f8788eb80531) | 9 Dec 17:05:11 | B deposits 1.777 ETH at the 1Click address C |
| [TX-05](https://eth.blockscout.com/tx/0x3ba29aa21c4a45b2cbc7671d63bb81a5cb4e02f0177179af61a51f6136d7b1c9) | 9 Dec 17:06:59 | USDC settles back to B on Ethereum |
| [TX-06](https://eth.blockscout.com/tx/0x7e0b07396243b34f9be90e55305b681d8047cc7d26e93fea863ee3c597c30cb2) | 9 Dec 18:33:23 | B sends 2,659.870000 USDC to D |
| [TX-07](https://eth.blockscout.com/tx/0xf4e1bf6ac4730c9dbffce0cd974bc6bfced31a3e220d41b20ffadf9cf3f04ba7) | 9 Dec 18:38:11 | D forwards the same USDC amount to F |

The Ethereum checkpoint is [block 26,622,664](https://eth.blockscout.com/block/26622664), **13 December 2026 at 16:54:47 UTC**. At B, **0.102350 USDC** remained from the order payout. D held zero USDC. At F, commingling means anywhere from zero to **2,659.870000 USDC** from the confirmed receipt could remain. This interval does not assign a customer credit or any particular later withdrawal. The separated ETH remainder reached F within the bounds detailed in the report.

| Address | Ethereum explorer |
|---|---|
| A | [0x947b331fbca471d51b02bee8a8953386996e1fe4](https://eth.blockscout.com/address/0x947b331fbca471d51b02bee8a8953386996e1fe4) |
| B | [0x4027b978684c278eb3ae1ae491ed4e1523764a90](https://eth.blockscout.com/address/0x4027b978684c278eb3ae1ae491ed4e1523764a90) |
| C | [0x1dAE126B9571b5ABaE8CA3d82DCdde8Fc82050E4](https://eth.blockscout.com/address/0x1dAE126B9571b5ABaE8CA3d82DCdde8Fc82050E4) |
| D | [0x374B20Fb8bE4806b1d3144AF3F9d9b056c15c1D9](https://eth.blockscout.com/address/0x374B20Fb8bE4806b1d3144AF3F9d9b056c15c1D9) |
| E | [0x2CfF890f0378a11913B6129B2E97417a2c302680](https://eth.blockscout.com/address/0x2CfF890f0378a11913B6129B2E97417a2c302680) |
| F | [0xED9Ab5BC05A0152B9dC2f7902e8369Af7bC18771](https://eth.blockscout.com/address/0xED9Ab5BC05A0152B9dC2f7902e8369Af7bC18771) |
| USDC | [0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48](https://eth.blockscout.com/address/0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48) |

## Reporting

Start with [Bitget’s customer guidance](https://www.bitget.com/asia/support/articles/12560603821285). Bitget recommends reporting suspected scams to local law enforcement. Include TX-01, TX-07, the relevant addresses, the report, supporting records and a police reference if available. Bitget provides a [law-enforcement request guide](https://www.bitget.com/support/articles/12560603800342) and a [global authorized-agency portal](https://app.kodexglobal.com/bitget/signup). The portal requires agency registration. Bitget’s customer guidance describes cooperation following an official request from authorities. An exchange-side hold, account credit and recovery depend on records and processes outside the chain trace.

## Downloads

- [Investigation report](reports/ETH-001_report.pdf)
- [Curated external evidence](evidence/ETH-001_external_evidence.zip)
- [SHA-256 checksums](evidence/checksums.sha256)
- [Transaction register](data/transactions.csv), [address register](data/addresses.csv), [claims](data/claims.csv) and [sources](data/sources.csv)
- [Disclosures](disclosures.md)

A valid signature establishes cryptographic authorization for the submitted envelope. Knowing consent, how the signature was obtained, the allegation of fraud, and identities behind addresses remain unresolved.
