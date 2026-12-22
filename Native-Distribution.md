# Native dependencies and distribution

Public Releases currently contain source archives only. Locally built installers and executables are not published pending final dependency-license review and trusted Windows code signing.

**Language:** English · [简体中文](原生依赖与分发)

## Runtime dependencies

- **TDLib 1.8.61**, OpenSSL and zlib runtime files are staged from pinned local build inputs.
- **Microsoft Visual C++ Redistributable (x64)** is required by TDLib and is not bundled; the app reminds users to install it from Microsoft.
- **WinFsp** is optional for drive mounting and is not bundled or installed by Tele-Drive. The app links to <https://winfsp.dev/>.
- **WebView2 Runtime** is required by the desktop shell. The installer may use Tauri's download bootstrapper when it is missing.
- **libclang** is a build-time dependency and is not included in application packages.

## Signing and publication

Local self-signed Authenticode is only for testing on machines that explicitly trust the certificate. It does not establish publisher trust for public users. A public binary release needs a trusted signing identity, dependency-license review, source correspondence, checksums and update-manifest verification.

See [Native dependencies and distribution review（中文）](原生依赖与分发) and the repository [third-party notices](https://github.com/one-ea/Tele-Drive/blob/main/docs/THIRD-PARTY-NOTICES.md).
