---
title: Telegram rich messages and media
source_url: https://docs.openclaw.ai/channels/telegram/rich-messages-and-media
scraped_at: 2026-12-21
---

By default, outbound text uses standard Telegram HTML messages: bold, italic, links, code, spoilers, and quotes.

Opt into Bot API 10.3 rich messages for headings, tables, details, checklists, rich media, formulas, maps, and collages:

json5Copy code
[code]
    {  channels: {    telegram: {      richMessages: true,    },  },}
[/code]

Keep this off unless every client used with the bot can render rich messages. Some current Desktop, Web, Android, and third-party clients show them as unsupported. `/status` shows whether rich messages are on for the current session.

  * Media captions still use Telegram HTML, capped at 1024 characters. Rich lists in captions become marker lines, and asides become blockquotes.
  * Long text splits automatically. Tables over 20 columns become code blocks.
  * Unsupported or unclosed HTML stays visible as text. Entities decode once: `&amp;` displays `&`, and `&amp;amp;` displays literal `&amp;`.
  * `channels.telegram.linkPreview: false` disables link previews and automatic entity detection for rich text. Use a labeled Markdown link for URLs containing `&`, which are otherwise not tappable.
  * `<tg-time unix="1647531900" format="wDT">22:45 tomorrow</tg-time>` shows a date in the reader's time zone and language. Formats: `r` relative, `w` weekday, `d`/`D` short/long date, `t`/`T` short/long time. `unix` is in seconds, up to 2038-01-19. Telegram rejects dates more than about three years ahead, and the message falls back to plain text. Clients that cannot format the date show the tag text.