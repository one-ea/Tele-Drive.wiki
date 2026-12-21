# Tele-Drive Wiki

Tele-Drive 是一个面向 Windows 10/11 x64 的开源桌面工具：将私有 Telegram 超级群按目录组织成文件空间，支持校验传输、可选客户端加密、同步/备份，以及通过 WinFsp 挂载盘符。项目由 Rust 核心、Tauri 2 桌面壳和 TypeScript 界面组成，采用 [GPL-3.0-only](https://github.com/one-ea/Tele-Drive/blob/main/LICENSE) 许可。

> **当前公开范围：源码快照（0.1.17）。** 公开发布不附带安装包或可执行文件；本地构建可使用自签 Authenticode 仅作本机测试，正式公开二进制前仍需完成依赖许可核对和受信任代码签名。安装、构建与使用概览见 [README](https://github.com/one-ea/Tele-Drive/blob/main/README.md)。

## 从这里开始

### 使用与安全

- [README：安装、首次使用与常见问题](https://github.com/one-ea/Tele-Drive/blob/main/README.md)
- [风险提示分级](Risk-Warnings)：哪些操作会影响远端数据、暂存或恢复路径
- [安全政策](https://github.com/one-ea/Tele-Drive/blob/main/SECURITY.md)：私密漏洞报告方式与安全边界
- [第三方声明](https://github.com/one-ea/Tele-Drive/blob/main/docs/THIRD-PARTY-NOTICES.md)：随包组件与外部依赖的许可说明

### 开发与构建

- [开发与运行](Development)：环境、命令、桌面端、CLI、构建、打包和本地自签签名
- [架构说明](Architecture)：技术选择、模块边界和实现目标
- [界面设计规范](Design)：经典 Windows 桌面风格、设计令牌与交互约定
- [多语言支持](I18N)：中英文资源、语言选择和翻译约定
- [Windows 原生依赖与分发检查](Native-Distribution)：TDLib、WinFsp、VC++ 运行库等边界
- [验证范围与复核步骤](Validation)：本地检查基线和需要独立复核的项目
- [路线图](Roadmap)：公开发布前的待办和风险
- [参考依据](References)：参考项目、接口和资料

### 产品范围

- [产品范围](Product)：定位、功能目标和与参考应用的对照

## 参与项目

- [贡献指南](https://github.com/one-ea/Tele-Drive/blob/main/CONTRIBUTING.md)
- [行为准则](https://github.com/one-ea/Tele-Drive/blob/main/CODE_OF_CONDUCT.md)
- [问题与功能建议](https://github.com/one-ea/Tele-Drive/issues/new/choose)
- [更新记录](https://github.com/one-ea/Tele-Drive/blob/main/CHANGELOG.md)
- [源码发布](https://github.com/one-ea/Tele-Drive/releases)

## English overview

Tele-Drive is an open-source Windows 10/11 x64 desktop app that organizes files in a private Telegram supergroup, using forum topics as folders. It provides verified transfers, optional client-side encryption, sync and backup workflows, and optional drive-letter mounting through WinFsp. The Rust core is shared with the CLI, while the desktop UI uses Tauri 2 and TypeScript under GPL-3.0-only.

Public source releases currently do not attach installers or executables. See the [README](https://github.com/one-ea/Tele-Drive/blob/main/README.md) for installation prerequisites and project status, and use [Development](Development), [Architecture](Architecture), [Design](Design), [Native-Distribution](Native-Distribution), [Validation](Validation), [Risk-Warnings](Risk-Warnings), [Roadmap](Roadmap), [References](References) and [Product](Product) for the full project documentation.
