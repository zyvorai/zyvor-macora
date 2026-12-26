# Changelog

## 0.7.0

### In the app
- **Before → after:** the Configure sheet shows the current value next to the new one before you authorize.
- **Undo and history:** an Undo button and a list of changes, including those made from the terminal.
- **Profiles:** save the current settings, preview and apply a saved set, delete it.

### In the command line tool
- **Network profiles:** `macora net save NAME [SERVICE...]` keeps the current settings in a readable file, without passwords. `net list`, `show-profile`, `diff A [B]`, `use`, `delete`, `export` and `import` work with them, with `json`.
- **`net use NAME`** previews before → after and changes only what differs. `apply` and `apply confirm N` record one history entry, so `net undo apply` reverts the whole switch, including one that stopped part way.
- Imported and hand-edited profiles are checked value by value; one bad line rejects the file.
- **`macora net`** on a terminal opens a guided menu: pick a service and a setting, preview, then apply with a safety timer. Elsewhere it still prints `net show`.
- Shell completion offers profile names, and service names with spaces or a disabled mark now complete correctly in bash and fish.
- A mistyped or incomplete `net` command says how that command is written.
- Undoing an auto-proxy URL that was never set now restores it exactly, not as a blank.

## 0.6.0

The new commands are in the command line tool; the app is unchanged apart from the bundled CLI.

- **`macora net show [SERVICE]`:** address, router, IPv6, DNS, search domains, proxy and MTU for each network service.
- **Before → after:** every configuration preview shows the current value and the new one.
- **Undo:** each `apply` first records how to go back. `macora net history` lists the changes and `macora net undo apply` reverts the last one. Joining a Wi-Fi network cannot be undone, because macOS does not reveal the previous password.
- **`apply confirm 30`:** the old settings return unless you type `keep` within 30 seconds, even if the terminal or SSH session is lost.
- A quick network check runs after `apply` and says when things got worse.
- **More settings under `macora net`:** `ipv6` (automatic, link-local, manual, off), `search` domains, `service on|off`, `order` and `wifi on|off`, all with before → after, `apply confirm` and undo.
- **`net renew SERVICE` and `net flush`:** new DHCP lease and DNS cache flush. Nothing to undo; flushing `mDNSResponder` needs root and MACORA says so instead of running sudo.
- **`macora diagnose fix`:** when a layer is failing and the evidence points at one setting (silent DNS servers, or a broken manual address setup), previews the change as before → after. `diagnose fix apply` applies it with `confirm 30`, then re-checks. Otherwise it says what to do by hand.
- **`macora why HOST`:** one verdict on why a site fails: DNS answer, route (tunnel or not), TCP port 443, certificate and HTTPS timing.
- **`macora cert HOST [port N]`:** expiry, names, issuer chain and verification result.
- **`macora port N`:** which of your processes is using a port.
- `apply` of a DHCP change waits a few seconds for the lease before the network check.
- Fixed: `macora IFACE up|down|mtu N apply` said "Applied" when macOS had refused the change for lack of privileges.
- Fixed: the settings of a disabled network service were not read, so a change to it could not be undone.
- JSON from configuration commands gains `changes`, `undoable` and `history_id`.

## 0.5.2

- **Linux-style views** for people coming from systemd-networkd, iproute2 and systemd-resolved (read-only): `macora links` (`networkctl list` columns IDX LINK TYPE OPERATIONAL SETUP), `macora status [LINK]` (overall state, or one link's addresses, gateway, DNS, speed and counters), `macora ip [addr|link|route|neigh]` (`ip` layout, IPv4 by default, `ipv6`/`all` for more), `macora ss [listening] [tcp|udp] [all]` (`ss` layout). `macora dns` now reads like `resolvectl status` (servers and domains per link); `macora dns raw` keeps the old scutil text. All support `json`, and `links`, `status` and `ip addr|link` work on a saved capture with `from FILE`.
- **Configuration verbs** on a network service: `dhcp`, `static SERVICE IP/PREFIX ROUTER`, `nameservers SERVICE IP... | empty`, `join SSID` (password from `MACORA_WIFI_PASSWORD`) and `proxy SERVICE web|secureweb|socks|auto|off`. They check the service exists, print the exact `networksetup` command and run it only with `apply`; no sudo. Completions for bash, zsh and fish cover them, with service names.
- `macora sockets` waits up to 30 s for `lsof` (it was 5 s, which a busy Mac can exceed), and no longer reports "no sockets" as an error.
- `--apply` is accepted by the new configuration verbs as well as `set`.

## 0.5.1

- Licensed under the Zyvor Production Licence v2.0: free for non-production use, a commercial license is required for production. SPDX headers added to every file.
- `macora list json` prints the interface list as JSON.
- The app's accent colour menu shows coloured swatches.
- The app clears the error banner from a failed baseline import once a later import succeeds.
- Documentation and social cards refreshed; README has upgrade and uninstall steps.
- Release builds notarize and staple the app before it goes into the DMG, so a first launch works offline.
- CI: GitHub retired its macOS 14 hosted runners, so CI now builds on macOS 15 and 26 (native app on 15). It fails if the app or bundled CLI needs anything newer than macOS 14.0, but nothing runs on macOS 14 itself any more.

## 0.5.0

- **`macora init SHELL`**: one line in your shell startup, `eval "$(macora init zsh)"`, sets up completion (`macora init fish | source`, `macora init bash` for the others). In zsh it also shows grey inline suggestions for macora's commands and words (skipped when zsh-autosuggestions is loaded; Right arrow accepts).
- **Richer completion.** zsh shows a description next to every command and completes arguments by context: hostnames after `ping`, `trace`, `resolve` and `to`, files for `snapshot`, `diff` and `from`, interfaces for `explain` and `set`, `up`/`down`/`mtu` after `set IFACE`. fish gets descriptions and the same contexts; bash gets the hostname, file and shell-name contexts.
- **Typo hints.** `macora dia` now answers "Did you mean `diagnose`?" instead of only saying the interface was not found.
- **New commands** (macOS, read-only): `scan` (nearby Wi-Fi networks with channel crowding advice), `apps` (traffic by process via `nettop`), `lan` (devices on your subnet, by ping sweep plus the ARP table), `mtr HOST` (per-hop loss, latency and jitter over `count N` rounds), `lookup HOST [type MX]` (your resolver against 1.1.1.1, 8.8.8.8 and 9.9.9.9), `firewall` (application firewall and pf state) and `throughput HOST` (an iperf3 wrapper). `redact` masks SSIDs and MACs where they appear.
- The Homebrew cask installs the zsh, bash and fish completion files on its own and removes them on uninstall.

## 0.4.1

- Tab completion no longer offers option words after `diagnose to`; the next word is a host (bash, zsh, fish).
- New read-only verification checks of the CLI and of `diagnose` against `ifconfig`, `netstat`, `ping`, `dig`, `curl` and `system_profiler`. The test record now lists every check run on the released artifacts.

## 0.4.0

### diagnose: fixes

- **The MTU check was misleading.** It pinged only the router, so it said "OK" on a network whose real path MTU to the internet is 1480 (measured: 1480-byte packets pass, 1492 and 1500 do not). It now measures the **path** to the internet and reports the number and the usual cause.
- A router that ignores ping no longer fails the run and hides everything above it: it is a warning when traffic flows.
- One blocked probe target (1.1.1.1) no longer decides "the internet is down": three targets, and it fails only if none answers.
- IPv6-only networks no longer fail the link check; the link check follows the default route's adapter, and a tunnel default route (no router address) is information, not a failure.
- DNS is tested against **every configured server** (uncached), compared with 1.1.1.1, plus the system resolver; slow or dead servers are named. IPv6 router addresses with a scope (`fe80::1%en0`) work.
- Contradictory verdicts are gone: findings are ranked (failures before warnings, lowest layer first) with advice and an "also noticed" list.
- `diagnose redact` now works (masks router, local and DNS addresses in text, JSON, Markdown and HTML).
- The ping parser reads jitter (`stddev` for IPv4, `std-dev` for IPv6) and ignores `nan`.

### diagnose: new

- Wi-Fi quality (signal, noise, SNR, band, width, PHY, rate), router and internet jitter, captive-portal detection, an HTTPS timing breakdown (DNS/TCP/TLS/first byte, IPv4 and IPv6), IPv6 reachability, proxy awareness, and route/tunnel information.
- `diagnose to HOST` (why is this site slow?), `quick` (about 2 s), `speed` (Apple's networkQuality, opt-in), `strict` (exit 1 on warnings), `md` and `html` reports, and `count N interval S` to find intermittent problems.
- The app's Diagnostics page shows the new steps, an INFO status, advice, a site field, quick/speed options and a masked "Copy report".
- A full run takes about 8 s: independent probes run in parallel, and the Wi-Fi query (which scans and would distort latency) runs after them. See [docs/DIAGNOSE.md](docs/DIAGNOSE.md).

### Tests

- 100+ new tests (parsers, path-MTU search exact for every MTU 576-1500, ~70 diagnose scenarios, collector replayed against a fake runner, CLI validation, real sockets), 7 new Swift tests, a Rust/Swift contract check for step names and statuses, and mutation checks that found and closed test gaps.

## 0.3.1

### CLI: words, not dashes, and it works like ifconfig

- Options are plain words: `macora en0`, `macora en0 raw`, `macora list up`, `macora report html redact`, `macora watch count 5 json`. `macora en0` shows one interface, `raw` prints ifconfig's own text for it, and `list` prints names in system order, identical to `ifconfig -l`.
- `macora en0 mtu 1400` and `macora en0 up|down` preview the change; add `apply` to run it (ifconfig applies immediately).
- The older `--flag` spellings keep working as undocumented aliases, so scripts and CI do not break. Help, man page, completions and README show only words. Completions now complete interface names.
- The native app calls the CLI with words as well.
- Fix: `raw` on an offline capture no longer prefixes the OFFLINE banner.
- A command wins over leading option words (`macora color always diagnose`), and a name after options is the interface (`macora all en0`).

### Output

- Much more colorful: orange title and idle state, per-group headers, scope and attribute colors, green RX and orange TX totals. Address columns line up, including with `redact` (placeholders are padded). Colors still turn off in pipes and with `NO_COLOR`.
- The collapsed-group hint says `run macora all` instead of a dash flag.

### Packaging

- The pkg installs a `/usr/local/bin/macora` link to the CLI bundled in Macora.app, so `macora` works after installing the app.
- Real `macora` output (with `redact`) is rendered into README screenshots and a typing GIF.


## 0.3.0

### Diagnose

- Add `macora diagnose` and a native "Why is my network slow?" wizard: link, gateway, internet, DNS and MTU checks that stop at the lowest failing layer and explain the result in plain language. `--json` output is structured. Active checks run only when invoked.
- Add `macora ping HOST` and `macora trace HOST` (fixed-path `/sbin/ping` and `/usr/sbin/traceroute`, strict hostname validation).

### CLI and TUI

- Add `--format table|json|ndjson|md|html|prometheus`; `report --format html` writes a standalone, script-free report with light/dark styling; `watch/show --format prometheus` emits scrape-ready text.
- Add `macora completions bash|zsh|fish`, generated from one command table, and a `macora(1)` man page.
- Add `tui --theme default|mono|high-contrast`.

### Native app

- Add a first-run welcome card, per-adapter sparklines, a richer menu-bar panel (rates, diagnosis, copy redacted summary), a keyboard cheat sheet (Cmd-/), an accent color preference and a persistent DEMO/LIVE badge.
- Add Shortcuts actions "Network status" and "Why is my network slow?" (App Intents).
- Fix the export button stretching across the toolbar.

### Project

- Add CI smoke test, release workflow (CLI tarball, DMG, pkg and checksums; signs and notarizes only when Apple secrets exist), Pages workflow, issue/PR templates, Dependabot, Code of Conduct and a Homebrew formula template.
- Fix a Clippy `collapsible_match` lint and a macOS-only PTY test flake (`PENDIN` terminal flag).

### Validation

Run on macOS (Apple silicon): 51 Rust tests, 4 pseudo-terminal tests, rustfmt, Clippy, 27 Swift tests, an app build, packaging (DMG, pkg, tarball, checksums) and a 44-check read-only CLI smoke script. Not run: Intel Macs, notarization, authorized configuration changes, Wi-Fi join/disconnect.

## 0.2.0

### Terminal workspace

- Add `interactive` / `repl`: cached capture, interface focus, quoted arguments, name/address/group search, address-family selection, memory-only history/recall, baseline comparison, local evidence reports and private no-overwrite JSON export.
- Add explicit interface plan/cancel/apply workflow. Offline sessions cannot apply changes; history recall cannot authorize apply; live apply requires exact command confirmation on a terminal and existing privileges.
- Add full-screen `tui`: six pages, arrow/j/k navigation, detail, topology, diagnostics, drift, palette, filtering, favorites, sorting, pause/resume, manual refresh, masking and traffic sparklines when counters exist.
- Add terminal state restoration on normal exit, handled Ctrl-C/Ctrl-D and Rust unwinding, plus four pseudo-terminal acceptance tests.
- Add `topology`, `report` and explicit `resolve HOST` CLI commands.

### Native workspace

- Replace the overview tile grid with a Nuvora-inspired hero, connection stage and metric band; introduce consistent light/dark tokens and hairline surfaces.
- Add a fuzzy command palette (Cmd-K), keyboard selection and page/action routing.
- Add persistent appearance/density/refresh/masking preferences and pinned-interface ordering.
- Add a menu bar view with ongoing collection, adapter state, traffic rates, pause/resume and reopening the workspace.
- Add observed bridge topology, JSON baseline import, field-by-field configuration comparison and an in-memory timeline capped at 200 events.
- Add explicit TCP, subnet, DNS and evidence-report tools, plus an investigation guide.
- Validate imported inventory uniqueness/size, preserve action failures separately from refresh errors, and fix redaction of demo exports.

### Validation

40 Rust tests and four pseudo-terminal tests run locally. Rustfmt, Clippy and release compilation run locally. 19 native test methods are supplied; Swift syntax is checked across 16 files. Native compilation, hardware workflows and authorization are still pending a Mac run.

## 0.1.0

Initial Mac-only Rust CLI and SwiftUI project, interface parsing, live counters, Wi-Fi, configuration previews and Apache 2.0 licensing.
