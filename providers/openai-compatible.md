---
title: OpenAI-compatible providers
source_url: https://docs.openclaw.ai/providers/openai-compatible
scraped_at: 2026-12-21
---

**Warning**

If the Gateway runs as a managed service (launchd, systemd, Docker), the key must be visible to that process. A key exported only in an interactive shell does not reach the service. Put it in `~/.openclaw/.env` or load it through `env.shellEnv`, then restart the Gateway. See [Environment variables](</help/environment>).