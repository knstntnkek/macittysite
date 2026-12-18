# Authentication

The **Authentication** pane of a session's settings controls how you prove
who you are.
MaciTTY supports every common way in:

| Method | What to set |
|---|---|
| Password | Type it at the login prompt. For SSH-2, choose **Save to Keychain (Touch ID)** on an eligible prompt to save the password once the server accepts it |
| Keyboard-interactive | The server drives a prompt flow (used by OTP/bastion setups) — answered interactively |
| Public key | Pick a managed key, or point **Private key file** at a key file (`~/.ssh/id_ed25519`, `id_rsa`, …) |
| ssh-agent | Keys loaded in your agent are offered automatically — **direct download only** |
| Certificates | SSH certificate auth — set **Certificate to use with the private key** alongside the key |
| Kerberos / GSSAPI | Enterprise SSO using your existing Kerberos ticket — the GSSAPI pane is **direct download only** because the App Store sandbox can't reach the needed system services |

## Saving passwords to the Keychain

For an eligible SSH-2 password prompt, select **Save to Keychain (Touch ID)**.
MaciTTY saves the password in your **login Keychain** only after the server
accepts it. On later connections, MaciTTY can fill a matching password after
you unlock saved credentials with Touch ID or your Mac login password.
Passwords live in the Keychain, not in session files.

![Saving a password at the login prompt](img/auth-keychain.png)

Saved secrets can optionally sync through iCloud Keychain — see
[Credential sync](authentication.md#credential-sync) below. Without that separate opt-in they
stay only in the local Keychain.

A saved session's detail header has a **Forget** button. It removes saved
passwords for that host (including entries saved under a different username
or port), the passphrase for the session's configured private key, and its
matching proxy password.

## Public keys

Set **Private key file** on the Authentication pane. Its menu offers keys from
the built-in key manager directly, alongside **Choose File…** and key-generation
or install actions. Keys referenced only as arbitrary file paths remain local
files; they are not copied into the key manager.

If your key has a passphrase, it's asked for when needed — and can likewise
be saved to the Keychain. On the direct-download build `ssh-agent` is consulted
automatically, so keys already loaded with `ssh-add` just work. The App Store
sandbox hides and disables agent use and agent forwarding.

## Managing keys

The **SSH Keys** button in the main-window toolbar opens the key manager.
Generate a pair or import an existing one, and each key gets **Copy Public
Key**, **Install on Server…**, **Remove from Server…**, **Export…**,
**Rename…** and **Delete** actions.

- **Generate** — ECDSA P-384 by default; Ed25519, ECDSA P-521, RSA 3072 and
  RSA 4096 are the other choices. Keys are stored in OpenSSH format, or
  PuTTY PPK v3 if you pick it
- **Import** — OpenSSH, PuTTY `.ppk` and ssh.com keys, converted into
  MaciTTY's key store; passphrases can be saved to the Keychain like any
  other managed-key secret
- **Export** — as an OpenSSH or PPK private key, or an RFC 4716 public key
- **Rename** — changes the display name, not the key file; passphrase and
  old-format warnings are shown on the row
- **Install on Server…** — logs in and appends the public half to
  `~/.ssh/authorized_keys` (existing keys are kept); **Remove from Server…**
  takes it back off. The manager's "Installed on" line is the recorded
  install history — evidence of installs the server verified at the time,
  not a live check
- Deleting a key that sessions use warns first; those sessions fall back to
  password login. If credential sync is enabled, the warning also tells you
  that deletion removes the key from every synced device

Older Ed448, ECDSA P-256 and RSA 2048 keys are no longer offered when
generating new keys, but existing keys in those formats still import,
convert and authenticate.

## Credential sync

macOS has two separate sync mechanisms, and MaciTTY keeps them separate:

1. **Sync settings via iCloud** (Pro) uses your private CloudKit database for
   sessions, settings, snippets and trusted host keys. It does **not** carry
   passwords or private-key contents.
2. **Sync SSH Keys and Saved Secrets** (Pro) uses **iCloud Keychain** for
   Key Manager keys, saved SSH login passwords and saved passphrases for
   managed keys.

Both live in **Settings → iCloud Sync**, are off unless you turn them on, and
can be enabled independently. The second switch is shown only when the
build supports credential sync and requires iCloud Keychain to be available
on the devices. Keys used only by file path and saved proxy passwords stay
local.

Because these are Apple's own sync mechanisms, there is no MaciTTY account
and no MaciTTY server in the middle. See
[Privacy &amp; security](privacy.md#icloud-sync) for the storage and privacy
breakdown.

## Host key verification

When an SSH host key is unknown, MaciTTY shows its fingerprint for confirmation. The
dialog offers **Cancel**, **Connect Once** and **Accept**:

- **Accept** trusts the key for future connections and records it in Known
  Hosts
- **Connect Once** uses it for that connection only and never records it
- a server key that *changes* later warns instead of connecting silently —
  the standard SSH trust model

The shield button in the main-window toolbar opens the **Known
Hosts** pane. It lists trusted host keys, filters longer lists, and can
forget a host in one click. With iCloud settings sync enabled, trusted host
keys sync too. Conflicting values from iCloud never overwrite the key already
trusted locally — the pane marks the conflict, and you resolve it by
forgetting the host and reconnecting. Per-session pinned host keys
(**Host keys → Manually configured host keys**) always take precedence.

![Host key verification on first connect](img/auth-hostkey.png)

## Keyboard-interactive &amp; multi-step logins

MaciTTY displays server-supplied keyboard-interactive questions in an
authentication dialog. A single hidden field labelled **Password** or
**Password:** may be eligible for Keychain storage. Multi-field challenges
and other prompts such as one-time codes must be answered interactively.
