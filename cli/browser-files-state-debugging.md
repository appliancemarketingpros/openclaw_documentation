---
title: Browser files, state, and debugging
source_url: https://docs.openclaw.ai/cli/browser-files-state-debugging
scraped_at: 2026-12-21
---

ReferenceCLI commands

# `openclaw browser`: files, state, and debugging

File, dialog, state, and debugging commands for [`openclaw browser`](</cli/browser>). Actions take a `ref` from `openclaw browser snapshot`.

## Files and dialogs

bashCopy code
[code]
    openclaw browser upload /tmp/openclaw/uploads/file.pdf --ref <ref>openclaw browser upload job-a/report.pdf --ref <ref>openclaw browser upload media://inbound/file.pdf --ref <ref>openclaw browser waitfordownloadopenclaw browser download <ref> report.pdfopenclaw browser dialog --acceptopenclaw browser dialog --dismiss --dialog-id d1
[/code]

Managed Chrome profiles save ordinary click-triggered downloads into the OpenClaw downloads directory (`/tmp/openclaw/downloads` by default, or the configured temp root). Use `waitfordownload` to recover an export that starts after the click returns. It returns the oldest pending download of that kind from the tab, or waits for the next one. Downloads already returned by a browser action are not returned again. Use `download` with a ref and path to wait for a new download triggered by that click. Uploads accept files from the OpenClaw temp uploads root and OpenClaw-managed inbound media, including `media://inbound/<id>`, sandbox-relative `media/inbound/<id>`, or a resolved path inside the managed inbound media directory. Nested media refs, traversal, and arbitrary local paths are rejected. Upload waiters belong to the selected tab; a new upload on that tab replaces its previous waiter. Cancelling a pending locator click, typing, or upload leaves other tabs connected.

Pass the trigger `--ref` with `upload` so OpenClaw arms the chooser and clicks in one request. Paths-only `upload` still works when a later trigger is intentional. Use `--input-ref` or `--element` to set a file input directly; these honor the upload timeout. For generated files with the same name, create a job folder under the uploads root (for example `job-a/report.pdf` and `job-b/report.pdf`) and pass the relative path. Copy or generate regular files there instead of linking them; symlinks, hardlinks, and job folders under `media/inbound` are rejected. Download and trace paths stay inside `/tmp/openclaw{,/downloads}` (fallback: `${os.tmpdir()}/openclaw/...`).

`dialog` is an arming call: run it before the click or press that opens the dialog. Dialog prompt text preserves whitespace and empty strings exactly.

For remote browser nodes, OpenClaw stages private copies and normalizes filenames for portability, including Windows device names and trailing dots or spaces. File bytes remain unchanged.

File-chooser uploads measure their completion timeout using elapsed time. Adjusting the Gateway host's wall clock does not shorten or extend that budget; the existing timeout and cancellation still apply.

Explicit download paths and `trace stop --out` preserve filename whitespace where the filesystem supports it. Quote these paths, for example `openclaw browser download <ref> " report.pdf "`. Output paths must stay inside their managed download or trace directory.

If saving a new download fails, OpenClaw requests cancellation of the transfer and reports the original save error. Correct the output path or filesystem problem before starting a new download.

When reusing a saved path, `waitfordownload` reports an error if that file was moved or deleted. It skips that entry, so you can run it again to check for another download. When another destination is requested, OpenClaw copies from the browser's retained download and checks the new file instead.

Files collected by an action that fails are not available to `waitfordownload`.

If a page closes before its next download starts, the pending download wait rejects immediately. Accepted downloads keep their existing save and cancellation behavior.

When an action opens a modal dialog, text output reports the block and pending dialog IDs. The JSON response returns `blockedByDialog` with `browserState.dialogs.pending`. Pass `--dialog-id` to answer it directly. Dialogs handled outside OpenClaw appear under `browserState.dialogs.recent`.

## State and storage

Viewport + emulation:

bashCopy code
[code]
    openclaw browser resize 1280 720openclaw browser set viewport 1280 720openclaw browser set offline onopenclaw browser set media darkopenclaw browser set timezone Europe/Londonopenclaw browser set locale en-GBopenclaw browser set geo 51.5074 -0.1278 --accuracy 25openclaw browser set device "iPhone 14"openclaw browser set headers '{"x-test":"1"}'openclaw browser set headers --headers-json '{"X-Debug":"1"}'openclaw browser set credentials myuser mypass   # --clear to removeopenclaw browser set geo 37.7749 -122.4194 --origin "https://example.com"   # --clear to remove
[/code]

`set media` accepts `dark`, `light`, `no-preference`, or `none`. `set device` uses Playwright device presets.

Cookies + storage:

bashCopy code
[code]
    openclaw browser cookiesopenclaw browser cookies set session abc123 --url https://example.comopenclaw browser cookies clearopenclaw browser storage local getopenclaw browser storage local set token abc123openclaw browser storage session clear
[/code]

Reading all local or session storage preserves empty keys and keys such as `__proto__`. Storage keys preserve surrounding whitespace. Quote the key in shell commands, for example `openclaw browser storage local get " account "`. Setting that key does not overwrite the separate `account` entry. Empty or whitespace-only keys remain invalid for `set`; omitting the key in `get` lists all entries.

## Debugging

bashCopy code
[code]
    openclaw browser console --level erroropenclaw browser pdfopenclaw browser responsebody "**/api"openclaw browser highlight <ref>openclaw browser errors --clearopenclaw browser requests --filter apiopenclaw browser trace startopenclaw browser trace stop --out trace.zip
[/code]

When an action fails (for example "not visible", "strict mode violation", or "covered"):

  1. Run `snapshot --interactive` and retry with a role ref.
  2. Run `highlight <ref>` to see what Playwright is targeting.
  3. Check `errors --clear` and `requests --filter api --clear` if the page behaves oddly.
  4. Record a trace with `trace start`, reproduce the issue, then `trace stop` (prints `TRACE:<path>`).


`responsebody` writes the bounded response prefix to stdout and warns on stderr when it is truncated. `--json` includes the response metadata and `truncated` flag without a separate warning. Use `--max-chars` to select the prefix limit.

## Related

  * [`openclaw browser`](</cli/browser>)
  * [Browser](</tools/browser>)


Was this useful?YesNo

Open issue