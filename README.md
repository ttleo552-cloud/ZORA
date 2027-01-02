<div align="center">

![ZØRA — 聚合音乐 · 一处听遍](assets/banner.png)

# ZØRA

**聚合音乐 · 一处听遍**

主流音乐平台聚合播放器，Android / Windows / iOS 三端，同一套操作逻辑，各自贴合平台习惯

[![Android v3.1.4](https://img.shields.io/badge/Android-v3.1.4-FF2D55?style=for-the-badge&logo=android&logoColor=white)](https://github.com/ttleo552-cloud/ZORA/releases/tag/v3.1.4)
[![Windows v1.2.0](https://img.shields.io/badge/Windows-v1.2.0-2D7DFF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/ttleo552-cloud/ZORA/releases/tag/win-v1.2.0)
![iOS 0.3.2 开发中](https://img.shields.io/badge/iOS-0.3.2%20%E5%BC%80%E5%8F%91%E4%B8%AD-FF9F0A?style=for-the-badge&logo=apple&logoColor=white)
[![Downloads](https://img.shields.io/github/downloads/ttleo552-cloud/ZORA/total?style=for-the-badge&color=7c3aed&label=%E4%B8%8B%E8%BD%BD%E9%87%8F)](https://github.com/ttleo552-cloud/ZORA/releases)

[**⬇ 下载 Android 版 v3.1.4**](https://github.com/ttleo552-cloud/ZORA/releases/tag/v3.1.4)　·　[**⬇ 下载 Windows 版 v1.2.0**](https://github.com/ttleo552-cloud/ZORA/releases/tag/win-v1.2.0)

> 本仓库**只发布安装包，不提供源码**。iOS 版在私有仓库开发中（0.3.2），暂不提供公开下载。

</div>

## 三端版本一览

| 端 | 最新版本 | 状态 | 下载 |
|---|---|---|---|
| **Android** | **v3.1.4** | 正式版 | [APK 下载](https://github.com/ttleo552-cloud/ZORA/releases/tag/v3.1.4)（`v*` 标签，应用内升级认此通道） |
| **Windows** | **v1.2.0** | 正式包 | [zip 下载](https://github.com/ttleo552-cloud/ZORA/releases/tag/win-v1.2.0)（`win-v*` 标签，解压即用） |
| **iOS / iPadOS** | **0.3.2** | 开发中（私有仓库） | 暂不公开下载，真机验证中 |

安卓与 Windows 同仓发布、标签隔离：安卓 `v*`、Windows `win-v*`（预发布标记），互不干扰，应用内升级只认自己平台的包，安卓的「最新版」不会被 Windows 包误认。

![功能一览](assets/features.png)

## ✨ 功能介绍

| | |
|---|---|
| 🎵 **多平台聚合** | 主流平台的搜索、主页、榜单、歌单统一入口，账号登录与会员徽标 |
| 🎤 **逐字歌词** | 卡拉 OK 式逐字扫光，播放页黑胶与氛围背景，MV 长按全屏 |
| 📚 **听书** | 有声书搜索与章节播放，上次听到续播，片头片尾跳过 |
| 🚗 **车载 / TV** | 横屏大字、沉浸深色，车机与电视都好用 |
| 🖥️ **Windows 桌面版** | 卡片墙布局、桌面歌词、全局快捷键与媒体键、资料库、本地音乐、下载管理、睡眠定时、托盘常驻 |
| 🍎 **iOS 版（开发中）** | 与安卓版 1 比 1 的布局与操作，苹果式视觉：灵动岛 / 实时活动、后台与锁屏、AirPlay、原生 Liquid Glass |
| 🔄 **在线升级** | 应用内检查新版，多通道下载，大小、哈希与签名校验后覆盖安装 |

## ⬇️ 下载与安装

| 平台 | 下载 | 安装 |
|---|---|---|
| **Android** | [v3.1.4 APK](https://github.com/ttleo552-cloud/ZORA/releases/tag/v3.1.4) | 下载后直接安装，覆盖升级保留数据 |
| **Windows** | [v1.2.0 zip](https://github.com/ttleo552-cloud/ZORA/releases/tag/win-v1.2.0) | 解压到**新文件夹**，双击 `ZORA.exe`，无需单独安装 Java |
| **iOS** | 私有仓库开发中 | 暂不公开下载 |

> Windows 从 v1.2.0 起支持应用内自动更新替换原文件夹（设置→关于）；1.1.9 及更早升到 1.2.0 请先关闭旧版、解压到新文件夹，不要覆盖正在运行的旧文件夹。

## 📝 最新版本说明

### Android v3.1.4

1. 检查更新多通道：接口被限流时自动切换备用通道，不再老是提示检查失败；
2. 下载多通道：直连失败自动换加速镜像继续下载；
3. 安装前多重校验：大小、哈希与签名都对得上才安装。

[下载 Android 版](https://github.com/ttleo552-cloud/ZORA/releases/tag/v3.1.4)

### Windows v1.2.0

1. 真应用内更新：下载校验后点「立即更新并重启」，自动替换当前安装文件夹的程序文件并重新打开，不用再手动解压到新文件夹；
2. 数据保留：账号、歌单、收藏、设置在 ~/.zora-win/ 不会被动，安装文件夹里你自己的其他文件也保留；
3. 失败自动回滚：替换前旧版先备份，新版正常打开才删备份；新版打不开或替换失败自动恢复旧版并重新打开；
4. 无写权限（如 Program Files）或空间不足时如实提示，保留手动解压备用；路径含中文/空格可正常更新；
5. 1.1.9 及更早升到 1.2.0 这一次仍需手动解压，从 1.2.0 起后续更新全自动。

[下载 Windows 版](https://github.com/ttleo552-cloud/ZORA/releases/tag/win-v1.2.0)

### iOS 0.3.2（开发中，私有仓库）

1. iOS 26+ 全局原生 Liquid Glass 与原生手势（侧滑返回、播放页下拉收起、长按菜单、滑动删除、原生开关 / 滑杆）；
2. 全屏覆盖，内容滚动到底栏与状态栏之下；
3. 与安卓版一致的布局、入口与操作逻辑，后台播放、锁屏控制、灵动岛 / 实时活动走系统原生通道。

## ❓ 常见问题

**安卓和 Windows 是同一个仓库吗？**
是。安卓版标签是 `v*`，Windows 版标签是 `win-v*`，互不干扰，应用内升级只认自己平台的包。

**需要单独装 Java 吗？**
不需要，Windows 包内自带运行时。

**有 iOS 版吗？**
有，0.3.2 在私有仓库开发中，真机验证中，暂不公开下载。

**有源码吗？**
本仓库只发布安装包，不提供源码（iOS 私有仓库除外）。

---

<div align="center">

**ZØRA** · 聚合音乐，一处听遍

Android v3.1.4 · Windows v1.2.0 · iOS 0.3.2（开发中）

</div>
