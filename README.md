# Solve Cloudflare with Node.js + Scrapeless

**Clear Cloudflare challenges in Node.js by driving the Scrapeless anti-detection cloud browser over CDP: real Chromium, a consistent per-session fingerprint, and residential egress in 195+ countries — standard Puppeteer, one connection URL.**

Cloudflare scores the browser, not the visitor — fingerprint consistency, behavioral signals, and exit-IP reputation — then sets a `cf_clearance` cookie for a browser it trusts. The cloud browser clears the challenge during render; you just wait for the real content.

[![Docs](https://img.shields.io/badge/docs-scrapeless.com-2FE0CE)](https://docs.scrapeless.com/en/scraping-browser/guides/cloudflare-bypass-in-web-scraping/)
[![Free plan](https://img.shields.io/badge/free%20plan-app.scrapeless.com-34DDB8)](https://app.scrapeless.com)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

---

## 30 seconds: what and why

| | Local Node.js browser | Scrapeless cloud browser |
|---|---|---|
| Fingerprint | headless defaults + `webdriver` flag | consistent, per-session, no tell |
| Exit IP | your own (often datacenter) | residential in 195+ countries |
| Cloudflare challenge | stalls / interstitial | cleared during render, `cf_clearance` set |
| Your code | works | works, unchanged — just the connection URL |

## Quickstart

```bash
npm install puppeteer-core
export SCRAPELESS_API_KEY=sk_...   # free key at https://app.scrapeless.com
node examples/cloudflare.mjs
```

A live run prints `cleared: You bypassed the Cloudflare challenge! :D` and `cf_clearance: true`.

## Example

[`examples/cloudflare.mjs`](examples/cloudflare.mjs) — connect with `puppeteer.connect()`, wait for the post-challenge content, confirm the `cf_clearance` cookie.

## How it connects

Everything is a query parameter on `wss://browser.scrapeless.com/api/v2/browser` — `token`, `sessionTTL` (seconds), `proxyCountry`. Cloudflare scores the exit IP, so pin `proxyCountry` to a residential region.

## License

MIT — see [LICENSE](LICENSE). Access publicly available data in line with the site's terms and applicable law. Requires a free API key from [app.scrapeless.com](https://app.scrapeless.com).
