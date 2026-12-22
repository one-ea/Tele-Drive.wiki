# Risk warnings

Actions differ by whether they affect local state, recovery or remote Telegram data. Read the confirmation dialog before proceeding, especially for sync deletion, storage-space creation and account migration.

**Language:** English · [简体中文](风险提示)

## Local and reversible

View, navigation and filter changes affect only the current local UI state.

## Local state and resources

Queueing an upload, clearing cache, restoring files or changing a mount can affect local disk usage, staged data and recovery options. Check pending work first.

## Remote or hard to reverse

Creating a Telegram storage space, deleting remote messages, enabling sync deletion or changing account bindings can affect other devices and may not be reversible. Confirm the account and target, review the operation summary and keep an independent backup.

## Mounted drive

Explorer writes go to local staging. The mount holds an exclusive repository lock. Unmount before upload, sync or maintenance; a mounted drive is not an immediate remote backup.

See [风险提示分级（完整中文参考）](风险提示) for the action-by-action classification and current UI confirmations.
