# Privacy &amp; security

MaciTTY is **local first**: no MaciTTY account, no vendor cloud, no telemetry
and no analytics in the app. Your sessions and secrets stay on the Mac unless
you explicitly enable one of the Apple-native sync options below.

## Where things are stored

- **Sessions, folders, tags, notes, snippets, Session Defaults and settings** —
  in the app's local storage under your user account
- **Passwords, key passphrases and proxy passwords** — in the macOS **login
  Keychain**, managed by the system, encrypted at rest — never in session files
- **Key Manager private keys** — in MaciTTY's local application-data folder
  with owner-only permissions. They are not inside session records
- **Known host keys** — stored locally in MaciTTY's own data folder
  (`~/Library/Application Support/MaciTTY/putty/` in the direct build),
  separate from `~/.ssh/known_hosts`

The App Store build keeps its application data inside its sandbox container.

## App lock

Lock the whole app behind **Touch ID or your login password** — `⌃⌘L`
(**MaciTTY → Lock MaciTTY**), when MaciTTY launches, when the Mac sleeps, or
automatically after 5, 15, 30 or 60 idle minutes. While locked, windows are
hidden and the app shields itself from screen capture; sessions stay
connected. Enable it in **Settings → App Lock**; it's optional.

![The lock screen](img/privacy-lock.png)

## iCloud sync

There are two independent, opt-in **Pro** sync switches in
**Settings → iCloud Sync**. Neither requires a MaciTTY account, and neither
sends data to a MaciTTY server.

### 1. Sync settings via iCloud

Uses **your private iCloud/CloudKit database** for sessions, folders, tags,
notes, Session Defaults, snippets, trusted host keys and selected app
preferences (for example appearance, update, app-lock and tag-list settings).

This layer deliberately does **not** carry passwords or private-key contents.
A session can carry the reference that says which managed key it uses, but the
key material itself is not in CloudKit.

Trusted host-key conflicts never overwrite the key already trusted locally:
the Known Hosts pane marks the conflict, and you resolve it by forgetting the
host and reconnecting. Keys accepted with **Connect Once** are never recorded
and therefore never sync.

### 2. Sync SSH Keys and Saved Secrets

Uses **iCloud Keychain** for Key Manager private keys, saved SSH login
passwords and saved passphrases for managed keys. It requires iCloud Keychain
to be available on the devices.

Excluded even when this is enabled:

- keys referenced only as arbitrary file paths
- saved proxy passwords
- secrets belonging to other apps

Deleting a synced managed key warns that it removes the key from every synced
device.

Both sync switches are off unless you turn them on. Enabling either one ties
consent to the Apple Account that approved it; if the account changes, sync
stops instead of uploading to the new account. Turning sync off stops future
syncing. A one-time **Restore from iCloud…** can pull previously synced sessions and
settings without enabling ongoing sync.

## What isn't collected

No analytics, no crash-reporting service, no ads, no MaciTTY account. In
normal use the app connects to the servers *you* choose. Depending on the
build and the options you enable, it can also contact Apple for iCloud or
StoreKit, and the direct-download build can fetch the small update feed from
this site (which you can set to
[never](getting-started.md#updates)). MaciTTY itself has no servers receiving
your sessions, credentials or usage data.
