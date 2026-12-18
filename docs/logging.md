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
| Printable output | Output with escape sequences and most control characters removed |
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
the App Store build MaciTTY keeps only the filename and writes it to its
sandboxed Application Support folder under `MaciTTY/logs/`;
the pane shows an **Open Logs Folder** button.

## Existing files

When a log filename already exists, choose what happens:

- **Ask the user every time** — decide at connect time (the default)
- **Always overwrite it** — fresh file every session
- **Always append to the end of it** — keep one continuous log per name

**Flush log file frequently**, **Include header** and **Omit known password
fields** are on by default. **Omit session data** is off by default. The omit
options apply to SSH packet logging, not to the terminal transcript.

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
