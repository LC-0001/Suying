<div align="center">

<img src="docs/banner.png" width="820" alt="溯影 · Sourcepix">

# 溯影 · Sourcepix

粘一条链接，拿走无水印原片。

[![Android](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=white)](https://github.com/LC-0001/Suying/releases)
[![版本](https://img.shields.io/badge/版本-3.2.2-4C6EF5)](https://github.com/LC-0001/Suying/releases)
[![体积](https://img.shields.io/badge/APK-46%20MB-868E96)](https://github.com/LC-0001/Suying/releases)
[![架构](https://img.shields.io/badge/架构-arm64--v8a-868E96)]()
[![无广告](https://img.shields.io/badge/广告-无-2F9E44)]()
[![无需 Root](https://img.shields.io/badge/Root-不需要-2F9E44)]()

[下载](https://github.com/LC-0001/Suying/releases) ·
[常见问题](#常见问题) ·
[更新日志](CHANGELOG.md) ·
[反馈](https://github.com/LC-0001/Suying/issues/new/choose)

</div>

---

## 这是什么

一个 Android 端的媒体保存工具。把分享链接粘进去，它把视频原片、图集、图文
保存到你的手机里，去掉了平台加的水印和压缩。

解析全部在**本机**完成——链接不上传、不经过任何中间服务器，也不需要登录账号
或填 Cookie。装好就能用，不用 root，不用装 Termux。

---

## 支持平台

| 平台 | 视频 | 图集 / 图文 | 说明 |
|---|:---:|:---:|---|
| 抖音 | ✅ | ✅ | 原片无水印，含图文 |
| 快手 | ✅ | ✅ | 原片无水印 |
| 哔哩哔哩 | ✅ | — | 可选清晰度，音视频自动合并 |
| 微博 | ✅ | ✅ | 含长图 |
| 小红书 | ✅ | ✅ | 图集整组保存，不丢图 |
| 其他站点 | ✅ | — | 走通用解析，覆盖大多数常见公开站点 |

不支持会员内容、付费内容、私密内容。只处理公开可访问的媒体。

---

## 能做什么

- **粘贴即解析**：剪贴板里有链接时打开就自动填好
- **无水印原片**：拿到的是平台原始清晰度，不是预览用的压缩图
- **清晰度可选**：同一视频多个档位，自己挑
- **图集整组保存**：一次存完整组，不用一张张点
- **音频单独提取**：只要声音时直接出音频文件
- **后台队列**：多个任务排队下载，切到别的 App 也不断
- **下载记录**：保存过什么一目了然，重复链接会提示
- **深浅主题**：玻璃质感界面，两种主题都跟系统走

---

## 界面

<p align="center">
  <img src="docs/shot-parse.webp" width="232" alt="解析结果">
  &nbsp;
  <img src="docs/shot-settings.webp" width="232" alt="设置 · 外观">
  &nbsp;
  <img src="docs/shot-more.webp" width="232" alt="设置 · 备份与其他">
</p>

卡片是玻璃质感的，背景可以换成自己的照片。三档玻璃质感从"清透"到"浓郁"，
嫌花哨还有简约模式——只留磨砂，按钮仍保留折射。

---

## 下载与安装

1. 打开 [Releases](https://github.com/LC-0001/Suying/releases)，下载最新的 `.apk`
2. 点安装，系统提示「未知来源」时允许一次（浏览器或文件管理器）
3. 装完直接打开，不需要任何额外配置

**系统要求**：Android 12（API 31）及以上，64 位机型（arm64-v8a）。
32 位老机型装不上，这是硬限制——内嵌的 Python 运行时与 FFmpeg 都只编了 arm64。

> 3.0 起解析后端已内嵌在安装包里，**不需要装 Termux**，也不需要 root。
> 升级到 3.1.7 之后包名变更，是一次性的；升级前建议先在设置里导出备份。

---

## 常见问题

**需要 root 吗？需要装 Termux 吗？**
都不需要。从 3.0 开始，Python 解析后端已经打包进安装包，跟着 App 一起启动。

**会把我粘贴的链接传到你的服务器吗？**
不会。没有服务器。解析在手机本机完成，链接只在本机与目标网站之间传输。

**为什么偶尔提示「解析服务没连上」？**
内嵌后端启动需要一两秒，冷启动后立刻点解析偶尔会撞上这个窗口。
稍等两秒再试即可。如果反复出现，把「查看原报错」里的内容发到 Issues。

**支持会员 / 付费内容吗？**
不支持，也不会做。只处理公开可访问的内容。

**有 iOS 版或电脑版吗？**
目前只有 Android。

**为什么不开源？**
见下方[关于源代码](#关于源代码)。

**下载的文件在哪？**
默认在 `Movies/溯影`，音频在 `Download/suying`。位置可以在设置里改。

---

## 技术栈

| 层 | 用了什么 |
|---|---|
| 客户端 | Kotlin · Jetpack Compose · 单 Activity |
| 解析后端 | Python 3.12（Chaquopy 内嵌）· yt-dlp · Flask |
| 媒体处理 | FFmpeg 7.1（静态编译，独立进程调用） |
| 构建 | Gradle · AGP · GitHub Actions |

---

## 关于源代码

本仓库只提供编译好的安装包，不提供客户端源代码。

`docs/` 下的界面说明是公开的——如果你对某处实现有疑问，或者觉得某段说明
与实际表现对不上，欢迎在 [Issues](https://github.com/LC-0001/Suying/issues/new/choose)
里提。这比猜测有用。

---

## 声明

- 仅供保存**自己有权保存**的内容：自己发布的作品、已获授权的素材、
  平台允许下载的公开内容。
- 不提供绕过付费、会员、权限限制的能力，也不打算提供。
- 因下载、保存、传播内容而产生的版权责任与平台规则风险，由使用者自行承担。

---

## 许可

见 [LICENSE](LICENSE)。要点：

- ✅ 自由下载、安装、使用
- ✅ 在未修改安装包的前提下自由分享
- ❌ 反编译、修改、重新打包分发
- ❌ 商业用途

第三方组件遵循各自原有许可，详见 [NOTICE.md](NOTICE.md)。
