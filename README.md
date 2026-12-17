# 🔥 抖音自动续火花

[![GitHub stars](https://img.shields.io/github/stars/unmev/douyin-auto-fire?style=flat-square)](https://github.com/unmev/douyin-auto-fire/stargazers)
![Maintenance](https://img.shields.io/badge/Maintenance-Paused-orange)
![Visitors](https://visitor-badge.laobi.icu/badge?page_id=unmev.douyin-auto-fire)

> 基于 Python + Playwright 的抖音自动续火花工具。当前暂停维护，云端部署不推荐，本地运行不保证可用。

> [!IMPORTANT]
> **本项目自 2026 年 12 月 16 日起暂停维护。** / **Maintenance paused since December 16, 2026.**
>
> 受抖音平台安全策略调整影响，GitHub Actions 和云服务器部署目前不推荐，本地运行亦不保证成功。暂无恢复维护时间。
>
> Cloud deployment is not recommended, local operation is not guaranteed, and no resumption date has been scheduled.

## 📢 关于项目暂停维护的公告

**2026 年 12 月 16 日**

感谢大家一直以来对 `douyin-auto-fire` 的关注、使用与支持。

由于抖音平台安全策略及风控机制的调整，项目的运行稳定性受到影响。与此同时，我将把主要时间和精力投入专升本考试的准备中，因此决定暂停本项目的维护与功能更新。

### 当前运行状态

- **GitHub Actions：** 可能无法正常登录或发送消息，目前不推荐使用。
- **云服务器（VPS / ECS）：** 同样存在登录及消息发送受限的问题，目前不推荐部署。
- **本地电脑及本地 Docker 环境：** 仍可尝试运行，但不保证功能的可用性与稳定性。
- **安全验证：** 遇到平台安全验证时，请停止自动化任务，由账号本人完成验证。本项目不提供绕过平台安全机制或风控限制的方法。

### 后续维护安排

- 暂停新功能开发、Bug 修复及常规更新。
- Issues 和 Pull Requests 可能无法得到及时处理。
- 现有代码及文档继续保留，供个人学习、研究及非商业用途参考，适用现有许可证。
- 暂无明确的恢复维护计划，不承诺具体恢复时间。

感谢每一位使用者、贡献者以及为项目点亮 Star 的朋友。现阶段，我希望优先完成学业目标。感谢大家的理解与支持。

**—— unmev**

## 📢 Maintenance Pause Announcement

**December 16, 2026**

Thank you for your continued interest in and support for `douyin-auto-fire`.

Changes to Douyin's security policies and risk control mechanisms have affected the reliability of this project. As I need to prioritize my studies and prepare for the college-to-bachelor's degree entrance examination, I have decided to pause active maintenance and development.

### Current Operational Status

- **GitHub Actions:** Login or message delivery may fail. This deployment method is currently not recommended.
- **Cloud Servers (VPS / ECS):** Similar restrictions may affect login and message delivery. Cloud deployment is not recommended.
- **Local Computers and Local Docker Environments:** These environments may still work, but functionality and reliability are not guaranteed.
- **Security Verification:** If a security challenge occurs, stop the automated task and let the account owner complete verification manually. This project does not provide methods to bypass platform security or risk control mechanisms.

### Future Maintenance

- New feature development, bug fixes, and routine updates are paused.
- Issues and pull requests may not receive timely responses.
- Existing source code and documentation remain available for personal learning, research, and non-commercial use under the existing license.
- No confirmed plan or timeline for resuming maintenance has been established.

Thank you to everyone who has used, contributed to, or starred this project. I have decided to focus on my education for now, and appreciate your understanding and support.

**— unmev**

![douyin-auto-fire-banner.svg](https://img.908988.xyz/file/教程/douyin-auto-fire/5pdab8It.svg)

## 项目介绍

`douyin-auto-fire` 是一个基于 Python + Playwright 的抖音私信自动发送工具。

通过模拟浏览器操作，可以按照配置自动向指定好友发送文字、图片或抖音原生表情，并支持多种运行方式。

> [!IMPORTANT]
> **如仍需尝试，请仅在自己的本地环境运行；本项目不保证可用性。** 近期抖音安全风控较为严格，GitHub Actions 托管 Runner、云厂商服务器（VPS / ECS）等环境可能无法正常登录或发送消息，目前不推荐将其作为主要运行方式。即使在本地运行，也无法保证始终成功；遇到安全验证时请停止任务，由本人完成验证。

> ⚠️ 本项目使用 Cookie / Storage State 作为登录凭证。请只保存在安全位置，不要提交到公开仓库，也不要分享给他人。

## ✨ 已实现功能

以下为暂停维护前已实现的功能，并不代表当前仍可正常使用。

- ⏰ **定时自动发送**：支持 GitHub Actions、Docker Cron、systemd Timer 等方式定时运行
- 💬 **多种消息类型**：支持文字、图片（PNG/JPG/GIF/WebP）和抖音原生表情
- 🎲 **随机消息**：支持从多条候选消息中随机选择
- 👥 **多好友支持**：可以同时为多个好友配置发送任务
- 👤 **多账号支持**：GitHub Actions 当前最多支持 5 个抖音账号
- 🧪 **Dry Run 模式**：只验证登录状态和好友定位，不真实发送消息
- 🔒 **防重复发送**：支持记录发送历史，减少重复触发导致的重复发送
- 🔔 **钉钉通知**：支持通过钉钉机器人接收任务结果
- 🔗 **通用 Webhook**：支持企业微信、飞书、Slack、Discord、Telegram 等任意 Webhook 通知
- 🛡️ **失败诊断**：失败时可保存日志、页面截图和 Playwright Trace
- 🔐 **登录凭证灵活**：支持 Cookie 或浏览器 Storage State
- ⏱️ **模拟真人操作**：支持随机发送间隔和输入节奏

## 🚀 部署教程（历史参考）

以下部署教程作为既有文档保留。暂停维护期间，所有部署方式的可用性均不保证：

### ☁️ [GitHub Actions 部署 →](docs/github-actions.md)

**目前不推荐使用。** 该部署教程暂时保留，但受抖音风控影响，云端运行的可用性无法保证。

包含 Cookie 获取、配置生成、GitHub Secrets、Dry Run、定时任务、多账号和失败诊断等完整图文步骤。

### 🐳 [Docker 部署 →](docs/docker.md)

适合已有本地 Linux 主机或 NAS 的用户；不推荐部署在云厂商服务器上。 镜像已经包含 Python、Playwright 和 Chromium，只需要在宿主机保存 `config.json`、`cookie.json` 和日志目录。

默认镜像：

```text
ghcr.io/unmev/douyin-auto-fire:latest
```

启动：

```bash
docker compose up -d
```

### 🖥️ [云服务器部署 →](docs/server.md)

该部署方式仅作为历史参考。目前不推荐使用 Linux VPS 或其他云厂商服务器运行本项目。

使用 Python + Playwright + Headless Chromium 运行，并通过 `systemd Timer` 每天自动执行。教程包含环境安装、Cookie 配置、Dry Run、systemd 定时、日志查看和项目更新。

### 🪟 [Windows 电脑部署 →](docs/windows.md)

**仅供本地运行参考，不保证可用。** 如果尝试在自己的 Windows 电脑上运行，定时执行时需要电脑处于开机且可运行任务的状态。

支持直接运行项目自带的扫码登录脚本生成 `storage-state.json`，也可以使用 Cookie，并可通过 Windows 任务计划程序每天自动运行。

> 如仍尝试在本地运行，建议先配置 **1 个账号 + 1 个好友 + 1 条文字消息**，先执行 Dry Run，确认正常后再真实发送和增加其他配置。

## 📢 通知配置

项目支持任务完成后发送通知到多种平台：

- **通用 Webhook 配置** - 支持企业微信、飞书、Slack、Discord、Telegram 等任意 Webhook 端点
- **钉钉机器人** - 通过环境变量 `DINGTALK_WEBHOOK` 和 `DINGTALK_SECRET` 配置

通知功能完全可选，不配置不影响消息发送。

## 🧰 技术栈

| 类别 | 内容 |
| --- | --- |
| 语言 | Python 3.11+ |
| 浏览器自动化 | [Playwright](https://playwright.dev/python/) + Chromium |
| 定时调度 | GitHub Actions / Docker Cron / systemd Timer / Windows 任务计划程序 |
| 环境变量 | python-dotenv |
| 时区 | tzdata |
| 通知 | 钉钉机器人 / 通用 Webhook（企业微信、飞书、Slack 等） |
| 支持平台 | Windows / macOS / Linux / Docker |

主要依赖：

```text
playwright>=1.54,<2
python-dotenv>=1.1,<2
tzdata>=2025.2
```

## ⚠️ 注意事项

- Cookie、Storage State 和发送配置不要直接提交到公开仓库。
- 修改好友、消息或表情配置后，建议先运行一次 Dry Run。
- 同一个抖音账号不要同时运行多个自动发送任务，避免重复发送。
- GitHub-hosted Runner、Docker 主机或云服务器网络环境可能触发抖音安全验证。
- 如果 Cookie / Storage State 失效或抖音要求验证码，需要本人重新完成登录验证。
- 抖音网页结构发生变化时，自动化功能可能需要同步适配。

⭐ 支持一下

如果这个项目帮你省下了每天手动续火花的时间，欢迎点个 Star ⭐ 支持一下！

感谢大家一直以来的支持与理解。

## Star History

<a href="https://www.star-history.com/?repos=unmev%2Fdouyin-auto-fire&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=unmev/douyin-auto-fire&type=date&theme=dark&legend=top-left&sealed_token=TkydV0nYtjJ4qP2Nb5Y9f7po-HgwD2pBSxu77UV_GBPhEVJk1qucxdlno9qqdKfANCMyyjgMRjk4QWqZlHQsHJbB3sEPxDIc3ExjCvi-uNJ1crMXnMCytA" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=unmev/douyin-auto-fire&type=date&legend=top-left&sealed_token=TkydV0nYtjJ4qP2Nb5Y9f7po-HgwD2pBSxu77UV_GBPhEVJk1qucxdlno9qqdKfANCMyyjgMRjk4QWqZlHQsHJbB3sEPxDIc3ExjCvi-uNJ1crMXnMCytA" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=unmev/douyin-auto-fire&type=date&legend=top-left&sealed_token=TkydV0nYtjJ4qP2Nb5Y9f7po-HgwD2pBSxu77UV_GBPhEVJk1qucxdlno9qqdKfANCMyyjgMRjk4QWqZlHQsHJbB3sEPxDIc3ExjCvi-uNJ1crMXnMCytA" />
 </picture>
</a>

## 友情链接

- [LINUX DO](https://linux.do/) - 新的理想型社区

## License

本项目采用 [PolyForm Noncommercial License 1.0.0](LICENSE)。

允许个人学习、研究、修改和非商业用途使用本项目；未经授权，不得将本项目或其衍生版本用于商业用途、收费服务、付费部署、倒卖或其他营利性场景。

如需商业授权，请联系项目维护者。
