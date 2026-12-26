<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/freefall-logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/freefall-logo-light.png">
    <img src="assets/freefall-logo-light.png" alt="Freefall" width="320">
  </picture>
</h1>

<h2 align="center">Freefall 简体中文汉化版</h2>
<p align="center">语音控制，即刻响应。让 AI 看懂屏幕，帮你操作 Mac。</p>

<p align="center">
  <a href="https://github.com/easonyip2008/freefall-zh-CN/actions/workflows/ci.yml"><img src="https://github.com/easonyip2008/freefall-zh-CN/actions/workflows/ci.yml/badge.svg?branch=main" alt="本仓库 CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT 许可证"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-black?logo=apple" alt="macOS 14 或更高版本">
</p>

> 这是基于 Freefall v0.3.1 制作的非官方简体中文汉化副本，与上游项目和原作者无隶属关系。上游项目：[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)。原始英文文档请见 [上游 README](https://github.com/walidboulanouar/freefall#readme)。

<p align="center">
  <img src="assets/freefall-hook-talk-small.gif" alt="Freefall 演示：使用语音指挥屏幕操作" width="420">
</p>

## Install / 下载与安装

> **安全提示（Security）：** 中文汉化版是独立的非官方发布。上游原版的官方安全说明保留如下：
>
> The only official downloads are the release assets at [the upstream Freefall releases](https://github.com/walidboulanouar/freefall/releases) and the one-line installer from [walidboulanouar.github.io/freefall](https://walidboulanouar.github.io/freefall/) or [freefall.run](https://freefall.run). Check downloads against `SHA256SUMS` and report a look-alike repository or site in [upstream Issues](https://github.com/walidboulanouar/freefall/issues).

### 下载中文版本

**当前汉化发布版：v0.3.1-zh-CN（macOS Apple Silicon）**

[前往中文版本发布页面](https://github.com/easonyip2008/freefall-zh-CN/releases/tag/v0.3.1-zh-CN)

- 下载 `Freefall-0.3.1-zh-CN-macOS-arm64.zip`。
- 要求 macOS 14 或更高版本、Apple 芯片；不支持 Intel Mac。
- 上游 Windows / Linux 客户端仍处于预览阶段，本仓库当前提供的中文安装包仅适用于上述 macOS 平台。
- 请核对发布页的 SHA-256 校验值。上游官网及其一键安装命令下载的是原版，不是本仓库的汉化版。

### 上游官方原版（非本汉化版）

[下载官方 macOS DMG](https://github.com/walidboulanouar/freefall/releases/latest/download/Freefall-macOS.dmg)。仅在你明确要安装上游原版时使用其官方安装命令，并先检查安装来源：

```bash
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
```

**该安装命令不会下载本仓库的中文汉化版。**

## 安装和使用

1. 解压 ZIP，把 `Freefall.app` 拖入“应用程序”文件夹。
2. 首次打开时，如果 macOS 提示应用无法验证，请先核实下载来源和校验值。若确定信任该软件，可在“系统设置 → 隐私与安全性”中按照系统提示打开。
3. 根据应用引导授予屏幕录制、辅助功能及麦克风权限。
4. 选择要使用的模型，或先选择无需 API Key 的 Demo 模式。
5. 按住默认快捷键 Control + Space 说出指令。可使用引导或试运行模式预览操作，确认安全后再启用实际点击。

## 主要功能

- **语音与屏幕助手**：支持根据语音或文字指令理解屏幕内容、规划操作。
- **多模型支持**：上游支持 OpenAI、Anthropic、Google Gemini、OpenRouter 以及本地模型；可用性取决于模型配置。
- **本地模型**：可以使用 Ollama 等兼容服务；云端模型通常需要网络与相应凭证。
- **简体中文界面**：覆盖首次引导、设置、隐私、语音、模型配置和部分系统提示，保留中英文切换能力。

## 隐私与安全

软件会请求较高的系统权限。启用真实屏幕操作前，请阅读应用内的数据披露，确认哪些数据由所选模型服务处理。API Key 保存在 macOS 钥匙串中，不要把 API Key、密码或个人配置提交至 GitHub。实际操作前可用 Demo 或试运行模式熟悉流程。

## 从源码构建

需要 Apple Silicon Mac、macOS 14+、Xcode Command Line Tools，以及 Python 3.11+ 或 [uv](https://docs.astral.sh/uv/)。

```bash
git clone https://github.com/easonyip2008/freefall-zh-CN.git
cd freefall-zh-CN
xcode-select --install
make app
open app/build/Freefall.app
```

已安装 Xcode Command Line Tools 时可跳过相应安装命令。调试构建可以使用 `make app-debug`。

## 汉化范围与反馈

主要改动位于 `app/Sources/FreefallCore/L10n.swift` 和 FreefallApp、FreefallClient、FreefallCore 的界面文案。如果遇到翻译或安装问题，可以在[本仓库 Issues](https://github.com/easonyip2008/freefall-zh-CN/issues) 提交反馈。上游功能和原始文档详见[原项目](https://github.com/walidboulanouar/freefall)。

## 许可证与致谢

本项目采用 [MIT 许可证](LICENSE)，保留原作者和贡献者的版权声明。Freefall 原始代码、素材及商标归原作者及相关权利人所有。感谢 [Freefall 原项目](https://github.com/walidboulanouar/freefall) 及其贡献者。

[简体中文详细说明](README.zh-CN.md) · [上游安全政策](SECURITY.md) · [贡献指南](CONTRIBUTING.md)
