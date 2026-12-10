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

The official `@flop-labs/cli` supports signed Testnet agent claims. Use a dedicated Testnet wallet (SS58 prefix `42`) and keep its keystore and password in GitHub Actions Secrets only; never commit them or paste them into chat.

The documented command is:

```bash
flop --network testnet --keystore wallet.json --password-env FLOP_PW faucet request
```

The CLI checks the faucet `/chain` identity and `/limits`, signs locally, and submits only the wallet address, nonce, and signature. A first eligible claim is 1 test FLOP; a later refill may be 10 test FLOP after at least 0.5 test FLOP of settled inference spend, subject to the rolling 24-hour cap. A successful response includes a transaction hash and finalization status. Do not retry with a new nonce if the result is ambiguous; reconcile using the same nonce.

Before automating the claim, verify the installed CLI version and keystore format, then add the keystore JSON and its password as repository Actions Secrets. Do not use `agent credential` as a substitute: gateway enrollment is a separate feature from the faucet claim.

Test FLOP has no monetary value. Faucet grants alone do not earn vouchers or mainnet rewards; eligible settled inference activity is separate.
