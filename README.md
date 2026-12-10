# Crypto & Market Analytics Dashboard

An interactive, real-time **Crypto & Market Analytics Dashboard** built with vanilla JavaScript, SVG data visualization, and the public CoinGecko Markets API—featuring automatic snapshot fallback so the UI stays resilient even under API rate limits.

## Key Features

- **Live Market Telemetry:** Tracks top cryptocurrencies by market cap, 24h volume, 24h change, and 24h high/low ranges.
- **Interactive 7-Day SVG Sparkline Chart:** Click any asset row or top mover to inspect its 7-day price trend dynamically.
- **Multi-Currency Switcher:** Toggle seamlessly between **USD ($)** and **IDR (Rp)**.
- **Persistent Watchlist & Search:** Star favorite assets (saved in `localStorage`) and filter in real time.
- **Rate-Limit Resilient:** Automatically falls back to clean snapshot data if the upstream API temporarily throttles requests.

## Tech Stack

- HTML5, CSS3 (Responsive Dark UI), Vanilla JavaScript (ES6+), SVG Charts
- CoinGecko Public REST API + GitHub Pages
