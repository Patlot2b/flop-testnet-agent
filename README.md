# FLOP Testnet Agent

A GitHub Actions starter for safely checking FLOP Testnet before wallet operations.

## Network identity

- Chain ID: `flop_testnet`
- WebSocket RPC: `wss://testnet.flop.network/`
- HTTP JSON-RPC: `https://testnet.flop.network/`
- Expected genesis: `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`
- SS58 prefix: `42`

## Run

Open **Actions → FLOP Testnet network check → Run workflow**.

This first workflow is read-only. It verifies block zero against the published genesis hash. It does not request funds, sign transactions, or expose private keys.

## Wallet security

Keep this repository private before adding operational configuration. Never commit a wallet JSON keystore, seed phrase, private key, or `.env` file. Use a dedicated testnet wallet only. Test FLOP has no monetary value and the network may reset.

## Next step

After network verification, add the official FLOP CLI/SDK flow for signed faucet claims and miner sessions, with credentials stored only in GitHub Actions Secrets.
