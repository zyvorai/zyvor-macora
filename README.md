<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Macora: your Mac's network, made clear. A Mac app, command line tool and terminal workspace.">

<p align="center"><b>One command that names the layer where your network is actually broken.</b></p>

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

<table>
<tr>
<td width="50%" valign="top">

**Diagnose**<br>
Link, router, internet, DNS, HTTPS and path MTU, naming the lowest layer that is really wrong, with what to try. [How it works](docs/DIAGNOSE.md)

</td>
<td width="50%" valign="top">

**Interfaces explained**<br>
Grouped, with each flag, scoped IPv6 address and bridge member in plain words.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Native app**<br>
Live traffic, Wi-Fi, services, diagnostics and a menu bar panel. [Native app](docs/GUIDE.md#native-app)

</td>
<td width="50%" valign="top">

**Command line and TUI**<br>
`json` on every command, shell completions and a full-screen workspace. [Cookbook](docs/GUIDE.md#cli-cookbook)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Read-only by default**<br>
Nothing changes without a preview and an explicit `apply` or authorization dialog.

</td>
<td width="50%" valign="top">

**Share safely**<br>
`redact` masks IP and MAC addresses; it does not anonymize names, SSIDs or proxy settings.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**Local-first**<br>
No telemetry. Network checks run only when you start them.

</td>
</tr>
</table>

## Documentation

| Topic | Pages |
|---|---|
| Start | [Guide](docs/GUIDE.md) · [Wiki](https://github.com/zyvorai/zyvor-macora/wiki) |
| Reference | [Diagnose](docs/DIAGNOSE.md) · [Features](docs/FEATURES.md) · [Interactive](docs/INTERACTIVE.md) |
| Design | [UX notes](docs/UX.md) |
| Project | [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) |

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.
