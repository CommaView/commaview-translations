---
title: "更新您 comma 的运行环境"
description: "从首页或设备设置更新运行环境。请始终为 comma 供电。"
topic: account
order: 1
kind: walkthrough
lede: "从首页或设备设置更新运行环境。请始终为 comma 供电。"
updated: 2026-12-26
needs:
  - title: "手机和 comma 在一起"
    text: "与 comma 连接同一个 Wi‑Fi，或连接它的热点。"
  - title: "车辆已通电"
    text: "请保持车辆通电并挂入 P 挡。没有常电线时，车辆熄火也会让 comma 关机。"
howItWorks:
  - title: "CommaView"
    text: "显示运行环境的已安装版本和可用版本。"
  - title: "您的 comma"
    text: "请停车，挂入 P 挡并退出 openpilot。保持驻车 10 秒。"
    edge: "重启"
  - title: "Live View"
    text: "comma 重启后重新开始。"
steps:
  - id: app-first
    title: "先更新 CommaView"
    body: |
      接受运行环境更新前，请先[更新应用](/zh-cn/guides/releases#step-app-update)。
    note: "在更新这台 comma 的运行环境之前，请先更新每部观看它的手机、平板和车载屏幕上的 CommaView。"
  - id: open
    title: "打开运行环境更新"
    tabs:
      - label: "从首页"
        body: "对比 **已安装** 和 **可用** 版本。在 **运行环境更新已就绪** 卡片上点按 **更新运行环境** 即可立即提交请求。必要时 comma 会等待。 如果首页提示运行环境版本过旧，且显示 **查看更新**，请点按该按钮并检查车辆状态。准备就绪后点按 **更新运行环境**，需要等待时点按 **安排更新**。"
        screen: home-runtime-update-review
      - label: "从设备设置"
        body: "打开 comma 的 **设备设置**，然后点按 **运行环境**（有更新就绪时会显示 **更新**）。页面会显示已安装的和可用的运行环境。点按 **立即更新**。"
        screen: device-runtime
        pins:
          - target: update-now
            text: "**立即更新**。"
  - id: install
    title: "安装更新 / 安排更新"
    body: |
      **从设备设置** · 准备就绪后点按 **安装更新**。车辆移动中或状态未知时，点按 **安排更新**。

      请停车，挂入 P 挡并退出 openpilot。保持驻车 10 秒。 查看实时状态，确认 **挡位** → **驻车挡**、openpilot → **已退出**。comma 每秒检查一次。信号丢失会重置倒计时。车辆熄火后通常要等约一分钟。如果确认未连接车辆，则无需等待。

      提交前，安全检查结果每两秒刷新一次。等待时，请查看进度条和 comma 报告的剩余秒数。
  - id: queued
    title: "在后台运行"
    body: |
      等待时点按 **在后台运行**，暂停时点按 **关闭**。点按首页卡片可重新打开。如果关闭设备设置的对话框，两分钟后可在首页继续查看。请求仍在队列中。

      **更新已暂停** — 车辆信号丢失。comma 会继续检查。请保持驻车，等待重新倒计时。

      **重新连接中…** — 安装可能仍在进行。请重新连接 comma 并查看首页，然后再决定是否重试。
    screen: runtime-safe-update-countdown
  - id: progress
    title: "让它运行"
    body: |
      **下载中** → **安装中** → **重启 comma**

      comma 会下载新版本，检查它完整且未被篡改，安装后重启 CommaView，应用会显示每一步。在 Android 上，您可以切换应用或锁屏：更新会继续进行，它的通知会显示进度。在 iPhone 和 iPad 上，iOS 只会让不在屏幕上的应用继续运行一小段时间，所以请让 CommaView 保持打开；如果更新在它不在屏幕上时结束，会有通知告诉您。

      在 comma 开始安装之前，**取消更新** 可以停止它，您 comma 上的任何内容都不会改变。
    screen: runtime-update-progress
  - id: reboot
    title: "重启 comma 以完成"
    body: |
      运行环境更新后，comma 需要重启，CommaView 才能再次从它推流：openpilot 只有在 comma 重启时才会加载 CommaView 新的画面代码。应用绝不会自行重启它。

      请在车辆熄火或挂入 P 挡时，点按首页卡片上的 **重启 comma**，或对话框中的 **立即重启 comma**。openpilot 会停止约一分钟。您也可以在 comma 上重启：**设置 → 设备 → 重启**。
check: "**已是最新版本** · 重启后，Live View 会连同叠加图层一起播放。"
fixes:
  - q: "“这台 comma 的运行环境比此应用所安装的更新”"
    a: "请更新 CommaView，然后重试。comma 上没有任何更改。"
  - q: "“需要更新”"
    a: "此应用和这台 comma 的运行环境彼此都不够新。请先更新 CommaView，再更新运行环境。"
  - q: "“comma 没有安装 …：它运行的是 CommaView 未列出的 …”"
    a: "原来的运行环境仍在。请查看[未列出的分支版本有哪些选项](/zh-cn/guides/forks#step-unlisted)。如需重试，请[在设置过程中选择您的 comma](/zh-cn/guides/setup#step-choose-comma)，如果出现 **通过 SSH 重新安装或修复**，请点按该选项。"
  - q: "“每次开始时车辆都再次启动，因此 comma 停止了尝试”"
    a: "如果车辆起步导致安装启动中断五次，请停车后点按 **重试**。"
  - q: "“运行环境更新已回滚”"
    a: "comma 恢复了原来的运行环境。请重试；如果再次失败，请[发送支持数据包](/zh-cn/guides/support-bundle)。"
  - q: "“CommaView 已在更新或卸载运行环境”"
    a: "同一时间只能运行一项运行环境任务。请等它完成后重试。"
  - q: "更新后没有叠加图层或遥测数据"
    a: "comma 还没有重启。请在车辆熄火或挂入 P 挡时重启它。"
related: [releases, uninstall, another-phone]
---
