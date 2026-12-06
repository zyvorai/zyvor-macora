# Contributing

Thanks for your interest in MACORA. MACORA is commercially licensed under the Zyvor Production Licence v2.0 (see [LICENSE](LICENSE)). This repository holds the documentation, website and release information, not the product's source code.

## Contributing to MACORA

Contributions to the product are made by contacting Zyvor AI Labs at [sales@zyvor.dev](mailto:sales@zyvor.dev), as the licence provides. Please get in touch before sending any work, so the terms are agreed first. Unsolicited pull requests against the product cannot be accepted.

## Bug reports, feature requests and documentation fixes

- **Bugs and ideas:** [open an issue](https://github.com/zyvorai/zyvor-macora/issues/new/choose). Include your macOS version and chip, the output of `macora version`, and the commands you ran. Redact IPs, MACs and SSIDs first (`macora diagnose redact md`) and never paste a Wi-Fi password.
- **Documentation and website typos:** an issue describing the fix is enough.
- **Security vulnerabilities:** report privately, see [SECURITY.md](SECURITY.md). Do not open a public issue.

## Principles we hold the product to

- **Read-only by default.** Monitoring and diagnostics never change settings. Anything that mutates needs a preview and explicit authorization.
- **Honest output.** Missing counters stay "unavailable", and VPN ownership or internet health is never claimed from interface state alone.
- **Local-first.** No telemetry.
