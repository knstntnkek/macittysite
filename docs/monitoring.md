# Server monitoring

Opt in per SSH server and its live vitals render right in its sidebar row —
**CPU, memory, disk and load** — without opening a terminal or a separate
dashboard.

![Live metrics in the sidebar](img/monitoring-sidebar.png)

## Enabling it

Monitoring is off by default. In a saved SSH session's settings, open
**Monitoring** and turn on **Monitor this server**, or right-click the saved
session and choose **Enable monitor**. The monitor needs an SSH remote shell;
it does not support Telnet, Rlogin, raw TCP, serial or local shells.

A monitor logs in non-interactively over its own background SSH connection.
That means authentication must be hands-off: a saved Keychain password, an
unencrypted key, or a key whose passphrase is saved. On the direct download,
ssh-agent can also authenticate if it needs no interaction. Using a saved
Keychain secret may require unlocking saved credentials. Unknown or changed
host keys are never auto-accepted — verify and accept the key in an
interactive connection first. Up to **10** monitors run at once; additional
enabled monitors show `queued` until a slot frees.

## What you see

Tick which metrics to show — CPU, memory and disk are on by default, load
is off:

- **CPU** — current utilisation, calculated from successive samples
- **Memory** — usage of system RAM
- **Disk** — usage of the **Disk mount** you set (`/` by default)
- **Load** — system load average

The polling script reads Linux `/proc` counters for CPU, memory and load and
uses `df` for disk. A server without the expected `/proc` interface shows
`no /proc`.

CPU, memory and disk percentages turn **amber at 75%** and **red at 90%**.
The row's monitor indicator turns amber when any enabled percentage crosses
the warn line.
Other states are spelled out in the row: `connecting…`, `unreachable`,
`needs saved password`, `host key unknown — connect once`, or `queued`.

![Monitor settings and the interval picker](img/monitoring-settings.png)

## Poll interval

**Refresh every** picks how often metrics refresh — **15 s**, **30 s**,
**60 s** (the default), **2 m** or **5 m** — snappier polling for a server
you're actively watching, slower for a fleet.

Each monitor is a separate helper running a small shell loop; there's no
agent to install and no terminal needs to stay open. The monitor deliberately
clears port forwardings and session logging for its own connection so it can't
race the real session's listeners or pollute its log.
