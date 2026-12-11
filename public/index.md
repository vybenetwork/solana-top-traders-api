# Solana Top Traders API

> Discover top Solana traders by token mint or wallet with Vybe Solana API leaderboards, realized PnL, trade context, holder snapshots and exportable rankings.

This is a free demo that showcases the Vybe trader endpoints. Open it in the browser to test and demo them. Nothing to install. The linked docs pages are the Markdown versions.

## What this demo shows
Look up a mint for its top PnL traders, or a wallet for its rank among top traders and its own profit and loss. Realized PnL, volume, and trade count follow the window you pick, on every row. Windows in the tables are 1d, 7d, and 30d.

- Mint leaderboard: wallets ranked by realized PnL on the mint you enter.
- Wallet rank: where that wallet sits on the top-trader list for the window.
- Realized PnL: realized and unrealized PnL, volume, and trade count.
- Wallet detail: per-wallet profit and loss when the lookup is a wallet address.

## Endpoints this demo calls
- Top Traders API: `GET /v4/wallets/top-traders`
- Historical Trades API: `GET /v4/trades`
- Token Details API: `GET /v4/tokens/{mintAddress}`
- Top Token Holders API: `GET /v4/tokens/{mintAddress}/top-holders`
- Labeled Programs API: `GET /v4/programs/labeled-program-accounts`

The demo page is free to use. Top Traders is on the Free plan, the lowest tier. A free API key starts the first calls. Paid plans raise the rate limit.

## Demo
- [Solana Top Traders API](https://solana-top-traders-api.vybenetwork.com/): Free browser demo of the trader endpoints. Look up a mint or a wallet for 1d, 7d, or 30d.

## Docs
- [Top Traders & PnL Guide](https://docs.vybenetwork.com/docs/top-traders-pnl.md)
- [Top Traders API](https://docs.vybenetwork.com/reference/get_top_traders_v4.md)
- [Historical Trades API](https://docs.vybenetwork.com/reference/get_trade_data_program_v4.md)
- [Token Details API](https://docs.vybenetwork.com/reference/get_token_details_v4.md)
- [Top Token Holders API](https://docs.vybenetwork.com/reference/get_top_holders_v4.md)
- [Labeled Programs API](https://docs.vybenetwork.com/reference/get_known_program_accounts_v4.md)

Source: https://solana-top-traders-api.vybenetwork.com/index.md
This file is the markdown version of the demo homepage.
