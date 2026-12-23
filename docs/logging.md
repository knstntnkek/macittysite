# Session logging

A **MaciTTY Pro** feature — see [Pro &amp; licensing](pro.md). On the free
tier logging is off even if a synced or hand-edited session tries to enable
it.

The **Logging** pane turns on session recording — for change windows,
compliance trails, or just remembering what a command did.

![The logging settings pane](img/logging-pane.png)

## What gets logged

| Mode | Records |
|---|---|
| Printable output | The printable text as it appeared on screen |
| All session output | Everything the remote sent, including control sequences |
| SSH packets | Protocol-level packet trace — for debugging SSH itself |
| SSH packets and raw data | The packet trace plus the raw byte stream |

Printable logs are plain text. Packet/raw modes are diagnostic formats and
can include data you would not normally read as a transcript.

## File naming

The **Log file name** supports placeholders so every session lands in its own
file — `&H` host (or serial line), `&P` port, `&Y`/`&M`/`&D` date, `&T` time
as `HHMMSS` — e.g. `~/Logs/&H-&Y&M&D-&T.log` — or a shared one
(`macitty.log` by default). Placeholder letters are case-insensitive; use
`&&` for a literal ampersand.

In the direct-download build, relative paths start in your home folder. In
the App Store build the sandbox forces logs into MaciTTY's own logs folder;
the pane shows an **Open Logs Folder** button.

## Existing files

When a log filename already exists, choose what happens:

- **Ask the user every time** — decide at connect time (the default)
- **Always overwrite it** — fresh file every session
- **Always append to the end of it** — keep one continuous log per name

The pane can also flush the log frequently (on by default), include a header
(on by default), omit known password fields from SSH packet logs (on by
default), or omit session data.

> **Tip** — logging is per session (or via
> [Session Defaults](sessions.md#session-defaults), for everything). Point
> transcript logs at a folder you archive, not the Desktop.

## Finding text in a session

A find bar searches the visible scrollback:

- `⌘F` — open find, `⌘⇧F` — close it
- `⌘G` / `⌘⇧G` — next / previous match
- `⌘E` — use the current selection as the search text

Case, regex and whole-word toggles live in the bar itself.

![The find bar searching scrollback](img/terminal-find.png)
