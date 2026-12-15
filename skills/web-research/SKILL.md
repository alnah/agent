---
name: web-research
description: Use this skill for web research workflows where Skixx web search is used to discover sources and Skixx browser is used to fetch page content and verify results.
---

# Web Research

- Default: Skixx web search discovery; Skixx browser fetch + verify.
- Discovery: never trust search snippets alone; always consider them as unverified leads.
- Fetch: fetch page content with `skixx browser`, consider it the verification source.
- Static: use `skixx web fetch URL --text` for pages that answer directly.
- Social: for Meta social domains and Reddit, do not fetch page text or HTML; screenshots only.
- Media: for YouTube, PDF text, and podcasts, use the dedicated Skixx commands as-is; transcribe YouTube videos and podcasts when useful.

### `skixx tools` for Readiness

- Check: run `skixx tools check --pretty` before workflows that need external tools.
- Install: when check reports a missing trusted tool that blocks the task, install it; ask approval for barely adopted tools.

### `skixx web search` for Web Search

- Scope: discovery only.
- Mode: prefer `skixx web search "..." --pretty`.
- Images: use `skixx images search "..." --pretty` when image discovery helps.
- Videos: use `skixx videos search "..." --pretty` when video discovery helps.
- Output: use `--output` when artifacts help.
- Limits: use global `--limit`, plus `--offset`, `--lang`, `--country`, `--safe`, and `--freshness` when useful.

### `skixx browser` for Web Fetch

- Fetch: open full pages with `skixx browser page open URL`.
- Rate: Skixx serializes browser work by registrable domain, but does not enforce 1 req/sec or hourly quotas; self-limit to 1 req/sec/domain and 30–100 req/hour/domain.
- Backoff: Skixx API clients retry 429 with `Retry-After`/exponential backoff; treat 403 as stop/manual backoff, not automatic retry.
- Commands: prefer `skixx browser page open|list|select|close`, `skixx browser inspect accessibility|challenge|metadata`, `skixx browser capture screenshot|pdf|download`, and `skixx browser interact click|type|wait`.
- Shell: always quote vars.
- Validate: URLs, selectors, output paths.
- Artifacts: for `skixx browser capture screenshot|pdf`, always pass `--output-file` with a `mktemp`-generated path under the OS temp directory; never rely on default filenames; do not write capture files to cwd or repo paths unless I ask.
- State: default to local project browser state only when needed; otherwise avoid persistent sessions.
- Sessions: never mix authenticated sessions with untrusted sites.
- Commit: never commit browser session state or browser capture artifacts.
- Close: always close the browser when you're done with a prompt.

### Social Domains

- Scope: Meta social media domains and Reddit.
- Domains: `facebook.com`, `instagram.com`, `threads.net`, `reddit.com`, `old.reddit.com`, `redd.it`.
- Rule: no text fetch, no HTML fetch, no metadata extraction for content verification.
- Allowed: `skixx browser capture screenshot URL --output-file PATH` only, with temp output paths.

### Dedicated Skixx Sources

- YouTube: use `skixx youtube search|metadata|subtitles|audio` as-is; transcribe with `skixx youtube audio`, then `skixx audio transcribe`.
- PDF: use `skixx pdf extract-text` as-is.
- X: no dedicated command; open the page with `skixx browser page open` and capture a screenshot when needed. Never treat a search result as final proof.
- Podcast: use `skixx podcast search|episodes|audio` as-is; transcribe with `skixx podcast audio`, then `skixx audio transcribe`.
