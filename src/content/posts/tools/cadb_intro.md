---
title: 为什么我们自己写了一个 ADB 协议库：cadb
image: https://img.weenas.com/optimized/blog-cover-cadb-20261225.webp
date: 2026-12-25
tags:
  - cadb
  - adb
  - tools
  - open-source
description: C11 实现的跨平台 ADB 客户端核心库，MIT 许可证，Kotlin/Swift/Python 绑定
keywords:
pubDatetime: 2026-12-25
---
做 CrossADB（一个 iOS/Android 双端管理安卓设备的工具）时，我们撞上一个问题：ADB 协议层没有能用的现成库。

现有方案各有各的卡点：有的只有 Android 单平台，有的许可证不适合闭源产品，有的多年没维护。ADB 协议本身不复杂——配对、TLS 认证、流多路复用、SYNC 文件传输——但要做到双端共用、稳定、可测试，就得自己写。于是有了 cadb。

## cadb 是什么

cadb 是一个 C11 实现的 ADB 客户端核心库，MIT 许可证。能力包括：

- 无线配对（SPAKE2）与 TLS 认证连接
- Shell、Logcat、端口转发、PTY 交互
- SYNC 文件传输（tar 流式、断点续传）
- APK 分包安装
- 应用任务：启动、强停、清缓存、清数据
- 设备指标查询（CPU、内存、网络）
- 镜像流帧头与帧读取

一个 C 核心，多语言绑定：Kotlin/Android（已发布 Maven Central，`com.weenas:cadb-android`）、Swift（SPM）、Python。Windows、macOS、Linux 均可构建，带 CLI 工具。

## 三个设计决策

**为什么用 C。** 双端共用一份协议实现，绑定层只做薄封装。iOS 和 Android 上跑的是同一套状态机，bug 修一次两边受益。I/O 密集的协议代码不需要高级语言的表达力，需要的是可移植和可预测。

**为什么 clean-room。** 镜像功能没有抄 scrcpy 的源码或 server，而是按协议行为自研 agent。许可证干净，产品层才有自由度。

**为什么还停在 0.4.x。** API 需要真实使用打磨。CrossADB 每天在用它，接口还在演进；1.0 意味着承诺，承诺应该在基本功能都稳定之后再给。

## 实测

Sony BRAVIA 电视、小米手机、Google TV 上长期真机使用：配对、安装、文件、Shell、镜像流均已验证。仓库带 mock-adbd 与覆盖率测试，CI 覆盖多平台构建。

与 Kadb 的能力对比表在仓库 README 里，逐项可查。

## 上手

```kotlin
// build.gradle.kts
implementation("com.weenas:cadb-android:0.4.1")
```

源码与文档：https://github.com/weenas/cadb ，官网 https://cadb.weenas.com 。

欢迎提 Issue 和 PR，尤其是更多设备上的兼容性反馈。
