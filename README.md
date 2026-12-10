# FLOP Testnet Agent

A GitHub Actions starter for safely checking FLOP Testnet before wallet operations.

## Network identity

- Chain ID: `flop_testnet`
- WebSocket RPC: `wss://testnet.flop.network/`
- HTTP JSON-RPC: `https://testnet.flop.network/`
- Expected genesis: `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`
- SS58 prefix: `42`

## Run

1. Open **Actions → FLOP Testnet network check → Run workflow** to verify block zero against the published genesis hash.
2. Open **Actions → FLOP Testnet faucet readiness → Run workflow** to inspect the faucet's `/chain`, `/health`, and `/limits` endpoints.

Both workflows are read-only. They do not request funds, sign transactions, or use wallet secrets.

## Wallet security

Keep this repository private before adding operational configuration. Never commit a wallet JSON keystore, seed phrase, private key, or `.env` file. Use a dedicated testnet wallet only. Test FLOP has no monetary value and the network may reset.

## Next step

Do not add a wallet or secrets while this repository is public. Change it to **Private** first. The signed Testnet faucet claim is deliberately not automated yet: verify the current official CLI/SDK support and faucet readiness before enabling any signing step. Never run `agent credential` blindly; current Testnet documentation/issues report that gateway wallet enrollment may be unavailable.
