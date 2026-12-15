# XION Contracts

Smart contract implementations for XION blockchain.

## Contract Registry Notice

**The XION deployed contracts registry has been moved to a dedicated repository:**

🔗 **[burnt-labs/deployed-contract-listings](https://github.com/burnt-labs/deployed-contract-listings)**

The new repository provides:
- Complete registry of all deployed XION contracts (mainnet and testnet)
- Interactive web interface at [https://burnt-labs.github.io/deployed-contract-listings/](https://burnt-labs.github.io/deployed-contract-listings/)
- Contract verification utilities
- Automated GitHub Pages deployment

Please update your bookmarks and references to use the new location.

## About This Repository

This repository contains the source code for smart contracts that can be deployed on XION, including:

### Contracts

- **Asset**: Asset contract with pluggable extensions
- **Marketplace**: NFT marketplace contract
- **User Map**: User mapping functionality

The one-way swap contract (USDC.noble -> VERONA) now lives in
[burnt-labs/verona-swap-contract](https://github.com/burnt-labs/verona-swap-contract).

### Moved Contracts

The core protocol contracts now live in their own repositories, each with its
subdirectory history preserved:

- **Account** → [burnt-labs/account-contract](https://github.com/burnt-labs/account-contract)
- **Treasury** → [burnt-labs/treasury-contract](https://github.com/burnt-labs/treasury-contract)

### Compiling

To compile the contracts, use the CosmWasm optimizer:

```bash
docker run --rm -v "$(pwd)":/code \
  --mount type=volume,source="$(basename "$(pwd)")_cache",target=/target \
  --mount type=volume,source=registry_cache,target=/usr/local/cargo/registry \
  cosmwasm/optimizer:0.17.0
```

## Development

For contract development and deployment information, please refer to the individual contract directories.
