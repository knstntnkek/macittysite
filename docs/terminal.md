# Customizing the terminal

The settings panes of a saved session — and of
[Session Defaults](sessions.md#session-defaults) — control how sessions look
and behave. **Change Settings** on a live connection adjusts that connection
without rewriting the saved profile.

## Terminal color schemes

The **Colours** pane's **Colour palette → Edit…** sheet opens a scheme picker
and a live terminal-style preview. The built-in schemes are:

- **Harbor Night**
- **Phosphor**
- **Pine Camp**
- **Amber CRT**
- **Paper &amp; Ink**
- **Warm Sand**

Choosing a scheme writes the ordinary foreground, background, cursor and
16-color ANSI palette entries; it does not lock you into a preset. Change any
individual color and the scheme becomes **Custom**. The inherited/built-in
choice removes the local palette overrides again. Schemes affect terminal
colors only — not the app theme, font or cursor shape.

![The palette editor](img/terminal-palette.png)

## Themes, font &amp; window

- **App theme** — light, dark or follow the system, in
  **MaciTTY → Settings → Appearance**
- **Font, size and window** — font, font size (13 pt default), columns ×
  rows (80 × 24) on the Window pane
- **Cursor** — block / underline / vertical line; blinking off by default

## Split view

A **MaciTTY Pro** feature: show two panes side by side in the same window.

- Toggle with the **Split** button in the pane toolbar, or right-click a
  session in the sidebar → **Open in New Pane**
- `⌘]` and `⌘[` move keyboard focus between panes
- drag the divider to rebalance; closing a pane closes only that viewport,
  not the connection it showed

Each pane shows one sidebar item or live connection — the same connection
can't fill both panes at once. Terminal and Files are alternate views inside
one connection. To watch a server's terminal and files at the same time,
duplicate the connection (`⌘D`) and set one copy's view to **Files**.

## Bell &amp; alerts

The **Bell** pane controls what a terminal bell does: nothing, the system
alert sound (the default), or a visual flash of the window. **Indicate a bell
in the Dock** is off by default and can flash the icon briefly or bounce it
until you switch to MaciTTY. Bell-overload protection is on by default, so a
bell that fires too often is temporarily silenced.

## Behaviour

- **Scrollback** — how much history to keep (2000 lines by default), and
  whether erased text goes into scrollback
- **Local echo &amp; local line editing** — **Auto** by default; force
  them on for [Raw TCP](connection-types.md#raw-tcp) sessions and other
  services that don't echo input themselves
- **Answerback**, wrapping, CR/LF translation and related terminal emulation
  switches live on the same pane

## Keyboard &amp; charset

- **Keyboard modes** — Backspace, Home/End, function-key, cursor-key and
  keypad modes for applications that distinguish them
- **Option key acts as Meta (ESC prefix)** — on by default
- **Translation → Remote character set** — **26 choices**: UTF-8 (the default) plus legacy encodings
  for gear and systems that predate Unicode

## App icon

Four app icons to pick from in **Settings → Appearance** — Matrix, Monitor,
Outline and Peek. In the direct-download build the choice is also written to
the app bundle's Finder/Dock icon; the App Store sandbox can change only the
running app's icon.

![The app icon picker](img/terminal-icons.png)
