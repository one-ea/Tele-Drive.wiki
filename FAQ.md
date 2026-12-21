# FAQ

## Can I download an installer?

Not yet. Public releases currently contain source archives only. Follow [Build from source](Build-from-Source) to create local packages. Public binary distribution still needs final dependency-license review and a trusted Windows code-signing certificate.

## Does the app need WinFsp?

Only drive-letter mounting needs WinFsp. Install it separately from <https://winfsp.dev/>. Tele-Drive does not bundle or install it. Uploads, downloads, previews, sync and the CLI's non-mount workflows do not require WinFsp.

## Why does sign-in report a missing Visual C++ runtime?

TDLib needs Microsoft Visual C++ 2015–2022 Redistributable (x64). Tele-Drive does not redistribute its runtime DLLs. Install the x64 package from Microsoft's official page linked by the app, then retry sign-in.

## Where does the portable app store files?

The executable can live in any folder, but the repository defaults to `%APPDATA%\com.teledrive.desktop\repository`. Download cache, staged writes and recycle-bin retention also use local disk space. Use the maintenance controls in Settings; do not manually remove `staging/` while work may be pending.

## Does writing to the mounted drive upload immediately?

No. Explorer writes enter local staging first. Unmount the drive, then choose **Upload to space**. The mount holds the repository lock while active.

## What do the passphrases protect?

The local session passphrase protects the TDLib session database. Telegram's two-step password protects the Telegram account. The vault passphrase protects locally managed encryption material and encrypted file workflows. The app does not store the session passphrase in UI settings. Keep vault recovery material separately.

## How do I report a security issue?

Use [GitHub private vulnerability reporting](https://github.com/one-ea/Tele-Drive/security/advisories/new) and follow the [security policy](https://github.com/one-ea/Tele-Drive/blob/main/SECURITY.md). Do not include credentials, sessions, QR codes, private files or raw database/log files in public issues.

## Where is the full technical documentation?

Use the Wiki sidebar for [Development](Development), [Architecture](Architecture), [Validation](Validation), [Native distribution](Native-Distribution) and other project references.
