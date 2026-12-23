# Snippets

Snippets are saved command texts — the things you type over and over — kept
one click away in the terminal toolbar and editable without opening a
connection.

![The snippets popover](img/snippets-popover.png)

## Using a snippet

In a live terminal, click **Snippets** in the pane toolbar (or press `⌘⇧V`)
to open the popover:

- **Click a row** — inserts the text at the prompt *without* Enter, so you
  can review or complete it first
- **Run** (the play button) — sends the text *and* presses Enter
- the search field filters by snippet name or command text

If the snippet contains prompt variables, a small sheet collects their
values first. Required variables must be filled before Send enables.

![The variables sheet](img/snippets-vars.png)

## Variables

Snippets are templates. Two kinds of placeholders:

**Built-ins** — filled from the session and the clock, automatically:

`{host}` `{user}` `{port}` `{session}` `{date}` `{time}` `{timestamp}`

**Prompt variables** — asked every time you use the snippet:

- `{{name}}` — required
- `{{name?}}` — optional; can be left empty

So `ping -c 4 {{target}}` asks for `target` each time, then sends the line —
while text like `ssh {user}@{host}` fills itself from the session. Unknown
single-brace text is passed through literally.

Snippet bodies can span multiple lines. Tabs are sent only when the terminal
has bracketed paste enabled; multiline snippets whose tabs can't be sent
safely are refused with an error rather than garbling the command.

## Managing snippets

The `</>` button beside the sidebar's **Session Defaults** row opens the
snippets manager. Add, edit, duplicate, reorder or delete there — no
connection needed. A fresh library is seeded with a few **example snippets**;
they double as a demo of the variable syntax and can be deleted like any other.

A snippet is either global or scoped to selected saved sessions. Scoped
snippets appear only when a connection came from one of those sessions;
quick-connect/ad-hoc connections see the global snippets.

## Sharing &amp; sync

Snippets **import and export as JSON**. Import is free; export is a
[Pro](pro.md) feature. Both actions are in the ellipsis menu in the popover
and in the manager.

With [iCloud settings sync](privacy.md#icloud-sync) enabled — another Pro
feature — the snippet library syncs as one library. If two Macs edit it
independently, the newer whole-library write wins rather than merging
individual snippets.
