# Tele-Drive

A Windows desktop file space backed by a private Telegram supergroup.

Tele-Drive organizes forum topics as folders, with a desktop file manager, resumable transfers, optional client-side encryption, sync and backup workflows, and optional WinFsp drive mounting. The project is built with Rust, Tauri 2 and TypeScript under GPL-3.0-only.

> **Public status:** the latest source snapshot is 0.1.17. GitHub Releases currently contain source archives only; installers and executables are not published. Local self-signed builds are for testing on machines that explicitly trust the certificate.

## Choose your route

| You are here to… | Start here |
| --- | --- |
| See whether a download is available | [Release status and requirements](https://github.com/one-ea/Tele-Drive#project-status). There is no public installer yet. |
| Build and run it locally | [Build from source](Build-from-Source), then [FAQ](FAQ) for common runtime questions. |
| Understand what it does and where data goes | [Product scope](Product) and [Risk warnings](Risk-Warnings). |
| Contribute code or report a problem | [Contributing](https://github.com/one-ea/Tele-Drive/blob/main/CONTRIBUTING.md), [Issues](https://github.com/one-ea/Tele-Drive/issues/new/choose) and [Security policy](https://github.com/one-ea/Tele-Drive/blob/main/SECURITY.md). |

## What the app does

| Need | Tele-Drive behavior | Read next |
| --- | --- | --- |
| Organize Telegram files | Private forum topics map to folders in the desktop app | [Product](Product) |
| Transfer and verify content | Resumable chunk transfers, receipts, local staging and download checks | [Architecture](Architecture) · [Validation](Validation) |
| Keep an independent working copy | Backup, mirror, two-way sync, conflict records and snapshots | [Product](Product) · [Risk warnings](Risk-Warnings) |
| Protect files locally | Optional client-side encryption and vault; recovery material remains the user's responsibility | [Risk warnings](Risk-Warnings) |
| Work from Explorer | Optional WinFsp drive; writes stay local until explicitly uploaded | [FAQ](FAQ) · [Native distribution](Native-Distribution) |

## Project documentation

- **Practical:** [Build from source](Build-from-Source) · [FAQ](FAQ) · [Risk warnings](Risk-Warnings) · [Validation](Validation)
- **Project design:** [Product](Product) · [Architecture](Architecture) · [Interface design](Design) · [Languages](I18N)
- **Maintenance:** [Development reference](Development) · [Native distribution](Native-Distribution) · [Roadmap](Roadmap) · [References](References)

## Project links

- [Source repository](https://github.com/one-ea/Tele-Drive)
- [Releases](https://github.com/one-ea/Tele-Drive/releases)
- [Issues and feature requests](https://github.com/one-ea/Tele-Drive/issues/new/choose)
- [Private security reporting](https://github.com/one-ea/Tele-Drive/security/advisories/new)
- [Security policy](https://github.com/one-ea/Tele-Drive/blob/main/SECURITY.md)
- [Code of conduct](https://github.com/one-ea/Tele-Drive/blob/main/CODE_OF_CONDUCT.md)
- [Changelog](https://github.com/one-ea/Tele-Drive/blob/main/CHANGELOG.md)

---

## English

Tele-Drive turns forum topics in a private Telegram supergroup into a Windows desktop file space. It combines a desktop file manager, resumable transfers, optional client-side encryption, sync and backup workflows, and optional WinFsp drive mounting. It is built with Rust, Tauri 2 and TypeScript under GPL-3.0-only.

**Public status:** version 0.1.17 is available as source only. No installer or executable is published. Self-signed local builds are only for machines that explicitly trust the certificate.

- **Use it:** start with the [README](https://github.com/one-ea/Tele-Drive/blob/main/README.md); review [Risk warnings](Risk-Warnings) before encryption, sync deletion or mounting.
- **Build it:** follow [Build from source](Build-from-Source), then consult the [Development reference](Development).
- **Understand it:** see [Product](Product), [Architecture](Architecture), [Design](Design), [I18N](I18N), [Native-Distribution](Native-Distribution), [Validation](Validation), [Roadmap](Roadmap) and [References](References).
- **Contribute:** read [Contributing](https://github.com/one-ea/Tele-Drive/blob/main/CONTRIBUTING.md) and the [Code of Conduct](https://github.com/one-ea/Tele-Drive/blob/main/CODE_OF_CONDUCT.md).
