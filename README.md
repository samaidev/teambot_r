# TeamBot

团队协作型 AI 助手 —— 桌面端执行型 AI · 多平台支持 · Web 管理后台

[![Download](https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-%E6%9C%80%E6%96%B0%E7%89%88-blue)](https://github.com/samaidev/teambot_r/releases/latest)
[![PyPI](https://img.shields.io/pypi/v/teambot-ai)](https://pypi.org/project/teambot-ai/)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-green)](#-下载)

---

## 简介 / Overview

TeamBot 是一个本地桌面端执行型 AI 助手，支持 Windows / macOS / Linux。提供 Web 管理后台、CLI 交互模式、系统托盘后台运行等多种使用方式。本仓是**公开发布仓**，只提供安装方法与成品下载；项目源码与开发请见内部仓库。

TeamBot is a local desktop AI assistant for Windows / macOS / Linux. This is the **release-only repository**: binaries and install instructions live here, development happens internally.

## 主要功能 / Key Features

- **执行型 AI** — 可执行命令、操作文件、调用工具，不仅仅是聊天
- **Web 管理后台** — 浏览器中管理任务和配置
- **CLI 交互模式** — 终端中直接对话
- **系统托盘** — 后台静默运行，不占桌面空间
- **API 服务模式** — 提供 REST API 供其他系统调用
- **多 LLM 支持** — OpenAI / Ollama / 任意 OpenAI 兼容 API
- **自动更新** — `teambot update` 一键升级

## 安装 / Install

### 方式一：一键脚本（推荐）

| 平台 | 命令 |
|------|------|
| Linux / macOS | `curl -fsSL https://teambot.samai.cc/install.sh \| bash` |
| Windows (PowerShell) | `irm https://teambot.samai.cc/install.ps1 \| iex` |

### 方式二：pip

```bash
pip install teambot-ai
```

安装后运行：

```bash
teambot              # 默认启动（Web 管理后台）
```

### 启动命令

```bash
teambot              # 默认启动（Web 管理后台）
teambot update       # 更新到最新版
teambot web          # Web 管理后台
teambot cli          # CLI 交互模式
teambot tray         # 系统托盘后台运行
teambot server       # API 服务模式
teambot install      # 安装/更新依赖
teambot uninstall    # 卸载
```

### 配置 LLM

**环境变量方式（推荐）**

```bash
export TEAMBOT_LLM_API_KEY="sk-your-key"
export TEAMBOT_LLM_MODEL="gpt-4"
```

**Ollama 本地模型（免费）**

```bash
curl -fsSL https://ollama.ai/install.sh | sh
ollama pull llama3
export TEAMBOT_LLM_PROVIDER="ollama"
export TEAMBOT_OLLAMA_MODEL="llama3"
```

## 下载 / Download

**👉 [点击下载最新版](https://github.com/samaidev/teambot_r/releases/latest)**

| 平台 | 文件 |
|------|------|
| Windows x86_64 | `teambot-windows-amd64.exe`（独立版）· 安装版 [teambot-setup.exe](https://teambot.samai.cc/downloads/teambot-setup.exe) |
| Linux x86_64 | `teambot`（引导脚本） |
| macOS | `teambot`（引导脚本） |

<!-- SAMAI-CI-RELEASES-START -->
## 📜 All Versions
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.257) (2026-12-24)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.256) (2026-12-24)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.254) (2026-12-21)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.253) (2026-12-21)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.252) (2026-12-21)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.251) (2026-12-21)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.250) (2026-12-16)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.248) (2026-12-16)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.247) (2026-12-16)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.246) (2026-12-14)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.243) (2026-12-14)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.242) (2026-12-14)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.239) (2026-12-14)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.238) (2026-12-14)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.237) (2026-12-13)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.236) (2026-12-13)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.233) (2026-12-10)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.232) (2026-12-08)
- [](https://github.com/samaidev/teambot_r/releases/tag/v1.56.230) (2026-12-08)
<!-- SAMAI-CI-RELEASES-END -->

## 链接 / Links

- **官网 Website**: [teambot.samai.cc](https://teambot.samai.cc)
- **PyPI**: [teambot-ai](https://pypi.org/project/teambot-ai/)

## 许可证 / License

专有软件，仅提供二进制分发。Proprietary software — binary distribution only.

---

联系方式 Contact: admin@samai.cc
