# CLI Guide

Commands and options are **plain words**, not dashes: `macora report html redact`, not `--html --redact`. (The old `--flag` spellings still work in scripts.) Colour turns off in pipes and with `NO_COLOR`; `color always` or `color never` overrides.

## Coming from ifconfig

| You type | Macora equivalent | Notes |
| --- | --- | --- |
| `ifconfig -l` | `macora list` | Same names in the same order. `list up` / `list down` filter. |
| `ifconfig -a` | `macora raw` | `ifconfig`'s own text. Identical apart from MAC lines. |
| `ifconfig en0` | `macora en0 raw` | One interface, original text. |
| (no equivalent) | `macora en0` | Same interface, explained in words. |
| `ifconfig en0 mtu 1400` | `sudo macora en0 mtu 1400 apply` | Without `apply` it only previews. |

## Everyday commands

```sh
macora                         # connected adapters first, system groups collapsed
macora all                     # everything, including tunnels and loopback
macora explain en0             # flags, IPv6 and role in plain words
macora doctor                  # local findings, no network traffic
macora diagnose                # why is my network slow?  (see Diagnose Guide)
macora ping 1.1.1.1 count 5
macora trace example.com
macora resolve example.com
macora probe 1.1.1.1:443 timeout 1500
macora subnet 192.168.1.8/24
macora routes | dns | wifi | services | neighbors | sockets | path | topology
macora tui                     # full-screen workspace; / search, : palette, ? help
```

## More diagnostics (0.5.0)

```sh
macora scan                    # nearby Wi-Fi networks, channel crowding, quieter-channel hint
macora apps interval 3         # traffic by process
macora lan                     # devices answering on your subnet (pings up to a /22)
macora mtr 1.1.1.1 count 20    # per-hop loss, latency and jitter
macora lookup github.com type MX   # your resolver vs 1.1.1.1, 8.8.8.8 and 9.9.9.9
macora firewall                # application firewall and pf state (read-only)
macora throughput HOST         # LAN speed to `iperf3 -s` on another machine (brew install iperf3)
```

`scan` needs Location Services to allow your terminal before macOS shows other networks. `lan` only pings addresses; run it on networks you manage. If macOS does not show the ARP table to the terminal, `lan` still lists devices that answer but leaves the MAC column empty.

## One site, one certificate, one port

```sh
macora why github.com                  # DNS, route/VPN, port 443, certificate, HTTPS timing, one verdict
macora why github.com redact json      # for a bug report: addresses masked
macora cert example.com                # expiry, names, chain as sent, verification
macora cert mail.example.com port 993  # any TLS port
macora port 3000                       # which of your processes is using it
```

- `why` and `cert` connect to the site when you run them. `why` exits 1 when a layer fails, `cert` when the certificate is expired or rejected.
- `why` reports a configured system proxy but does not send its checks through it, so a browser can behave differently.
- Verification is what `/usr/bin/curl` on this Mac concludes; the OpenSSL return code (checked against `/etc/ssl/cert.pem`) is shown beside it. STARTTLS ports (25, 587) are not supported.
- `port` sees only your own user's processes. If something else is listening on localhost, it says so without naming it.

## Shell setup

`eval "$(macora init zsh)"` in `~/.zshrc` turns on completion with descriptions and grey inline suggestions (`macora init bash`, `macora init fish | source` for the others). The Homebrew cask installs the completion files by itself.

## Words you can add

`all` · `up` / `down` · `compact` · `ipv4` / `ipv6` · `raw` · `json` · `redact` · `html` / `md` / `prometheus` · `from FILE` · `interface NAME` · `group NAME` · `count N` · `interval SECONDS` · `timeout MS` · `theme NAME` · `color MODE` · `apply` · `type RECORD` (lookup)

`macora help` lists them all; `man macora` has the full page.

## Reports, history and automation

```sh
macora report html redact > report.html     # shareable, addresses masked
macora snapshot before.macora               # private capture (mode 0600), never overwrites
macora diff before.macora after.macora redact
macora all from before.macora               # inspect a capture offline
macora watch count 10 interval 1 json       # NDJSON frames with counters and rates
macora watch prometheus                     # text exposition for scraping
macora completions zsh > ~/.zsh/completions/_macora    # also bash, fish
```

## Changing settings is always a two-step

`macora en0 mtu 1400` prints a preview and changes nothing. Add `apply` (and administrator rights) to run it. The device may still refuse; the error is shown, never hidden.

## Safe changes

```sh
macora net show                      # every service: address, router, DNS, search, proxy, MTU
macora net show Wi-Fi json           # one service, for scripts; add redact to hide addresses
macora nameservers Wi-Fi 1.1.1.1     # preview shows before → after
macora static Wi-Fi 192.168.1.50/24 192.168.1.1 apply confirm 30
macora net history                   # what was applied from the command line
macora net undo                      # preview of the way back
macora net undo apply                # go back
```

- `apply` records how to go back **before** it changes anything, then runs a quick network check and says when things got worse.
- `apply confirm 30` (5 to 600 seconds) puts the old settings back unless you type `keep`. A separate helper process does this, so it still happens if the terminal or SSH session is lost. It cannot run while the Mac is asleep or if the Mac restarts.
- `net undo apply` reverts the newest change that has not been undone; run it again for the one before.
- **Cannot be undone:** joining a Wi-Fi network (macOS does not reveal the previous password) and replacing a proxy that uses a password. `confirm` is refused for these.
- `net history` covers changes made by the command line, not the app or System Settings. It is kept in `~/Library/Application Support/Macora/history`, readable only by you, without passwords.

### IPv6, search domains, services, order and Wi-Fi

```sh
macora net ipv6 Wi-Fi                        # show the mode: Automatic, LinkLocal, Manual or Off
macora net ipv6 Wi-Fi manual 2001:db8::5/64 2001:db8::1
macora net search Wi-Fi corp.example lab.example     # or: empty
macora net service "Thunderbolt Bridge" off
macora net order                             # show the priority order
macora net order Ethernet Wi-Fi              # these two first, the rest as before
macora net wifi off apply confirm 30         # back on unless you type keep
```

Each one previews, applies with `apply`, supports `confirm` and is undone with `net undo apply`. Turning off a service or Wi-Fi, or reordering services, can cut a remote session; use `confirm`.

### Renew and flush

```sh
macora net renew Wi-Fi apply                 # select DHCP again, keeping any client ID
macora net flush apply                       # flush the DNS caches
```

These change no setting, so there is nothing to undo and nothing is added to the history. `net flush` can clear the directory cache as you; telling `mDNSResponder` needs root. MACORA never runs sudo: it reports that the step was skipped and prints the command.

### Profiles

```sh
macora net save home                          # every service, as set now
macora net save office Wi-Fi Ethernet         # only these
macora net list
macora net show-profile office
macora net diff office                        # what differs from this Mac
macora net diff home office                   # one profile against another
macora net use office                         # preview, before → after
macora net use office apply confirm 30        # switch; back again unless you type keep
macora net undo apply                         # revert the whole switch
macora net export office > office.profile
macora net import office.profile as work
macora net delete work
```

A profile is one text file, `NAME.profile`, in `~/Library/Application Support/Macora/profiles` (`MACORA_PROFILE_DIR` overrides it; with only `MACORA_STATE_DIR` set it is `profiles` inside that). You can edit it:

```text
macora-profile 1

[service Wi-Fi]
enabled = on
ipv4 = manual 192.168.1.50 255.255.255.0 192.168.1.1
ipv6 = automatic
dns = 1.1.1.1 9.9.9.9
search = corp.example
web-proxy = proxy.example 3128
secure-web-proxy = off
socks-proxy = off
auto-proxy = off
```

| Setting | Values |
| --- | --- |
| `enabled` | `on`, `off` |
| `ipv4` | `dhcp [CLIENT-ID]`, `manual IP MASK ROUTER`, `bootp`, `dhcp-router IP` |
| `ipv6` | `automatic`, `off`, `linklocal`, `manual ADDRESS PREFIX ROUTER` |
| `dns` | `automatic`, or up to 16 addresses |
| `search` | `none`, or up to 16 domains |
| `web-proxy`, `secure-web-proxy`, `socks-proxy` | `off`, `HOST PORT` |
| `auto-proxy` | `off`, or an `http://`, `https://` or `file://` URL |

- A setting that is not listed is left as it is. A service this Mac does not have is skipped and named.
- Profiles hold no passwords, and no user name in a proxy host or URL. Replacing a proxy that uses a password cannot be undone; the preview says so, `confirm` is refused, and `net undo apply` puts back the rest.
- Service order, Wi-Fi power and Wi-Fi networks are not part of a profile.
- A file is checked value by value before it is used; one unknown or bad line rejects all of it. Read a profile from someone else with `net use NAME` before applying it: a valid proxy or DNS server can still be a hostile one.

### Guided menu

`macora net` on a terminal lists the services, shows the one you pick, asks for a setting and a value, previews the change and asks before applying. A change that can be undone is applied with a 30 second `keep` timer. When input or output is not a terminal, `macora net` prints `net show` as before.

## Diagnose and fix

```sh
macora diagnose fix                  # what would change, as before → after
macora diagnose fix apply            # apply, check, keep or revert, then re-check
macora diagnose fix apply confirm 60 # a longer wait before reverting (5..600)
```

A change is offered only when a layer is failing and the evidence points at one setting:

| Evidence | Offered change |
| --- | --- |
| Names do not resolve, every configured DNS server is silent, `1.1.1.1` answers and the internet is reachable by address | DNS servers → `1.1.1.1` |
| Address set by hand, nothing on the internet is reachable, and the router is silent or outside the subnet | IPv4 → DHCP |

Everything else (cable or Wi-Fi off, sign-in page, VPN, ISP outage, DHCP not answering, warnings such as a low path MTU) gets advice to follow by hand. `apply` needs you to type `keep`, so it cannot run with `json` or `redact`. `macora net undo apply` reverts a kept fix.

## What redaction does and does not do

`redact` masks IP and MAC addresses that are in the interface model. It does not anonymise interface labels, service names, SSIDs, proxy settings or text you copy yourself. Raw captures and full exports are deliberately left unredacted.
