# Proxies &amp; tunnels

The **Jump Host** card, **Proxy** pane and **Tunnels** pane cover everything
between your Mac and the target: bastions, corporate proxies, and SSH port
forwarding.

## Jump hosts

For the common "connect through a bastion" case, an SSH session's editor has a
dedicated **Jump Host** card. Its **Connect via** picker lists your other saved
SSH sessions — no retyping the hop's address or credentials, and a session
can't pick itself. MaciTTY connects through that session first, equivalent to
OpenSSH's `ProxyJump`.

The jump session's own jump-host and proxy settings deliberately do **not**
chain through it. For sessions [imported from `~/.ssh/config`](sessions.md#importing-ssh-config),
a `ProxyJump` hop becomes this picker when it names an imported or existing
session; otherwise the hop is carried into the Proxy pane where possible.

## Proxy types

The Proxy pane's **Proxy type** setting:

| Type | Use |
|---|---|
| SOCKS 4 / SOCKS 5 | Classic SOCKS proxies |
| HTTP CONNECT | Corporate web proxies that allow CONNECT |
| Telnet | Proxies spoken to with a Telnet command |
| Local command | Any local program as transport — e.g. `nc`, `corkscrew` (**direct download only** — the App Store sandbox can't spawn it) |
| SSH to proxy and use port forwarding | SSH proxy using port forwarding |
| SSH to proxy and execute a command | SSH proxy running a command |
| SSH to proxy and invoke a subsystem | SSH proxy running a subsystem |

The pane also has proxy host/port, **Exclude hosts/IPs** for hosts that should
bypass the proxy, **Do DNS name lookup at proxy end**, and the username/command fields the
chosen type needs. Proxy passwords can be saved in the Keychain, but they stay
local even when [iCloud Keychain credential sync](authentication.md#credential-sync)
is enabled.

![The proxy settings pane](img/proxies-pane.png)

## Port forwarding

The **Tunnels** pane's forwarding table adds rows of:

- **Local** — listen locally, forward to a host the *server* can reach
- **Remote** — listen on the server, forward back to your side
- **Dynamic** — a local SOCKS proxy tunnelled over the connection

Local and remote rows take a source port (optionally with a bind address) and a
destination `host:port`; dynamic rows need only the local source port. Forwards
start with the connection and live as long as it does. Separate switches control
whether local or remote forwardings accept connections from other hosts.

![The port-forwarding table](img/proxies-tunnels.png)

## Other forwarding

Each lives on its own settings pane:

- **Agent forwarding** — **Allow agent forwarding** on the Authentication
  pane exposes your local `ssh-agent` to the remote. Direct download only;
  the App Store sandbox has no agent socket.
- **X11 forwarding** — the **X11** pane. Direct download only; the sandboxed
  build has no X display to forward to.
- **GSSAPI credential forwarding** — the **GSSAPI** pane; delegates your
  Kerberos ticket. The whole GSSAPI pane is direct-download only because the
  sandbox can't reach the required Kerberos services.

Two keepalive kinds keep idle connections alive through NATs and firewalls:
**Seconds between keepalives (0 to turn off)** in the **Session** card on
**General** (60 seconds by default), and **Enable TCP keepalives** on the
**Connection** pane (on by default).
