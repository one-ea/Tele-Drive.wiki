# Product scope

Tele-Drive is a Windows desktop client for organizing files in a private Telegram supergroup. It makes local writes, remote transfers and verified retrieval visible as separate states.

**Language:** English · [简体中文](产品范围)

## Current capabilities

- Map forum topics to folders and browse the resulting file space.
- Upload, download, verify and preview files, including bounded range reads.
- Keep a local index, staging area, recycle bin and recoverable versions.
- Import file references from Saved Messages, groups and channels.
- Configure backup, mirroring and two-way sync with conflict records and snapshots.
- Optionally encrypt file content locally and use a vault for key material.
- Optionally mount a writable drive through WinFsp; writes are staged locally.

## Boundaries

Tele-Drive does not control Telegram account access, service availability or remote retention. Mounted writes are not immediately uploaded. Recovery metadata is not an independent copy of file content; keep separate backups. Account migration, remote retention edge cases and clean-machine distribution need dedicated testing.

See [产品范围（完整中文参考）](产品范围) for priorities, workflows and non-goals.
