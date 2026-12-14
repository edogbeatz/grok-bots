# zappi-site-audit setup

- site_url: https://zappi.money
- setup_complete: true
- setup_date: 2026-11-19 (Asia/Yerevan, UTC+4)
- staging_url: https://dev.zappi.money (light compare only)
- mode: read-only. Public pages only. No sign-up, no log-in, no form submits, no secrets.
- crawl_scope: homepage; nav- and footer-linked top pages; sitemap.xml pages; one example of each public template (home, legal page, 404, text/markdown files); cap about 30 URLs; gentle (about 1 request per second).
- tools: curl; Google and Cloudflare DNS-over-HTTPS; Lighthouse 13.6.0 (headless Chrome, mobile + desktop); axe-core 4.14.1 (puppeteer-core); public PageSpeed Insights API (no key).
- rules: /workspace/grok-bots/context/standing-rules.md, /workspace/grok-bots/context/core-agent-rules.md, /workspace/grok-bots/templates/research-bot.md
- copy rule checked every run: product copy may and should say Spark, and may say USDB. Text never says Orchestra, Flashnet or Nest. Partner logos (Spark, Flashnet) may show on the marketing site (zappi.money). Dollars = USDB. Network id `spark` is labelled "Spark".

## Layout
- baseline/  small snapshots (titles, meta, hashes, Lighthouse and axe summaries, status codes)
- evidence/YYYY-MM-DD/  raw HTML, headers, DNS answers, Lighthouse JSON/HTML, axe JSON, JS chunks
- reports/YYYY-MM-DD.md and reports/latest.md
- IMPROVEMENTS.md  fixes tracked over time
- tools/  local node tools (lighthouse, axe-core, puppeteer-core) and helper scripts
