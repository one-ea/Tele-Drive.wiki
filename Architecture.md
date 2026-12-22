# Architecture

Tele-Drive is a Windows desktop application with a shared Rust core and CLI services. This page summarizes the current design; the Chinese [架构参考](架构) contains the full implementation notes.

**Language:** English · [简体中文](架构)

## Components

- `crates/core` owns the local repository, SQLite schema, content blocks, staging, encryption, backups, sync planning and recovery.
- `crates/cli` integrates TDLib, Telegram transfers, durable jobs, sync execution, recovery and command-line workflows.
- `src-tauri` hosts the desktop state, IPC commands, tray behavior, Windows integration and optional WinFsp mount lifecycle.
- `src` implements the TypeScript desktop UI, localization, settings and design tokens.

## Data boundaries

Mounted-drive writes go to local staging first. The mount holds an exclusive repository lock; unmount before uploading, syncing or running maintenance. Client-side encryption is optional. Telegram account access and remote retention remain controlled by Telegram and the account owner.

## Constraints

The supported desktop target is Windows 10/11 x64. WebView2 is required by the desktop shell. WinFsp is optional and installed separately. Local tests and CI do not prove clean-machine installation, live-account behavior or long-duration scheduling.
