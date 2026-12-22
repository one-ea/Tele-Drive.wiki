# Roadmap

This is a risk-ordered checklist, not a delivery-date commitment.

**Language:** English · [简体中文](路线图)

## Distribution

- Complete license review for dependencies included in any future binary package.
- Obtain trusted Windows Authenticode signing before publishing executables.
- Validate install, upgrade, rollback and uninstall on clean Windows machines.
- Keep source, binaries, checksums and signing keys clearly separated.

## Reliability

- Test Explorer/editor rename, replace, cancel and recovery flows.
- Observe scheduled sync over sleep, network interruption and repeated restart.
- Test Telegram rate limits, account access changes and recovery with controlled accounts.

## Performance

Measure cold/warm preview, range reads, batch uploads, memory and disk use with a fixed dataset and documented environment. Publish comparisons only when measurements are repeatable.
