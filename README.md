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

Run **Actions → FLOP Testnet faucet claim → Run workflow** to submit a signed Testnet faucet request. The workflow uses Node.js 22 and `@flop-labs/cli@0.11.0`, signing locally with the `FLOP_PRIVATE_KEY` repository Actions Secret. Add that secret under **Settings → Secrets and variables → Actions → New repository secret**.

Use a dedicated Testnet wallet (SS58 prefix `42`). Never commit or paste the private key, seed phrase, or password into chat or logs. The workflow checks that the secret exists without printing it, serializes claims to prevent concurrent runs, and makes bounded retries only for an explicit `faucet_busy` refusal. It waits for the supplied retry delay and advances the nonce for that refusal. Other errors stop the workflow. If a response is lost or times out ambiguously, reconcile the original claim with its same nonce; do not blindly create another claim.

A first eligible claim is 1 test FLOP. A later 10 FLOP refill requires the previous grant to have paid an independent miner for inference, and claims are limited to 10 FLOP per wallet per rolling 24 hours. Faucet availability and eligibility are checked by the CLI; a request may be refused with a reason and retry guidance.

Test FLOP has no monetary value. Faucet grants alone do not earn vouchers or mainnet rewards; eligible settled inference activity is separate. Do not use `agent credential` as a substitute: gateway enrollment is a separate feature from the faucet claim.
