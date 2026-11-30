# Installing Fluorine

[简体中文](distribution.zh-CN.md)

Fluorine 0.0.6 is available. The 0.0.7 candidate uses the same application identifier, `dev.aimanity.workspace`. When it ships, quit 0.0.6, sign in to the private repository and download the installer for your platform. Install under the same operating-system account and keep the workspace directory. On macOS, rename the closed AImanity.app to mabee.app in Finder, then replace it with the app from the new DMG. A fresh installation opens the language selector and supports a workspace with zero devices.

## The local workspace

The Rust client opens `host/workspace.redb` in its own application data directory. Shared conversations, queued messages, model profiles, device registrations, memories, knowledge and chat attachments use embedded transactions. Editable working files live in `host/files/`.

| Desktop | Application data directory |
| --- | --- |
| macOS | `~/Library/Application Support/dev.aimanity.workspace` |
| Windows | `%APPDATA%\dev.aimanity.workspace` |
| Linux | `$XDG_DATA_HOME/dev.aimanity.workspace` or `~/.local/share/dev.aimanity.workspace` |

An existing Europium installation keeps its own profile. The Fluorine distribution uses platform installers and starts a separate workspace.
