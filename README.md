# Afterscreen CN · 中文社区版

**旧 iMac 当 Mac 扩展屏。** Afterscreen CN 让装有 macOS Catalina 10.15 或更新版本的 Intel iMac，通过网线或 Wi‑Fi 成为 Apple Silicon MacBook 的第二块屏幕。可以用它放网页、文档和工具窗口。

**Use an old iMac as a second display for your Mac.** Connect an Intel iMac to an Apple Silicon MacBook over Ethernet or Wi‑Fi.

社区版由 **[@260888](https://github.com/260888)** 改进和维护，基于 [lakystars/afterscreen](https://github.com/lakystars/afterscreen)。

**简体中文 · [English](#english)**

[更新日志](#更新日志) · [下载安装](#下载安装) · [网线直连与实测](#推荐用网线直连) · [功能介绍](#功能介绍) · [快速开始](#快速开始) · [源码与许可证](#源码与许可证)

## 更新日志

**有线连接锁定**。在发送端的连接菜单手动选择「以太网」「USB」或「雷雳」，唤醒和重连时会等选中的链路恢复。需要无线回退时可切回「自动」。

**2026-11-29 · 发送端手势更新**

- 任意方向来回晃鼠标 **3 次**才切屏，每段指针在屏幕上移动至少 **3 厘米**。距离没有上限，速度不限，拖拽时不触发。
- 增加英文项目介绍、功能说明和安装步骤。
- 已使用旧版的用户只需更新发送端，iMac 接收端可以继续使用。

[查看完整更新日志](https://github.com/260888/afterscreen/blob/master/CHANGELOG.md)

## 下载安装

| 装在哪台电脑 | 系统要求 | 安装包 |
| --- | --- | --- |
| MacBook 或其他 Apple Silicon Mac（发送端） | macOS 14 及更新版本 | [下载发送端 ZIP](https://github.com/260888/afterscreen/releases/latest/download/Afterscreen-MacBook-Pro-Sender.zip) |
| 充当显示器的 Intel iMac（接收端） | macOS Catalina 10.15 及更新版本 | [下载接收端 ZIP](https://github.com/260888/afterscreen/releases/latest/download/Afterscreen-Catalina-iMac-Receiver.zip) |

## 推荐用网线直连

想减少拖窗口或滚网页时的顿卡，建议优先用网线直连。MacBook Pro 接 **USB‑C 转千兆网口适配器**，用一根两头都是 RJ45 的 **Cat 5e 或 Cat 6 网线**连到 iMac 背面的网口。MacBook 的 Wi‑Fi 可以继续用来上网。

![MacBook Pro 经 USB-C 千兆网口转接器和网线直连 iMac 的示意图](assets/ethernet-direct.png)

### Wi‑Fi 和网线实测

测试设备为 M5 Pro MacBook Pro 和 2013 年末 27 英寸 iMac。两条链路同时各测 30 次。

| 网络往返延迟 | Wi‑Fi | 网线直连 |
| --- | ---: | ---: |
| 平均 | 24.7 ms | **1.6 ms** |
| 最高 | 143.3 ms | **10.7 ms** |
| 丢包 | 0 / 30 | 0 / 30 |

这次网线协商在 **100 Mbps**，平均网络往返延迟仍低了约 **94%**。这些是 Ping 往返读数，屏幕上的操作延迟还包括采集、编码、解码与显示。通过 USB‑C 网口转接器连接时，软件有时会显示「USB」，画面仍可走网线。

## 功能介绍

| 功能 | 怎么用 |
| --- | --- |
| 简体中文 | 发送端和接收端都可以在设置里切换语言。 |
| 扩展或镜像 | 扩展模式让 iMac 成为独立的第二块显示器。镜像模式显示同一桌面。 |
| 三种传输模式 | 自动沿用原传输策略。高帧率优先流畅度，目标最高 60 fps。低延迟在 Wi‑Fi 上减轻动态区域的解码负担；重新连接时，动态视频层最高为 1080p，静止画面仍可保留原生分辨率。 |
| 实时监控 | 菜单显示连接方式、采集／发送／显示帧率，以及网络 TCP 往返延迟。也可以在 iMac 上按 **⌥⌘I** 查看监控。 |
| 晃鼠标切屏 | 扩展模式下，松开鼠标按键，任意方向来回晃三次，每段屏幕位移至少 3 厘米，指针就会跳到另一块屏幕。 |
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

---

## English

**Turn an older iMac into a second display for your Apple Silicon Mac.** Afterscreen CN runs as a menu bar app on each Mac and connects over Wi-Fi or a supported wired connection. This community edition is maintained by [@260888](https://github.com/260888) and based on [lakystars/afterscreen](https://github.com/lakystars/afterscreen). English, Simplified Chinese, and Korean are available in both apps.

### Download

| App | System requirements | Download |
| --- | --- | --- |
| Sender for MacBook Pro and other Apple Silicon Macs | macOS 14 or later | [Download sender ZIP](https://github.com/260888/afterscreen/releases/latest/download/Afterscreen-MacBook-Pro-Sender.zip) |
| Receiver for Intel iMac | macOS Catalina 10.15 or later | [Download receiver ZIP](https://github.com/260888/afterscreen/releases/latest/download/Afterscreen-Catalina-iMac-Receiver.zip) |

### What you can do

- **Extend or mirror your desktop.** Keep web pages, documents, and tool windows on the iMac.
- **Choose a transmission mode.** Use Automatic, High frame rate, or Low latency. On Wi-Fi, Low latency caps motion video at 1080p on reconnect while still areas can retain native resolution.
- **Monitor the connection.** The menu shows the link type, capture/send/display frame rates, and TCP round-trip time. Press **⌥⌘I** on the iMac to show the overlay.
- **Move the pointer between screens.** In extended mode, shake the mouse back and forth **three times in any orientation**, with each leg covering **at least 3 cm of on-screen pointer travel**. There is no maximum distance. There is no speed requirement. Dragging does not trigger the gesture.
- **Open windows on the extended display.** Enable this setting and grant Accessibility permission on the sender. Support depends on how the selected app handles its windows.

### Wired Ethernet is recommended

To lock the connection, manually choose Ethernet, USB, or Thunderbolt in the sender’s link menu. After wake or a disconnect, the sender waits for the selected link. Choose Automatic to restore fallback.

For steadier window dragging and scrolling, connect a USB‑C Gigabit Ethernet adapter to the MacBook and run a standard Cat 5e or Cat 6 Ethernet cable directly to the iMac. The MacBook can continue using Wi‑Fi for internet access.

In a simultaneous 30-ping comparison between an M5 Pro MacBook Pro and a late-2013 27-inch iMac, Wi‑Fi averaged **24.7 ms** (maximum **143.3 ms**), while direct Ethernet averaged **1.6 ms** (maximum **10.7 ms**). Neither link dropped a packet. Ethernet negotiated at **100 Mbps** in this setup. These measurements cover network round-trip time; screen capture, encoding, decoding, and presentation add their own latency. See the [wiring diagram](#推荐用网线直连) above.

### Quick start

1. Unzip both downloads and move each app to Applications on the corresponding Mac.
2. Open the receiver on the iMac, then open the sender. Put both Macs on the same Wi-Fi network or connect them over a supported wired link.
3. Open the Afterscreen menu on the sender, select the iMac, and click **Connect**. Enter the pairing code shown on the iMac when prompted.
4. Allow screen recording and local network access on the sender when macOS asks. Select **English** in **Settings → Language** if needed.

If macOS blocks the initial launch, use **Open Anyway** in System Settings. On Catalina, Control-click the app and choose **Open**. A new sender build may require screen recording permission again.

### Changelog and source

**November 29, 2026:** The sender now requires three back-and-forth motions in any orientation, each with at least 3 cm of pointer travel, to switch screens. The existing receiver remains compatible.

[Full changelog](https://github.com/260888/afterscreen/blob/master/CHANGELOG.md) · [Source code and MIT license](https://github.com/260888/afterscreen) · [Report an issue](https://github.com/260888/afterscreen-cn/issues)
