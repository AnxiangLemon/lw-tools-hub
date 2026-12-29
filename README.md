# LW Tools · 多平台消息工作台

在浏览器里管理微信账号和 Telegram 机器人，搜索消息、核对插件执行结果，也可以通过 MCP 让 AI 助手查询指定账号的记录。可在 Windows、Linux 或 macOS 上运行。

**[获取与授权](https://t.me/Mecury0701)**　·　**[快速上手](docs/quick-start.md)**　·　[动图与海报](assets/README.md)　·　[常见问题](FAQ.md)

<!-- lw-latest -->
> **最新版本 v0.3.10**　·　[下载本版](https://github.com/AnxiangLemon/lw-tools-hub/releases/tag/v0.3.10)　·　[安装指南](docs/installation.md)　·　[更新日志](CHANGELOG.md)
>
> 安装指南列出了 Windows、Linux 和 macOS 的九种构建目标，方便按系统和芯片选包。
<!-- /lw-latest -->

## 看消息趋势

展览临近，咨询集中在哪几天？在[工作台概览](docs/messages.md)切换近 7 天和近 30 天，比较每天收到和发出的消息量。

![在概览中切换近 7 天和近 30 天的收发趋势](assets/gifs/overview.gif)

## 确认账号在线

打开[账号管理](docs/accounts.md)，检查负责活动通知的账号是否正在运行。画面使用演示数据，QQ 通过[外部平台驱动](docs/channels.md)接入。

![在账号管理中切换平台并查看各账号的运行状态](assets/gifs/accounts.gif)

## 找到开幕通知

在[消息日志](docs/messages.md)里搜索 `展览`，打开群里的通知原文，确认开幕时间是周六上午十点。

![搜索展览并打开对应的开幕通知](assets/gifs/messages.gif)

## 核对提醒结果

提醒插件执行成功了吗？在[插件调用记录](docs/plugins.md)里按插件 ID 筛选，核对调用时间和返回结果。

![按插件筛选调用记录并查看执行结果](assets/gifs/plugins.gif)

## 获取与授权

LW Tools 主程序闭源，使用需要授权。请通过登录页上的 [Telegram 联系人 @Mecury0701](https://t.me/Mecury0701) 咨询程序获取、支持的系统架构和卡密。说明你的系统、设备架构和使用场景即可，**不要发送令牌、卡密或聊天记录**。

本仓库公开使用指南、产品演示和反馈模板。通过 **Code → Download ZIP** 下载的仓库压缩包不包含主程序或其源码。拿到程序后，请先[核对系统与芯片](docs/installation.md)，再按[快速上手](docs/quick-start.md)登录。

## 使用指南

| 你想做什么 | 从这里开始 |
| --- | --- |
| 第一次运行，从登录到收到测试消息 | [快速上手](docs/quick-start.md) |
| 选择芯片版本、在 Mac 启动、部署 Linux 服务 | [安装与部署](docs/installation.md) |
| 登录微信、连接 Telegram 机器人 | [账号管理](docs/accounts.md) |
| 查通知原文、查看近 7 天和 30 天的收发趋势 | [消息日志与概览](docs/messages.md) |
| 给工作台接入更多平台 | [平台驱动](docs/channels.md) |
| 连接 WS 插件、核对发送结果 | [插件管理](docs/plugins.md) |
| 让 AI 助手只读查询一个测试账号 | [MCP 接入](docs/mcp.md) |
| 换电脑、升级程序、恢复数据 | [备份与迁移](docs/backup.md) |

## 开发者入口

- [LW Plugins](https://github.com/AnxiangLemon/lw-plugins) 提供 Go、Python、Rust 插件 SDK 和示例。从 Echo 示例开始，可以验证消息事件和回复流程。
- [LW Channels](https://github.com/AnxiangLemon/lw-channels) 是外部平台驱动的项目入口。接入前请核对目标平台、驱动版本和运行要求。

## 反馈与更新

请先查看[常见问题](FAQ.md)。仍有疑问时，可按[故障反馈](.github/ISSUE_TEMPLATE/bug_report.md)或[功能建议](.github/ISSUE_TEMPLATE/feature_request.md)整理信息，通过[联系入口](https://t.me/Mecury0701)反馈。涉及账号、授权或隐私的问题请私下沟通。

[更新日志](CHANGELOG.md)　·　[演示与宣传素材](assets/README.md)

主程序的使用范围以软件授权为准。关联项目各自说明许可范围。转载文档、品牌图标或宣传素材前，请先确认授权。
