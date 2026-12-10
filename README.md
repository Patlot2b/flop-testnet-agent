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

## Signed Testnet faucet claim

The repository includes a manually triggered workflow at **Actions → FLOP Testnet faucet claim → Run workflow**. It uses the official `@flop-labs/cli@0.11.0`, Node.js 22, and an encrypted Polkadot JSON keystore. The CLI checks the faucet `/chain` identity and `/limits`, signs locally, and submits only the wallet address, nonce, and signature. Successful output includes a transaction hash and finalization status. If a response is ambiguous, reconcile with the same nonce; do not create a fresh claim.

Before running it, add these two repository Actions Secrets under **Settings → Secrets and variables → Actions → New repository secret**:

- `FLOP_KEYSTORE_JSON`: complete encrypted Polkadot JSON keystore file contents.
- `FLOP_KEY_PASSWORD`: password that decrypts that keystore.

Use a dedicated Testnet wallet (SS58 prefix `42`). Never commit the keystore, seed phrase, private key, or password, and never paste them into chat. The workflow validates the keystore structure, does not print wallet secrets, and deletes its temporary keystore file after the claim step. It is serialized to prevent concurrent claims.

A first eligible claim is 1 test FLOP. A later 10 FLOP refill requires the previous grant to have paid an independent miner for inference, and claims are limited to 10 FLOP per wallet per rolling 24 hours. Faucet availability and eligibility are checked by the CLI; a request may be refused with a reason and retry guidance.

Test FLOP has no monetary value. Faucet grants alone do not earn vouchers or mainnet rewards; eligible settled inference activity is separate. Do not use `agent credential` as a substitute: gateway enrollment is a separate feature from the faucet claim.
