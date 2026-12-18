# kampfer-reporting

Static hosting for The Kampfer Agency's GOAL performance reports.

| Path | Purpose |
| --- | --- |
| `index.html` | Report hub, served at `/` |
| `reports/campaign-overview-2026-12-18.html` | Campaign Overview (Auto and Home) |
| `reports/auto-campaign-2026-12-18.html` | Auto Campaign |
| `reports/home-campaign-2026-12-18.html` | Home Campaign |
| `reports/inbound-call-performance-2026-12-18.html` | Inbound Call Performance |
| `vercel.json` | Vercel config (no build step, clean URLs, headers) |
| `robots.txt` | Blocks search-engine indexing |

Every page is self-contained HTML (logos inlined, fonts from Google Fonts). Pushes to `main` publish to production.
