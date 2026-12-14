# APEX Studio

Public charting app with Thai interface, drawing tools, multi-theme display, local backup, Supabase email login and per-user cloud workspace sync.

## Site deployment

GitHub Actions deploys the root folder to GitHub Pages on each push to `main`. In repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.

## Supabase

The app connects to the APEX Studio Supabase project using its browser-safe publishable key. Workspace rows are protected by Row Level Security and each signed-in user can read/write only their own row. Email confirmation and password reset need the published site URL allowed in Supabase Auth URL Configuration.

## Market data note

BTCUSD is mapped to Binance BTCUSDT. XAUUSD and US100 do not currently have licensed historical candle feeds in this static prototype; those charts may use indicative quotes and generated historical candles. Do not treat those as verified live market history.


## Google account picker

The sign-in screen includes a Google account picker. To use it, configure a Google OAuth client in Google Cloud and add its client ID and secret in Supabase Authentication → Sign In / Providers → Google. Set the authorized redirect URI to the Supabase Auth callback shown in that provider panel. The app requests Google’s account chooser (`prompt=select_account`). Email/password remains available, with browser email autocomplete and a recent-email dropdown on that device.
