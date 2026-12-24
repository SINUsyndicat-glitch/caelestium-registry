# Caelestium Network Registry (`chainId: 21321`)

Open-source reference registry for **Caelestium Mainnet** (`CAEL`), including RPC/explorer metadata, core DEX contracts, and token bridge details.

## Network Configuration
- **Network Name:** Caelestium Mainnet
- **Chain ID:** `21321` (`0x5349`)
- **Native Currency:** `CAEL` (18 decimals)
- **RPC URL:** `https://rpc.caelestium.homes`
- **Explorer URL:** `https://explorer.caelestium.homes`
- **DEX URL:** `https://dex.caelestium.homes`
- **Portal URL:** `https://officiel.caelestium.homes`
- **Registry JSON:** `registry.json`

## Core Contracts
| Contract | Address |
| :--- | :--- |
| **WCAEL** | `0xB4350ADd3Bf866b717207f4770A1d8ADd307ff66` |
| **CaelFactory** | `0x28440DC34fEd2fa93BF7f4d818a33F791f59cFE8` |
| **CaelRouter** | `0xaCDcF6Ee784510cC362A4d13bD73f55Ba9e7E6c9` |
| **CaelOracle** | `0xbd6915EbfBE938C4420aFf0464703aDb04fdA2b2` |

## Tokens & Bridge Reference
- **Bridged Tether USD (`USDT`)**
  - Token Address: `0xbDf3024B7696e2c82F755FB854a7e78A762ac08D`
  - WCAEL Pair: `0x53946c8DF5EBa2EbCf50F563e11F27F73529EB74`
  - Origin Chain: BNB Smart Chain (`chainId: 56`)
  - Vault Address: `0xCe1d8aFF59773CF16aDa3032d86E965a6C9D0FeB`
  - Underlying Token: `0x55d398326f99059fF775485246999027B3197955`
- **Cael USDC (`USDC`)**
  - Token Address: `0xc21bA5ADa81F539f592bbcDD83B776a8B6a38E33`
  - Note: No `WCAEL` pair address is listed in `registry.json` yet.

## Notes for Reviewers & Integrations
- Chain-level registration is tracked separately in standard `eip155-21321.json` submissions (such as `DefiLlama/chainlist` PR #3538).
- This repository serves as a transparency reference and does not replace source-code verification, liquidity proofs, or independent security audits required by exchanges.
