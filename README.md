# APEX Studio

Public charting app with a Thai interface, custom drawing tools, live market OHLC, color controls, email login, local backups, and per-user Supabase sync.

## Site deployment

GitHub Actions deploys the root folder to GitHub Pages on each push to `main`. In repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.

## Supabase

The app connects to the APEX Studio Supabase project using its browser-safe publishable key. Workspace rows are protected by Row Level Security and each signed-in user can read/write only their own row. Email confirmation and password reset need the published site URL allowed in Supabase Auth URL Configuration.

## Real market data

- **BTCUSDT:** Binance OHLC candles; the app refreshes the recent candle history every few seconds.
- **GC=F:** real Gold Futures OHLC from Yahoo Finance (delayed). This is futures data, not XAU/USD spot.
- **^NDX:** real Nasdaq 100 index OHLC from Yahoo Finance (delayed); it is not a US100 CFD or futures contract.
- **4h candles** for Yahoo instruments are aggregated from real 60-minute bars.
- If an OHLC feed is unavailable, the chart shows no candles and retries. It does not generate substitute prices. Yahoo’s browser feed uses the public `proxy.cors.dev` GET proxy and may be delayed, rate-limited, or unavailable.

Chart background, bullish/bearish candle colors, and grid color are customizable and stored with the workspace. The menus and tool panels use a Liquid Glass treatment. Select a drawing and use **Aa** to add or edit its label, font size, label position, font color, object color, and line width. JSON backups remain available for manual recovery.

## Google account picker

The sign-in screen includes a Google account picker. To use it, configure a Google OAuth client in Google Cloud and add its client ID and secret in Supabase Authentication → Sign In / Providers → Google. Set the authorized redirect URI to the Supabase Auth callback shown in that provider panel. The app requests Google’s account chooser (`prompt=select_account`). Email/password remains available, with browser email autocomplete and a recent-email dropdown on that device.
