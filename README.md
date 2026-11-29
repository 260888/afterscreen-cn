# Afterscreen CN · 中文社区版

**把旧 iMac 变成 Apple Silicon Mac 的扩展屏。** 通过 Wi‑Fi 或有线网络连接，两台 Mac 各运行一个菜单栏 App。适合把闲置 iMac 用来放网页、文档或工具窗口。

社区版由 **[@260888](https://github.com/260888)** 改进和维护，基于 [lakystars/afterscreen](https://github.com/lakystars/afterscreen)。

[下载安装](#下载安装) · [功能介绍](#功能介绍) · [快速开始](#快速开始) · [源码与许可证](#源码与许可证)

## 下载安装

| 装在哪台电脑 | 系统要求 | 安装包 |
| --- | --- | --- |
| MacBook 或其他 Apple Silicon Mac（发送端） | macOS 14 及更新版本 | [下载发送端 ZIP](https://raw.githubusercontent.com/260888/afterscreen/downloads/Afterscreen-MacBook-Pro-Sender.zip) |
| 充当显示器的 Intel iMac（接收端） | macOS Catalina 10.15 及更新版本 | [下载接收端 ZIP](https://raw.githubusercontent.com/260888/afterscreen/downloads/Afterscreen-Catalina-iMac-Receiver.zip) |

## 功能介绍

| 功能 | 怎么用 |
| --- | --- |
| 简体中文 | 发送端和接收端都可以在设置里切换语言。 |
| 扩展或镜像 | 扩展模式让 iMac 成为独立的第二块显示器。镜像模式显示同一桌面。 |
| 三种传输模式 | 自动沿用原传输策略。高帧率优先流畅度，目标最高 60 fps。低延迟在 Wi‑Fi 上减轻动态区域的解码负担；重新连接时，动态视频层最高为 1080p，静止画面仍可保留原生分辨率。 |
| 实时监控 | 菜单显示连接方式、采集／发送／显示帧率，以及网络 TCP 往返延迟。也可以在 iMac 上按 **⌥⌘I** 查看监控。 |
| 晃鼠标切屏 | 扩展模式下，松开鼠标按键，水平左右来回晃两次，指针就会跳到另一块屏幕。 |
| 在扩展屏打开应用 | 开启后，点击激活的应用窗口可以移动到 iMac 那块扩展屏。需要在 MacBook 上授予辅助功能权限，效果取决于应用的窗口行为。 |

### 界面预览

<p>
  <img src="https://raw.githubusercontent.com/260888/afterscreen/master/assets/menu.png" width="340" alt="Afterscreen 发送端菜单示例">
  <img src="https://raw.githubusercontent.com/260888/afterscreen/master/assets/settings.png" width="340" alt="Afterscreen 发送端设置示例">
</p>

*图片来自上游项目，展示菜单和设置的大致布局。中文版安装包内可切换简体中文。*

## 快速开始

1. 分别把两个 ZIP 解压，把对应的 App 移到各自电脑的「应用程序」。
2. 先打开 iMac 接收端，再打开 MacBook 发送端。两台电脑加入同一 Wi‑Fi，或使用支持的有线连接。
3. 点击 MacBook 顶部菜单栏的 Afterscreen 图标，找到 iMac 后点「连接」。无线连接首次配对时，输入 iMac 上显示的配对码。
4. 系统询问时，在 MacBook 上允许录屏及本地网络访问。切换中文可在「设置 → 语言」选择「简体中文」。

首次启动若被 macOS 拦下，可在系统设置中对该 App 选择「仍要打开」。Catalina 上可按住 **Control** 点按 App，再选择「打开」。升级后系统可能需要重新授权录屏。

## 源码与许可证

[查看中文社区版源码、详细说明和 MIT 许可证](https://github.com/260888/afterscreen) · [提交问题反馈](https://github.com/260888/afterscreen-cn/issues)

原项目归 Afterscreen 贡献者。社区改版维护者为 [@260888](https://github.com/260888)。
