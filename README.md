# CryptoTruck

A browser-based dashboard for manually tracking cryptocurrency holdings and viewing market prices. CryptoTruck is a read-only prototype: it does not connect to wallets, sign transactions, or move funds.

## What it does

- Track manually entered holdings and estimate their USD value using CoinGecko market data.
- Save portfolio entries and tracked public addresses in this browser.
- Look up TON balances and recent transactions through the public TON Center API.
- Show in-app price-change and wallet notifications.

The other chain options are labels for organizing addresses; balance lookups are currently implemented only for TON. Webhook URLs can be saved locally, but webhook delivery and external integrations are not implemented. Price alerts appear only inside the app; they are not push notifications.

## Run locally

The app is a single static HTML file and has no build step. From the repository directory, run:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. An internet connection is needed for the hosted React/Babel scripts and market/TON data APIs.

## Privacy and safety

- Never enter a seed phrase, private key, password, or signing secret. The app has no wallet connection or transaction-signing feature.
- Holdings, tracked addresses, and webhook URL settings are stored in this browser's `localStorage`; they are not synced to an account. Clearing browser storage removes them.
- Market-price requests go to CoinGecko. TON address lookups are sent to TON Center, which may observe those public addresses and your request metadata.
- Use only public addresses you are comfortable querying. Public blockchains can reveal balances and activity.
- Prices and portfolio values are estimates for informational use only, not financial advice.

## Limitations

This is a client-side prototype with no backend, automated tests, or production reliability guarantees. Public API availability and rate limits may affect displayed data.
