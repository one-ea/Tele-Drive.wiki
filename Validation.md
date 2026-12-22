# Validation

Automated checks and live-system tests cover different risks. CI runs Windows formatting, Rust workspace tests and Clippy, frontend build and mocked Playwright UI tests.

**Language:** English · [简体中文](验证范围)

## Current baseline

The documented local baseline for source snapshot 0.1.17 is Rust 238 passed / 6 ignored and UI 6 passed. UI tests mock Tauri IPC; they do not sign in to Telegram, install drivers or operate real repositories.

## Manual checks still needed

- First install on clean Windows, including WebView2 and VC++ runtime prompts
- WinFsp install and drive behavior in an isolated environment
- Live Telegram sign-in, transfer, rate limits, account access changes and recovery
- Long-running scheduled sync over sleep, restart and network loss
- Independent restore of file content and recovery material

The 0.1.17 local package used a self-signed Authenticode certificate. Its `Valid` status applies only where that certificate is explicitly trusted. This is not public publisher trust.
