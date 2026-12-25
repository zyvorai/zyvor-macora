<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/macora-banner-dark.png">
  <img src="docs/social/macora-banner-light.png" width="840" alt="Macora: your Mac's network, made clear. A Mac app, command line tool and terminal workspace.">
</picture>

[![Release](https://img.shields.io/github/v/release/zyvorai/zyvor-macora?label=release&color=0071e3)](https://github.com/zyvorai/zyvor-macora/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Download](https://github.com/zyvorai/zyvor-macora/releases/latest) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/zyvor-macora/) &nbsp;·&nbsp; [Guide](docs/GUIDE.md) &nbsp;·&nbsp; [Client overview (PDF)](docs/MACORA-Client-Overview.pdf)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ux/native-dark-overview.png">
  <img alt="The Overview of the native app, showing simulated demo data." src="docs/ux/native-light-overview.png">
</picture>

*The screenshot is a real capture of the app running its built-in **simulated demo data** (`--demo`).*

<a id="install"></a>

## Quickstart

Needs macOS 14 or later on Apple silicon. Intel Macs are not verified.

```sh
brew install --cask zyvorai/tap/macora   # MACORA.app and `macora` on your PATH
brew install zyvorai/tap/macora          # or the command line tool only
```

Install one or the other. Or download the notarized DMG or pkg from the [latest release](https://github.com/zyvorai/zyvor-macora/releases/latest). Then:

```sh
macora diagnose                           # why is my network slow?
macora tui                                # full-screen workspace
```

Homebrew tap trust, checksums, the CLI tarball, shell setup and uninstall: [Install](docs/GUIDE.md#install).

## What you get

| Feature | What it does |
|---|---|
| **Diagnose** | Link, router, internet, DNS, HTTPS and path MTU, naming the lowest layer that is really wrong, with what to try. [How it works](docs/DIAGNOSE.md) |
| **Interfaces explained** | Grouped, with each flag, scoped IPv6 address and bridge member in plain words. |
| **Native app** | Live traffic, Wi-Fi, services, diagnostics and a menu bar panel. [Native app](docs/GUIDE.md#native-app) |
| **Command line and TUI** | `json` on every command, shell completions and a full-screen workspace. [Cookbook](docs/GUIDE.md#cli-cookbook) |
| **Read-only by default** | Nothing changes without a preview and an explicit `apply` or authorization dialog. |
| **Share safely** | `redact` masks IP and MAC addresses; it does not anonymize names, SSIDs or proxy settings. |
| **Local-first** | No telemetry. Network checks run only when you start them. |

## Documentation

| Topic | Pages |
|---|---|
| Start | [Guide](docs/GUIDE.md) · [Wiki](https://github.com/zyvorai/zyvor-macora/wiki) |
| Reference | [Diagnose](docs/DIAGNOSE.md) · [Features](docs/FEATURES.md) · [Interactive](docs/INTERACTIVE.md) |
| Design | [UX notes](docs/UX.md) |
| Project | [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) |

## Support

It is free to evaluate for 60 days (no production use), and free for your own internal operations on up to 3 devices, production included, under the [Free Use Addendum](FREE-USE-ADDENDUM.md). Other use needs a commercial license (sales@zyvor.dev). The terms are the Zyvor Production Licence v2.0. Separately, if it helps you, you can donate any amount you like, from INR 1 up. Suggested: INR 999 (about US$10), INR 2,999 (about US$30) or **INR 9,999 (about US$100)**: by UPI, card or netbanking at <https://rzp.io/rzp/utwdYh3> (Razorpay; international cards work too). A donation is voluntary and supports development and maintenance. It is not a purchase: it buys no support, SLA, features, priority or license, and it is not tax-deductible (Zyvor AI Labs Private Limited is a company, not a charity). Support contracts are separate: [sales@zyvor.dev](mailto:sales@zyvor.dev).

## License

**Free, with no order** ([Macora Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.

Copyright 2026 Zyvor AI Labs. Licensed under the **[Zyvor Production Licence v2.0](LICENSE)** (SPDX `LicenseRef-Zyvor-Production-2.0`, also in [LICENSES/](LICENSES/LicenseRef-Zyvor-Production-2.0.txt)), covering the app and the command line tool. See [NOTICE](NOTICE).

- Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed.
- **Production use beyond 3 nodes (see the [Free Use Addendum](FREE-USE-ADDENDUM.md)) needs a paid Order** from Zyvor AI Labs Private Limited. Buy / get a quote: [zyvor.dev/buy](https://zyvor.dev/buy) · [sales@zyvor.dev](mailto:sales@zyvor.dev).
