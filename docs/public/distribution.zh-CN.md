# 安装 Fluorine

[English](distribution.en.md)

0.0.6 Fluorine 已发行。0.0.7 候选沿用应用标识 `dev.aimanity.workspace`。新版发包后，退出 0.0.6，登录私有仓库下载对应平台安装包，用同一操作系统账户安装并保留原工作区目录。在 macOS 上，用访达将已退出的 AImanity.app 改名为 mabee.app，再从新 DMG 拖入替换。全新安装可选择语言，从零台设备开始。

## 本地工作区

Rust 客户端在自己的应用数据目录打开 `host/workspace.redb`。共享对话、待发送消息、模型配置、设备登记、记忆、知识和聊天附件由嵌入式数据库提交。可编辑的工作文件保存在 `host/files/`。

| 桌面平台 | 应用数据目录 |
| --- | --- |
| macOS | `~/Library/Application Support/dev.aimanity.workspace` |
| Windows | `%APPDATA%\dev.aimanity.workspace` |
| Linux | `$XDG_DATA_HOME/dev.aimanity.workspace` 或 `~/.local/share/dev.aimanity.workspace` |

已安装的 Europium 继续使用自己的目录。Fluorine 使用平台安装包创建独立工作区。
