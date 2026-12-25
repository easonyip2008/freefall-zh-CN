# Freefall 简体中文汉化版

> 本仓库是基于 Freefall `v0.3.1` 制作的**非官方简体中文汉化副本**，与上游项目及原作者无隶属关系。
>
> 上游项目：<https://github.com/walidboulanouar/freefall>  
> 许可证：MIT，详见 [LICENSE](LICENSE)。

## 简介

本版本在原版基础上加入简体中文界面文案，覆盖首次引导、设置、隐私、语音、模型配置及部分系统提示等内容，并保留中英文切换能力。

本源码副本不包含个人 API Key、钥匙串数据、本地配置、Python 虚拟环境或编译缓存。

## 从源码构建

运行环境：

- macOS 14 或更高版本
- Apple Silicon（Intel Mac 不受上游版本支持）
- Xcode Command Line Tools
- Python 3.11+，或安装 [uv](https://docs.astral.sh/uv/)

```bash
xcode-select --install
make app
open app/build/Freefall.app
```

如果需要更快的调试构建：

```bash
make app-debug
```

## 首次打开

当前应用尚未使用 Apple Developer ID 公证时，macOS 可能阻止首次打开：

1. 将 Freefall 拖到“应用程序”文件夹并尝试打开。
2. 打开“系统设置 > 隐私与安全性”，点击“仍要打开”。
3. 按应用内引导授予屏幕录制、辅助功能和麦克风权限。

API Key 保存在 macOS 钥匙串中，不应提交到 Git 仓库。

## 汉化修改范围

主要修改位于：

- `app/Sources/FreefallCore/L10n.swift`
- `app/Sources/FreefallApp/`
- `app/Sources/FreefallClient/`
- `app/Sources/FreefallCore/`

具体改动可在上传后通过提交记录和源码差异查看。

## 许可证与归属

Freefall 原始代码、图标、文档和商标归原作者及贡献者所有。本仓库仅依据 MIT 许可证提供修改后的源码，必须保留原始版权声明和许可证文本。

如上游作者希望合并、下架或调整本汉化版本，请通过仓库 Issue 联系处理。
