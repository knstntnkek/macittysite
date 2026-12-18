# File transfer (SFTP)

A non-local connection can switch from **Terminal** to **Files** in the pane
toolbar. Files is a dual-pane SFTP browser in the same window — no second app.
It is hidden for local-shell sessions. SFTP uses SSH regardless of the
terminal protocol, so the configured host and port must accept SSH.

Files does not reuse the terminal's channel: it starts a second
`macitty-session` helper in SFTP mode, using the session's target, jump/proxy
settings and saved credentials. If SFTP needs a matching saved password or
passphrase, it can fill it once credentials are unlocked. If nothing suitable
is saved, you're prompted again. When a dropped terminal connection
[reconnects](sessions.md#automatic-reconnect), an ended Files connection is
reopened with it.

![The dual-pane file browser](img/sftp-panes.png)

## Getting around

- Local files on one side, remote on the other; below a narrow width the two
  panes collapse into one listing with a **Local** / **Remote** toggle
- **Editable path fields** on both panes — type or paste a path to jump
- `..` rows at the top of each listing to walk up
- **Hidden files** toggle per pane
- **Symlink badges** mark links so you know what you're copying
- Toolbar and right-click actions: copy, move, rename, create a folder or file,
  delete, open — the exact destructive action differs by side (remote delete is
  permanent; local files move to Trash)

## Transferring

- **Drag &amp; drop** — between panes, from Finder into the remote pane,
  and remote rows straight out to Finder, Desktop or Mail — the download
  runs through the normal transfer machinery with progress
- Toolbar **Copy** transfers the selection and **Move** transfers it before
  removing the source (local sources move to Trash; remote sources are deleted)
- Recursive transfers — whole directory trees copy with progress
- Overwriting existing files asks **Replace / Skip Existing / Cancel**

## Editing remote files

Open a remote file and it downloads to a temp copy in your default local
editor, or pick **Open With…** for another registered editor. Every save
uploads it back automatically unless there is a conflict. Double-clicking
or choosing **Open in Editor** for a file over 50 MiB asks for confirmation
first, because an upload sends the whole file.

If the file changed on the server in the meantime, MaciTTY detects the
**conflict** instead of silently clobbering the remote version. The choices
are **Upload Anyway**, **Keep Both**, and **Stop Editing**. **Reload Remote**
is also offered if the remote file can be read.

![The conflict prompt on remote edit](img/sftp-conflict.png)

## Operation history

A collapsible **history** strip at the bottom of the Files tab lists transfers
and file operations — copy, move, delete, rename, mkdir, create, edit — with
progress, result and time. After 100 entries, older finished rows are
dropped first. You can clear finished rows or cancel running transfers.

![The operation history strip](img/sftp-history.png)

## App Store local files

In the direct-download build the local pane starts in your real home folder.
The App Store build starts at a roots list led by its sandboxed **Local Files**
scratch folder, followed by folders you have explicitly granted; use the folder
button to grant another folder such as Documents or Downloads. Navigation is
clamped to the scratch folder and those grants.
