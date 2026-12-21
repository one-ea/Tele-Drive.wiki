# Build from source

This guide builds the current Windows desktop app, portable package and CLI from a source checkout. It does not download a prebuilt binary.

## Requirements

- Windows 10/11 x64
- Git, Node.js with npm, Rust 1.89+ using the MSVC toolchain
- Visual Studio C++ Build Tools
- WebView2 for running the desktop shell
- WinFsp only if you build or run drive-mount functionality

## Prepare dependencies

From the repository root in PowerShell:

```powershell
npm ci
.\scripts\setup-native.ps1
$env:LIBCLANG_PATH = "$PWD\.local\libclang\libclang-18.1.1.data\platlib\clang\native"
```

The script downloads pinned TDLib and libclang build dependencies into `.local/`. Those downloads stay local and must not be committed. WinFsp is not downloaded or bundled; install it separately from <https://winfsp.dev/> only if you need mounting or mount tests.

## Check the source

```powershell
cargo fmt --all -- --check
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
npm run build
npx playwright install chromium
npm run test:ui
git diff --check
```

To launch the desktop app against a real local repository, use `npm run tauri dev`. Use an isolated test repository and Telegram account for operations that write, sync or delete data. Browser preview (`npm run dev`) does not use desktop IPC or sign in to Telegram.

## Create local packages

The packaging script requires a local Ed25519 update-manifest key. Create it in a private local directory, never in source control:

```powershell
cargo run -p tele-drive-cli -- release-keygen --private-key .local\release-private-key.json --public-key .local\release-public-key.json
```

Build the installer, portable ZIP and CLI without Windows Authenticode signing:

```powershell
.\scripts\package-release.ps1 -SigningKey .local\release-private-key.json
```

For an early local test build with self-signed Authenticode:

```powershell
.\scripts\self-signed-cert.ps1
.\scripts\self-signed-cert.ps1 -Trust
.\scripts\package-release.ps1 -SigningKey .local\release-private-key.json -SelfSign
```

Trusting the public certificate is per-user and per-machine. Other computers will not trust a self-signed build automatically. Do not publish it as a trusted release. See [Native dependencies](Native-Distribution) for the public binary distribution gate.

Artifacts are written under `release/v<version>/`. The script signs before calculating artifact hashes and the Ed25519 manifest. The private manifest key and certificate private key must remain private. The package contains no WinFsp MSI or Microsoft VC++ runtime DLLs; users install those separately where needed.

## More detailed references

- [Development reference](Development): commands, desktop integration, configuration and source layout
- [Validation](Validation): automated coverage and manual checks not run in CI
- [Architecture](Architecture): module boundaries and design constraints
- [Native distribution](Native-Distribution): dependency and license review
