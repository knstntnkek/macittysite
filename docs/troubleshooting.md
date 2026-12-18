# Troubleshooting &amp; FAQ

## The app won't open / "damaged" warnings

MaciTTY is signed and notarized — a fresh download should open normally.
If Finder refuses, re-download the DMG or install via
`brew install --cask knstntnkek/macitty/macitty`.

If `brew` complains the tap is untrusted, run
`brew trust knstntnkek/macitty` first, then install again.

## The updater says it will restart, but doesn't

If the direct-download updater doesn't finish, install the
[latest build](../index.html#download) manually. If you installed with
Homebrew, use `brew upgrade --cask knstntnkek/macitty/macitty`.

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
- credential sync needs iCloud Keychain to be enabled and available; the
  switch is hidden in builds without the required Keychain entitlement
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
- Find the exact path with `ls /dev/cu.*` — it can change when you reconnect the device

## A password saved to Keychain isn't being used

Saved login passwords are keyed by protocol, username, host **and port**. If
any of those changed (for example IP vs. FQDN, or `22` vs. a custom port),
the stored item no longer matches — save it again at the next prompt. Key
passphrases are keyed by the exact private-key file path.

## A monitor says it needs a password or host key

The monitor can't ask for server credentials. It can use a saved Keychain
password, an unencrypted key, a key with a saved passphrase, or (in the
direct-download build) ssh-agent if the agent needs no interaction.
An unknown or changed host key is never accepted in the background —
connect interactively and verify and accept the host key, then let the
monitor retry.

## Where does MaciTTY keep its data?

- The application data root is `~/Library/Application Support/MaciTTY/` in
  the direct download, or
  `~/Library/Containers/app.macitty.MaciTTY/Data/Library/Application Support/MaciTTY/`
  in the App Store build. It contains `sessions/`, `default-settings.json`,
  `putty/sshhostkeys` and the Key Manager's `keyfiles/`
- Snippets and app preferences: MaciTTY's preferences (`app.macitty.MaciTTY`)
- Passwords, passphrases and proxy passwords: the login Keychain (open
  **Keychain Access** to inspect)
- Session logs: wherever you point the log path on the
  [Logging pane](logging.md); on the App Store build, MaciTTY's own sandboxed
  `logs/` folder under that data root

## A connection fails or misbehaves

Open the pane toolbar's **Session** menu → **Event Log**. It records each step of
the connection — proxy negotiation, auth method attempts, key exchange —
and usually names the failure directly. Include it when
[reporting a bug](troubleshooting.md#report-a-bug-or-request-a-feature). Remove
private details before posting it publicly.

## A license key won't activate / Pro isn't recognized

- Direct download: paste the whole key you received from
  [support@macitty.app](mailto:support@macitty.app) into
  **Settings → MaciTTY Pro → License key** and click **Unlock**; keys
  unlock the website/Homebrew build only. If it still won't activate,
  email the same address.
- App Store version: coming soon (in App Store review). Once published, use
  **Restore Purchases** in the paywall or in Settings — purchases are Apple's
  and can't unlock the direct download.
- Purchase questions and channel mix-ups:
  [support@macitty.app](mailto:support@macitty.app); see
  [Pro &amp; licensing](pro.md).

## Report a bug or request a feature

Open an issue on
[github.com/knstntnkek/macittysite/issues](https://github.com/knstntnkek/macittysite/issues)
— screenshots and the steps to reproduce help a lot.
