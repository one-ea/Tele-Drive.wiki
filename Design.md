# Interface design

Tele-Drive is a working file manager with a restrained Windows Classic-inspired visual system. The UI supports a light theme, a high-contrast dark theme, Simplified Chinese and English.

**Language:** English · [简体中文](界面设计)

## Principles

- Keep file browsing and transfer state central.
- Distinguish local staging, cache, remote content and recovery state in wording.
- Explain the target and reversibility before destructive or remote actions.
- Keep keyboard operation and focus states usable across dialogs and settings.
- Use the shared tokens in `src/styles.css`; update both locales and UI tests with visible changes.

## Scope

The design system covers window chrome, navigation, file tables, transfer queue, dialogs, buttons, settings, status, typography, spacing and risk confirmations. The complete token tables and component-state reference are in [界面设计规范（中文）](界面设计).
