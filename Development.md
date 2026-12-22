# Development reference

Use [Build from source](Build-from-Source) for a concise setup and local packaging path. This page is a task-oriented index; the detailed implementation reference is [开发与运行（中文）](开发参考).

**Language:** English · [简体中文](开发参考)

## Repository map

- `crates/core`: local storage, schema, staging, encryption, sync, backup and recovery.
- `crates/cli`: CLI commands, TDLib/Telegram operations, transfer jobs and shared desktop services.
- `src-tauri`: Tauri commands, desktop app state, tray, mount and Windows integration.
- `src`: TypeScript UI, translations and CSS tokens.
- `.github/workflows/ci.yml`: Windows CI for formatting, tests, Clippy, frontend and UI checks.

## Checks

```powershell
cargo fmt --all -- --check
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
npm run build
npm run test:ui
git diff --check
```

Set `LIBCLANG_PATH` after running `scripts/setup-native.ps1`. UI tests mock Tauri IPC; they do not exercise Telegram accounts, real file writes or WinFsp installation. See [Validation](Validation) for remaining manual checks.

## Build and signing

Build local packages with `scripts/package-release.ps1`. The `-SelfSign` option is for local Authenticode testing only; it does not create public Windows trust. Keep the Ed25519 release private key and certificate private key out of Git. See [Build from source](Build-from-Source) and [Native distribution](Native-Distribution).
