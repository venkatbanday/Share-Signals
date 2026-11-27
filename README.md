# Share Signals 2.1
Free, installable, browser-based research workspace by VB. No app account or ads. Not financial advice; no real order execution.

## Start / deploy
Open index.html for local demo tools. For installation and offline caching, upload index.html, banner.png, both icon PNGs, manifest.json and sw.js to GitHub Pages or another HTTPS static host. On GitHub: Settings → Pages → Deploy from branch main / root. Open the published URL and select Install app or Add to Home Screen. The promotional banner contains illustrative market screenshots, not current market quotes.

## Features
Existing global watchlists, daily technical indicators, market overview, manual holdings, research, news, optional AI, alerts and backup. Added share comparison (up to ten tickers), historical strategy test, compound/SIP calculator, CAGR, reward/risk calculator, manual events and research/paper-trade journal, CSV export, install/share controls, responsive layout and local icons. Portfolio totals separate exchange currency groups; verify London quote units and purchase units. No FX conversion. Demo quotes excluded from portfolio valuations and alerts. Alerts check on refresh while open, not in the background.

## Daily market data and news
Deploy broker-proxy.js as a Cloudflare Worker and enter its HTTPS URL in Settings. The Worker accesses an unofficial Yahoo Finance feed that may fail or be restricted. Review data licensing and provider terms before any public rollout. Alternatively configure your own Twelve Data key subject to its exchange coverage and plan limits. Daily closing data is not a real-time intraday feed. Cached history is labelled; use Refresh to request new history. API availability and fees depend on the provider.

## Optional broker sync (private only)
Set Worker secrets KITE_API_KEY, KITE_ACCESS_TOKEN and a long random HOLDINGS_TOKEN. Set APP_ORIGIN to your hosted app origin (scheme and host only). Do not publish your personal Worker token or broker credentials. Enter the HOLDINGS_TOKEN when prompted by Sync from broker. Zerodha access tokens expire; renew as necessary. The Worker is read-only. For public distribution, keep personal holdings on a separate private Worker; deploy a public data-only Worker without broker secrets. Add rate limiting before public deployment.

## Optional AI and privacy
The existing direct Anthropic integration is retained; browser-stored API keys are not appropriate for shared computers or public managed access. Model and tool availability may change. For production, use an authenticated server-side gateway and secret storage. AI requests send supplied research/holdings data to the AI provider; use only if you accept its terms. Manual notes and records remain in local browser storage unless exported or sent to optional services. Backups exclude credentials. Import only trusted files. No guaranteed returns, no claim of suitability for all investors. Backtest uses simplified same-close execution with fixed 0.2% round-trip cost; not a validated strategy. Manual calendar is not an automatic earnings feed.

## Validation
JavaScript syntax checked for app, Worker and service worker. Live endpoints, browser install and broker authentication require deployment and real credentials to verify. Before public release, test on target mobile/desktop browsers, review regulatory obligations, market data licensing, accessibility and security.

## Builder
VB — Venkateswararao Banday. Existing contact links retained in the app.
