# OpenWrt Packages Extras 自动构建仓库

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

本仓库通过 GitHub Actions 基于官方 OpenWrt 25.12 SDK 自动编译 [0x5826/openwrt-packages-extras](https://github.com/0x5826/openwrt-packages-extras) 中的全部软件包，并按包格式（APK / OPKG）分别发布至 GitHub Releases。

## 发布结构

按包管理器拆分为两个滚动 Release，各自保留最新构建的单包文件、全量压缩包与 `SHA256SUMS.txt`：

| Release 标签 | OpenWrt 版本 | 源码分支 | 包格式 | 目标架构 | 产物说明 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `latest-apk` | 25.12.6 | `main` | `.apk` | `x86_64` / `aarch64_generic` / `aarch64_cortex-a53` / `noarch` | 单个 `.apk`（架构包后缀区分）直传 + 分架构 `.tar.gz` 总包 |
| `latest-opkg` | 25.12.6 | `main` | `.ipk` | `x86_64` / `aarch64_generic` / `aarch64_cortex-a53` / `noarch` | 原生单个 `.ipk` 直传 + 分架构 `.tar.gz` 总包 |

## 触发与更新规则

- **定时增量检测**：每日 UTC 02:00 检查上游 `main` 最新提交，任一发布标签与上游不一致时自动触发构建。
- **手动触发**：在 GitHub Actions 页面执行 `Build OpenWrt Packages (.apk & .ipk)`，可按需覆盖 OpenWrt 25.x 版本号。
- **滚动覆盖**：每次构建完成后自动覆盖 `latest-apk` 与 `latest-opkg` 两个 Release。
