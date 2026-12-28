---
title: TinyFish
source_url: https://docs.openclaw.ai/tools/tinyfish
scraped_at: 2026-12-28
---

CapabilitiesTools

[TinyFish](<https://tinyfish.ai>) provides ranked results with titles, URLs, and snippets through OpenClaw's `web_search` tool. You can search without an account, or use an API key for higher limits and [page fetching](</tools/web-fetch>).

## Search without a key

Ask your agent to **install TinyFish** and click **Install** on the official `@tiny-fish` card. TinyFish becomes your web search provider unless web search is disabled. If it replaced another provider, the agent names it and can switch back if you ask. With `TINYFISH_API_KEY` already set, the install selects the keyed `tinyfish` provider for search and fetch instead of the free one.

To install the plugin (`@tiny-fish/openclaw-plugin`) and select free search from the CLI:

bashCopy code
[code]
    openclaw plugins install tinyfishopenclaw config set tools.web.search.provider tinyfish-free
[/code]

Ask your agent to search the web. The `tinyfish-free` provider is shared and rate-limited. It supports search only: there is no keyless TinyFish fetch provider.

## Use an API key

Create a [TinyFish API key](<https://agent.tinyfish.ai/api-keys>) and set `TINYFISH_API_KEY` in the Gateway environment. Switch the search provider to `tinyfish` to use the key; if you leave it on `tinyfish-free`, search still uses the shared service.

bashCopy code
[code]
    openclaw config set tools.web.search.provider tinyfish
[/code]

To let OpenClaw use TinyFish when `web_fetch` cannot read a page directly, select the fetch provider separately:

bashCopy code
[code]
    openclaw config set tools.web.fetch.provider tinyfish
[/code]

To check which providers are available without sending a search or fetch request, run `openclaw infer web providers`.

## Search options

Both search providers accept `count` from 1 to 10 (default 5 unless you set `tools.web.search.maxResults`). Narrow results by country, language, or domain. For time filters, use either `freshness` or a date range (`date_after`, `date_before`), not both.

See the [web search guide](</tools/web>) for shared search arguments and the [TinyFish plugin documentation](<https://github.com/tinyfish-io/tinyfish-web-agent-integrations/tree/main/openclaw>) for TinyFish's web agent and other tools.

Was this useful?YesNo

Open issue