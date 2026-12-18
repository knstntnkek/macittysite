# Getting started

MaciTTY is a native macOS terminal client for SSH, Telnet, Rlogin, raw TCP and
serial connections. It keeps saved sessions in folders, stores credentials in
the Keychain, connects in one click, and includes a built-in dual-pane SFTP
browser — no MaciTTY account, no separate apps.

![The MaciTTY main window](img/getting-started-window.png)

## Requirements

- macOS 14 (Sonoma) or later
- Apple Silicon or Intel — the download is a universal build
- The direct download is signed and notarized

## Install

**Disk image (recommended):** download `MaciTTY-latest.dmg` from the
[download page](../index.html#download), open it and drag MaciTTY to
Applications.

**Homebrew:**

```sh
brew install --cask knstntnkek/macitty/macitty
```

**Mac App Store:** the sandboxed build is coming soon (in App Store review).
The direct download keeps the power features the sandbox forbids — local
shell sessions, ssh-agent use and agent
forwarding, X11 forwarding, local proxy commands, authentication plugins and
the GSSAPI/Kerberos settings — and has its own updater.
A Pro purchase covers one channel; see
[Pro &amp; licensing](pro.md#two-versions-two-purchase-channels) for the details.

## Free and Pro

The free tier covers everyday use — 12 usable saved sessions and unlimited
connections, no time limit, no MaciTTY account. [MaciTTY Pro](pro.md) lifts
the cap and adds split view, iCloud settings sync, iCloud Keychain credential
sync, session logging and snippet export.
The direct-download build grants Pro the first time it checks eligibility
if the installation already has saved sessions.

## Your first connection

The fastest way in is the **quick connect** field at the top of the sidebar —
type a host (`server.example.com`, `user@server.example.com` or
`user@server.example.com:2222`) and press Return to start connecting. Bracketed
IPv6 addresses such as `user@[2001:db8::1]:2222` work too. Without a scheme
the connection uses the protocol in Session Defaults; an `ssh://` prefix
forces SSH with port 22 unless another port is given. Quick-connect
sessions aren't saved; they're for one-off hops.

![Quick connect in the sidebar](img/getting-started-quick-connect.png)

For servers you use more than once, save a session instead:

1. Press `⌘N` (or choose **File → New Session** or **+ → New Session** in the sidebar).
2. In the **Session** card on **General**, fill in **Host name**, **Port**
   and optionally **Auto-login username**.
3. Pick your authentication on the **Authentication** pane — see
   [Authentication](authentication.md).
4. Give the session a name and, optionally, a folder and tags.
5. Press `⌘↩` or click **Connect**.

Saved sessions appear in the sidebar. Double-click one (or select it and
press `⌘↩`) to connect. MaciTTY can fill matching saved credentials after
you unlock them with Touch ID or your Mac login password.

![A saved session being edited](img/getting-started-session.png)

## The main window

Everything lives in one window:

- **Sidebar** — your session library, grouped in folders, with live
  connections, search, tags and (optionally) per-server metrics.
- **Terminal** — live sessions open embedded in the main window; switch
  between them instantly from the sidebar.
- **Files** — an SFTP browser for the same server. It signs in with the
  session's settings and saved credentials over its own SFTP connection,
  shown side by side with your local files. See [File transfer](sftp.md).

## Updates

The direct download checks for updates on a schedule — **weekly** by
default. In **MaciTTY → Settings → Updates**, choose the policy (**Check
only**, the default; **Check and install**; or **Do not check**), the
frequency (**Daily**, **Weekly**, **Monthly** or **Never**), or trigger a
manual check with **Check Now**. Installing an update shows its progress and
restarts the app for you. The App Store version is coming soon (in App Store
review) and will update through the App Store once published.
