<div align="center">

![ZØRA](assets/banner.png)

# ZØRA

**聚合音乐 · 一处听遍**

主流音乐平台聚合播放器，Android 与 Windows 双端

[![Latest Release](https://img.shields.io/github/v/release/ttleo552-cloud/ZORA?style=for-the-badge&color=7c3aed&label=Android)](https://github.com/ttleo552-cloud/ZORA/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ttleo552-cloud/ZORA/total?style=for-the-badge&color=ec4899&label=Downloads)](https://github.com/ttleo552-cloud/ZORA/releases)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Windows-3b82f6?style=for-the-badge)](https://github.com/ttleo552-cloud/ZORA/releases)

[**⬇ 下载 Android 版**](https://github.com/ttleo552-cloud/ZORA/releases/latest)　·　[**⬇ 下载 Windows 版**](https://github.com/ttleo552-cloud/ZORA/releases)（选 `win-v*` 标签）

</div>

![功能](assets/features.png)

## ✨ 功能

| | |
|---|---|
| 🎵 **多平台聚合** | 主流平台的搜索、主页、榜单、歌单统一入口，账号登录与会员徽标 |
| 🎤 **逐字歌词** | 卡拉 OK 式逐字扫光，播放页黑胶与氛围背景，MV 长按全屏 |
| 📚 **听书** | 有声书搜索与章节播放，上次听到续播，片头片尾跳过 |
| 🚗 **车载 / TV** | 横屏大字、沉浸深色，车机与电视都好用 |
| 🖥️ **Windows 版** | 卡片墙布局、桌面歌词、全局快捷键与媒体键、资料库、本地音乐、下载管理、睡眠定时、托盘常驻 |
| 🔄 **在线升级** | 应用内检查新版，下载校验后覆盖安装 |

## ⬇️ 下载与安装

| 平台 | 下载 | 安装 |
|---|---|---|
| **Android** | [Releases](https://github.com/ttleo552-cloud/ZORA/releases/latest) 最新版 APK（`v*` 标签） | 下载后直接安装，覆盖升级保留数据 |
| **Windows** | [Releases](https://github.com/ttleo552-cloud/ZORA/releases) 中 `win-v*` 标签的 zip | 解压到**新文件夹**，双击 `ZORA.exe`，无需单独安装 Java |

> Windows 更新时请先关闭旧版、解压到新文件夹，不要覆盖正在运行的旧文件夹。

## ❓ 常见问题

**安卓和 Windows 是同一个仓库吗？**
是。安卓版标签是 `v*`，Windows 版标签是 `win-v*`，互不干扰，应用内升级只认自己平台的包。

**需要单独装 Java 吗？**
不需要，Windows 包内自带运行时。

**有源码吗？**
本仓库只发布安装包，不提供源码。

---

<div align="center">

**ZØRA** · 聚合音乐，一处听遍

</div>

## 最新版本

### 安卓 v3.1.4（2027-01-01）

1. 检查更新多通道：接口被限流时自动切换备用通道，不再老是提示检查失败
2. 下载多通道：直连失败自动换加速镜像继续下载
3. 安装前多重校验：大小、哈希与签名都对得上才安装

[下载安卓版](https://github.com/ttleo552-cloud/ZORA/releases/tag/v3.1.4)

### Windows v1.1.8（2027-01-02）

1. 启动与内存优化：堆上限与回收调优，中文文件名在 Win10 不再乱码
2. 封面缓存按字节封顶并淘汰最旧，大图复用不重复下载解码
3. 200% 缩放下窗口尺寸/位置可正常恢复
4. Ctrl+1~8 切页、Ctrl+, 设置、F11 最大化；托盘悬停显示版本与播放状态
5. 检查更新多通道加速（1.1.7）与静默检查节流

[下载 Windows 版](https://github.com/ttleo552-cloud/ZORA/releases/tag/win-v1.1.8)
