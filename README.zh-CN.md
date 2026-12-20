# TopxAI Desktop 下载

[English](README.md) · 简体中文

TopxAI 的公开安装包与安装说明。此仓库用于分发桌面客户端，不包含产品源码。

## 下载 Windows 版

**[下载 TopxAI Desktop 1.68.6，适用于 Windows 10 或 11（x64）](https://dl.topxai.xyz/desktop/updates/win32/x64/TopxAI-Desktop-1.68.6-windows-x64-setup.exe)** · [北京镜像](https://topxai-cn.oss-accelerate.aliyuncs.com/desktop/updates/win32/x64/TopxAI-Desktop-1.68.6-windows-x64-setup.exe) · [东京镜像](https://topxai.oss-accelerate.aliyuncs.com/desktop/updates/win32/x64/TopxAI-Desktop-1.68.6-windows-x64-setup.exe)

安装包约 1.73 GB，由 Hangzhou Alpha Page Intelligent Technology Co., Ltd. 签名。1.68.5 可以在「设置 → 通用」里直接升级，无需卸载。

[发布说明和安装指南](https://github.com/UnbelievableT/topxai-releases/releases/tag/v1.68.6-windows.20261219) · [SHA-256 校验值](https://dl.topxai.xyz/desktop/updates/win32/x64/SHA256SUMS-1.68.6)

## 下载 macOS 版

**[下载 TopxAI Desktop 1.68.7（Apple Silicon）](https://dl.topxai.xyz/desktop/updates/darwin/arm64/TopxAI-1.68.7-macOS-arm64.dmg)**

[查看发布说明](https://github.com/UnbelievableT/topxai-releases/releases/tag/v1.68.7-macos.20261220)，也可以到 https://topxai.xyz 下载

安装包放在 `dl.topxai.xyz`，这里的发布只带发布说明和安装说明。历史版本的发布记录仍在 Releases 页面。

- 适用于 Apple Silicon（M 系列），要求 macOS 15 或更高版本；安装包在 macOS 27 上核对过。
- 安装包约 800 MB。第一次启动时应用会下载工具运行环境（Python、Node.js、LibreOffice、Blender、Chromium 等），下载约 1.47 GB，解开后约 3.7 GB，磁盘要留出约 6 GB。此包不适用于 Intel Mac 或 Windows。
- 从 1.54.0 起，安装包使用 Apple Developer ID 签名并通过 Apple 公证。

打开 DMG，将 TopxAI 拖入“应用程序”。第一次打开时，macOS 会询问是否打开从互联网下载的应用，点“打开”。详细步骤、权限说明和校验方法见发布附件 `INSTALL.zh-CN.md`。

每个版本的校验值放在安装包旁边的 `SHA256SUMS-<版本>` 里，1.68.7 的是 `https://dl.topxai.xyz/desktop/updates/darwin/arm64/SHA256SUMS-1.68.7`。不要下载 GitHub 自动生成的 “Source code” 压缩包来安装应用；它仅包含本下载仓库的说明文件。

[中文安装说明](INSTALL.zh-CN.md) · [English installation instructions](INSTALL.md)

## macOS 更新与反馈

从 1.57.0 起，应用会自己更新：启动时查一次新版本，之后每四小时查一次，在后台下载，下次退出时安装，也可以在设置里马上装。1.57.0 到 1.68.6 会自己更新到 1.68.7：1.67.4 到 1.68.6 只下载变了的部分（从 1.68.6 约 164 MB），更早的版本下载整个 470 MB 的更新包。1.68.0 到 1.68.6 不用再下载工具运行环境；从更早的版本升级的 Mac 会再下载一次，约 1.47 GB，下载期间旧的照常可用。从 1.56.0 或更早的版本升级，先退出旧版，再用新 DMG 里的应用替换它。

从 1.57.0 起，应用用的是 TopxAI 的新地址 `api.topxai.xyz`，macOS 上的应用标识也换了。从 1.56.0 或更早的版本升级，装好后要再登录一次，屏幕录制和辅助功能也要重新授权一次；会话、设置和记忆都会保留，以后换新版本不用再授权。从 1.55.0 或更早的版本升级时，还会把会话库和记忆库合并成一个，旧版本打不开合并后的库。要退回旧版，得用 `sessions/before-merge/` 里保留 7 天的原文件，或者安装前做的备份，详见安装说明。

1.58.0 去掉了按地址、经 SSH 或经协调服务连接其他电脑的方式，在 1.57.0 里这样加过的电脑升级后不再列出。1.59.0 打开了 TopxAI 的中继连接，登录同一账号的其他电脑和网页版经中继连到这台电脑。不想连中继，就在 `~/.config/topxai-desktop/config.yaml` 里加一行 `TOPXAI_RELAY_LINK: false`，再重启应用。

遇到问题时，请发邮件到 support@topxai.xyz，写明应用版本、macOS 版本、芯片型号和错误提示；不要公开密码、API 密钥或私人会话内容。
