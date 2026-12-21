---
title: Discord sessions and events
source_url: https://docs.openclaw.ai/channels/discord/sessions-and-events
scraped_at: 2026-12-21
---

Key | Default | Description  
---|---|---  
`channels.discord.historyLimit` | `20` (fallback `messages.groupChat.historyLimit`) | Recent guild or thread messages added as context. `0` turns off automatic reads, not explicit reads or reply context.  
`channels.discord.dmHistoryLimit` |  | DM history limit.  
`channels.discord.dms["<user_id>"].historyLimit` |  | Per-DM history limit.  
  
Guild turns read their recent history from Discord, also after a Gateway restart. Thread turns read the thread, not its parent. Messages already in the turn, later messages, messages before the session boundary, and the bot's own output are left out, and sender visibility still applies, so you can get fewer messages than the limit. Messages from other bots stay in context even when `allowBots: false`.

Requests that a completed answer already covered are not quoted again. Edits, new discussion, unfinished requests, and attachments stay eligible.

Human replies carry their parent message even with `allowBots: false`. If the parent is deleted or unavailable, its reply ID stays in context. `contextVisibility` controls which reply content is included.

Discord owns the history: OpenClaw keeps no separate archive, and reads reflect current content, deletions, and permissions. If a history read fails, OpenClaw logs it and continues the turn. Old attachments without local media are marked unavailable.

`message(action="read")` keeps native pagination and exact message lookup, also after restart or `/new`. It needs the **Read Message History** permission.

Thread behavior:

  * Threads route as channel sessions and inherit parent channel config unless overridden.
  * Threads inherit the parent channel's `/model` selection as a fallback; a thread-local `/model` wins. The parent transcript is not copied unless transcript inheritance is on.
  * Message-tool reactions can resolve `user:<id>` DM targets.
  * `guilds.<guild>.channels.<channel>.requireMention: false` is kept during reply-stage activation fallback.


Key | Default | Description  
---|---|---  
`channels.discord.thread.inheritParent` | `false` | New auto-threads start from the parent transcript. Per account: `channels.discord.accounts.<id>.thread.inheritParent`.  
`channels.discord.guilds.<guild>.channels.<channel>.autoThread` | `false` | Creates a thread from each new top-level message in a guild text channel. Never in forum, media, voice, or stage channels; skips bot messages. Per account: `channels.discord.accounts.<id>.guilds.<guild>.channels.<channel>.autoThread`.  
`channels.discord.guilds.<guild>.channels.<channel>.autoThreadName` | `message` | `message` names the thread from the message text; `generated` asks the model for a title and renames the thread.  
`channels.discord.guilds.<guild>.channels.<channel>.autoArchiveDuration` | `60` | Minutes of inactivity before Discord archives an auto-thread: `60`, `1440`, `4320`, or `10080`.  
`channels.discord.guilds.<guild>.channels.<channel>.includeThreadStarter` | `true` | Set `false` to leave the thread starter message out of context.  
  
Channel topics reach the model as **untrusted** context. Allowlists control who can trigger the agent; they do not redact supplemental context.