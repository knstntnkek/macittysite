# Troubleshooting &amp; FAQ

## The app won't open / "damaged" warnings

MaciTTY is signed and notarized — a fresh download should open normally.
If Finder refuses: re-download the DMG (a corrupted download is the usual
cause), or install via `brew install --cask knstntnkek/macitty/macitty`.

If `brew` complains the tap is untrusted, run
`brew trust knstntnkek/macitty` first, then install again.

## The updater says it will restart, but doesn't

A bug in versions **0.8 and 0.8.1** can leave the app running instead of
restarting into the update. If you're on one of those, install the latest
version manually once (DMG or `brew upgrade`) — updates *from* 0.8.2 onward
restart correctly.

## iCloud sync isn't syncing

First check which switch you mean — **Settings → iCloud Sync** has two
independent opt-ins:

- **Sync settings via iCloud** — sessions, settings, snippets and trusted
  host keys through CloudKit
- **Sync SSH Keys and Saved Secrets** — Key Manager keys, saved SSH passwords
  and managed-key passphrases through iCloud Keychain

Then check:

- both switches are Pro features and must be enabled on each Mac you expect
  to sync
- the Macs use the same Apple Account; sync consent is tied to the account
  that approved it, and changing accounts disables sync
- credential sync also needs iCloud Keychain to be enabled and available
- use **Sync Now** and read the status/error shown under the relevant switch

Even with credential sync on, keys referenced only as arbitrary file paths
and proxy passwords stay local. Those secrets still need saving once per
Mac. CloudKit settings sync likewise never carries private-key contents.

## A synced session can't find its private key

A session record can say which managed key it uses, but settings sync does
not copy the key material. Enable **Sync SSH Keys and Saved Secrets** on the
Macs involved so the Key Manager key itself is available through iCloud
Keychain. If the session points at an arbitrary path such as
`~/.ssh/id_ed25519`, that file is outside the managed-key sync scope — copy
or import it separately.

## Serial sessions can't open the port

- The adapter may need a driver (cheap USB-serial chips often do)
- If macOS asks for permission to access the device, check
  **System Settings → Privacy &amp; Security**
- Find the exact path with `ls /dev/cu.*` — it changes between plugs

## A password saved to Keychain isn't being used

Saved login passwords are keyed by protocol, username, host **and port**. If
any of those changed (for example IP vs. FQDN, or `22` vs. a custom port),
the stored item no longer matches — save it again at the next prompt. Key
passphrases are keyed by the exact private-key file path.

## A monitor says it needs a password or host key

Monitoring is non-interactive. It can use a saved Keychain password, an
unencrypted key, or a key with a saved passphrase, but it cannot stop to ask
for one. Likewise, an unknown or changed host key is never accepted in the
background — connect interactively once, answer the host-key prompt, then
let the monitor retry.

## Where does MaciTTY keep its data?

- Sessions, Session Defaults, known host keys and managed SSH keys:
  `~/Library/Application Support/MaciTTY/` (in the App Store version, the
  corresponding folder inside the app's sandbox container)
- Snippets and app preferences: MaciTTY's preferences (`app.macitty.MaciTTY`)
- Passwords, passphrases and proxy passwords: the login Keychain (open
  **Keychain Access** to inspect)
- Session logs: wherever you point the log path on the
  [Logging pane](logging.md); on the App Store build, MaciTTY's own sandboxed
  logs folder

## A connection fails or misbehaves

Open the pane toolbar's **Session** menu → **Event Log**. It records each step of
the connection — proxy negotiation, auth method attempts, key exchange —
and usually names the failure directly. Include it when
[reporting a bug](#report-a-bug-or-request-a-feature).

## A license key won't activate / Pro isn't recognized

- Direct download: paste the whole key you received from
  [support@macitty.app](mailto:support@macitty.app) into
  **Settings → MaciTTY Pro → License key** and click **Unlock**; keys
  unlock the website/Homebrew build only. If it still won't activate,
  email the same address.
- App Store version: use **Restore Purchases** in the paywall or in
  Settings — purchases are Apple's, and can't unlock the direct download.
- Purchase questions and channel mix-ups:
  [support@macitty.app](mailto:support@macitty.app); see
  [Pro &amp; licensing](pro.md).

## Report a bug or request a feature

Open an issue on
[github.com/knstntnkek/macittysite/issues](https://github.com/knstntnkek/macittysite/issues)
— screenshots and the steps to reproduce help a lot.
