# Tele-Drive

A Windows desktop file space backed by a private Telegram supergroup.

Tele-Drive maps forum topics to folders and provides a desktop file manager, resumable transfers, optional client-side encryption, sync and backup workflows, and optional WinFsp drive mounting. It is built with Rust, Tauri 2 and TypeScript under GPL-3.0-only.

> **Public status:** the latest source snapshot is 0.1.17. GitHub Releases contain source archives only; there is no public installer or executable. Local self-signed builds are for testing on machines that explicitly trust the certificate.

**Language:** English · [简体中文](首页)

## Choose your route

| Goal | Start here |
| --- | --- |
| Check download status and requirements | [README](https://github.com/one-ea/Tele-Drive) |
| Build and run locally | [Build from source](源码构建) |
| Fix missing runtimes or common issues | [FAQ](常见问题) |
| Understand data flow and risk | [Product](产品范围) · [Risk warnings](风险提示) |
| Explore architecture and UI design | [Architecture](架构) · [Design](界面设计) |
| Contribute or report a problem | [Contributing](https://github.com/one-ea/Tele-Drive/blob/main/CONTRIBUTING.md) · [Issues](https://github.com/one-ea/Tele-Drive/issues/new/choose) |
| Report a vulnerability privately | [Security policy](https://github.com/one-ea/Tele-Drive/blob/main/SECURITY.md) |

## Feature map

| Area | Behavior | Guide |
| --- | --- | --- |
| File space | Private forum topics map to folders in the desktop app | [Product](产品范围) |
| Transfers | Resumable chunks, receipts, local staging and download verification | [Architecture](架构) · [Validation](验证范围) |
| Sync and recovery | Backup, mirror, two-way sync, snapshots, audit and recovery packages | [Product](产品范围) · [Risk warnings](风险提示) |
| Encryption | Optional client-side encryption, vault and recovery material | [Risk warnings](风险提示) |
| Drive mounting | Optional WinFsp drive; writes remain local until uploaded | [FAQ](常见问题) · [Native distribution](原生依赖与分发) |
| Build and test | Rust, Tauri, TypeScript, native dependencies and local signing | [Build from source](源码构建) · [Development reference](开发参考) |

## Documentation

- **How-to:** [Build from source](源码构建) · [FAQ](常见问题) · [Risk warnings](风险提示) · [Validation](验证范围)
- **Project:** [Product](产品范围) · [Architecture](架构) · [Design](界面设计) · [Languages](多语言)
- **Maintenance:** [Development reference](开发参考) · [Native distribution](原生依赖与分发) · [Roadmap](路线图) · [References](参考资料)
- **简体中文:** open [首页](首页) and choose the Chinese page for each topic.

## Project links

[Repository](https://github.com/one-ea/Tele-Drive) · [Releases](https://github.com/one-ea/Tele-Drive/releases) · [Changelog](https://github.com/one-ea/Tele-Drive/blob/main/CHANGELOG.md) · [Code of conduct](https://github.com/one-ea/Tele-Drive/blob/main/CODE_OF_CONDUCT.md)
