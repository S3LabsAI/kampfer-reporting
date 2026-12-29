# kampfer-reporting

Static hosting for The Kampfer Agency's GOAL performance reports.

| Path | Purpose |
| --- | --- |
| `index.html` | Report hub, served at `/` |
| `reports/campaign-overview-2026-12-29.html` | Campaign Overview (Auto and Home) |
| `reports/auto-campaign-2026-12-29.html` | Auto Campaign |
| `reports/home-campaign-2026-12-29.html` | Home Campaign |
| `reports/inbound-call-performance-2026-12-29.html` | Inbound Call Performance |
| `reports/contacted-not-quoted-2026-12-29.html` | Contacted, Not Quoted (source type, geography, age) |
| `reports/lead-profile-2026-12-29.html` | Performance by age, gender, geography, and source type |
| `reports/call-attempts-2026-12-29.html` | Click-to-call attempts per lead |
| `reports/recommendations-2026-12-29.html` | Recommendations with supporting charts |
| `vercel.json` | Vercel config (no build step, clean URLs, headers) |
| `robots.txt` | Blocks search-engine indexing |

Every page is self-contained HTML (logos inlined, fonts from Google Fonts). Pushes to `main` publish to production.
