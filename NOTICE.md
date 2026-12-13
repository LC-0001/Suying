# 第三方组件声明

溯影（Sourcepix）在运行过程中使用以下开源组件。各组件的著作权归其作者所有，
并遵循各自的许可条款。本文件仅为声明与索引，不改变任何组件的原有许可。

## FFmpeg

- 许可：LGPL-2.1-or-later（本项目编译时未启用 `--enable-gpl`）
- 用途：音视频封装、转码、抽帧
- 调用方式：以**独立可执行文件**形式打包，通过子进程调用，未修改源码，
  未与客户端代码进行静态或动态链接
- 源码：https://ffmpeg.org/download.html
- 编译参数：交叉编译至 Android arm64-v8a，`--disable-shared --enable-static`，
  仅启用本项目需要的解复用器、解码器、封装器与滤镜

## Chaquopy

- 许可：MIT
- 用途：在 Android 上运行 CPython 3.12 与 Python 依赖
- 仓库：https://github.com/chaquo/chaquopy

## yt-dlp

- 许可：Unlicense
- 用途：站点解析与媒体地址提取
- 仓库：https://github.com/yt-dlp/yt-dlp

## Flask

- 许可：BSD-3-Clause
- 用途：本机回环 HTTP 服务，供客户端调用解析接口
- 仓库：https://github.com/pallets/flask

## AndroidX / Jetpack Compose / Kotlin

- 许可：Apache-2.0
- 用途：客户端界面与运行时
- 仓库：https://github.com/androidx、https://github.com/JetBrains/kotlin

---

如果你认为本项目对你的作品的使用方式不当，请通过 Issues 联系。
