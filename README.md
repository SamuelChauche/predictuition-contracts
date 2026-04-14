# predictuition-contracts

Smart contracts for [Predictuition](https://github.com/SamuelChauche/predictuition) — a trustless prediction market on Intuition Protocol onchain metrics.

## What this repo contains

- **`src/PredictionMarket.sol`** — current v1 parimutuel implementation (working baseline)
- **`src/interfaces/IMultiVault.sol`** — minimal read-only interface to the Intuition MultiVault
- **`test/`** — 36 unit tests + 5 fork tests against the real testnet MultiVault
- **`script/Deploy.s.sol`** — env-driven deploy script (no hardcoded addresses)
- **`doc.md`** — full design spec for the v2 CPMM rewrite (next milestone)
- **`doc-multisig.md`** — multisig ownership strategy for Intuition L3

The frontend (React + Vite) lives in a separate repo: [predictuition](https://github.com/SamuelChauche/predictuition).

## Tech stack

- Solidity 0.8.24, EVM target `cancun`
- [Foundry](https://github.com/foundry-rs/foundry) toolchain
- [OpenZeppelin Contracts v5.6.1](https://github.com/OpenZeppelin/openzeppelin-contracts) (submodule)
- [forge-std v1.15.0](https://github.com/foundry-rs/forge-std) (submodule)
- Target chain: [Intuition L3](https://docs.intuition.systems) (mainnet 1155, testnet 13579)

## Quick start

```bash
# Clone with submodules
git clone --recursive git@github.com:SamuelChauche/predictuition-contracts.git
cd predictuition-contracts

# Build
forge build

# Run unit tests
forge test --no-match-contract Fork

# Run fork tests (requires env vars from .env.example)
cp .env.example .env
# edit .env with real testnet values
source .env
forge test --match-contract Fork --fork-url $INTUITION_TESTNET_RPC
```

## Deployment

All addresses are injected via env at deploy time — no hardcoded defaults. See `.env.example` for the full list of required variables.

```bash
# Testnet
source .env.testnet
forge script script/Deploy.s.sol \
    --rpc-url intuition_testnet \
    --account pm-deployer \
    --broadcast

# Mainnet (after Safe deployment, see doc-multisig.md)
source .env.mainnet
forge script script/Deploy.s.sol \
    --rpc-url intuition_mainnet \
    --account pm-deployer \
    --broadcast
```

Private keys are managed via Foundry's encrypted keystore (`cast wallet import`), never via env vars.

## Design docs

- **`doc.md`** — current canonical spec. The v2 design is a CPMM with continuous price discovery, TWAP resolution, permissionless LP shares, and defense-in-depth security. Read this before contributing.
- **`doc-multisig.md`** — strategy for the owner role (Gnosis Safe deployment on Intuition L3, signing ceremony without `app.safe.global`).

## Status

- **v1 parimutuel** — implemented, 36 unit tests + 5 fork tests passing. Working but considered a temporary baseline.
- **v2 CPMM** — specced in `doc.md`, **not yet implemented**. Next milestone.
- **Audit** — not yet scheduled. Target: external audit (Spearbit / Cantina / Trail of Bits) before mainnet deploy.

## License

MIT
