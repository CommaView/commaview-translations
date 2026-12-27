---
title: "从您的 comma 移除 CommaView"
description: "在设备设置中从 comma 卸载 CommaView 运行环境，把分支版本的文件恢复原状，并在手机上忘记这台 comma。"
topic: account
order: 3
kind: walkthrough
lede: "**卸载运行环境** 会从您的 comma 移除 CommaView：它会撤销 CommaView 的钩子，停止它的运行环境，并删除 `/data/commaview`。 其他选项 · [删除这部手机的配对密钥](#step-forget) · [撤销另一部手机的访问权限](/zh-cn/guides/another-phone#移除手机)"
parked: true
updated: 2026-12-26
needs:
  - title: "手机和 comma 在一起"
    text: "与 comma 连接同一个 Wi‑Fi，或连接它的热点。设备设置需要连接 comma 才能管理更新和移除。"
  - title: "车辆通电并挂入 P 挡"
    text: "如果车辆正在行驶，comma 会先安排卸载，等车辆挂入 P 挡且 openpilot 未启用时再执行。"
steps:
  - id: device-settings
    title: "打开 comma 的设备设置"
    body: |
      从首页打开您 comma 的 **设备设置**，然后点按 **运行环境**（“更新或卸载”）。
    screen: device-settings
    pins:
      - target: runtime-row
        text: "**运行环境**：更新或移除 CommaView。"
  - id: uninstall
    title: "点按“卸载运行环境”"
    body: |
      在运行环境更新下方，**卸载运行环境** 会从这台 comma 移除 CommaView。
    screen: device-runtime
    pins:
      - target: uninstall
        text: "**卸载运行环境**。"
  - id: confirm
    title: "确认"
    body: |
      **将移除 CommaView**：CommaView 会撤销它的运行环境钩子、停止运行，并从这台 comma 删除 `/data/commaview`。这台 comma 仍会保存在您的手机上。短暂倒计时结束后，点按 **卸载运行环境**。
    screen: runtime-uninstall-confirm
    pins:
      - target: removed
        text: "**将移除 CommaView**，以及这会做什么。"
      - text: "倒计时结束后点按 **卸载运行环境**。**取消** 会保留 CommaView。"
    note: "如果车辆正在行驶，comma 会先安排卸载：等车辆挂入 P 挡且 openpilot 未启用时，CommaView 才会被移除，在此之前它会继续运行。"
  - id: verify
    title: "如何确认已成功"
    body: |
      对话框显示 **已卸载运行环境**，设备设置中的运行环境显示 **已移除**。
    screen: runtime-uninstalled
    pins:
      - target: uninstalled
        text: "**已卸载运行环境**"
  - id: forget
    title: "如有需要，在手机上忘记这台 comma"
    body: |
      如果也想把这台 comma 从手机上移除，请点按设备设置底部的 **忘记这台 comma**：CommaView 将不再显示这台 comma，并删除它的配对密钥。要移除应用本身，请像卸载任何应用一样，从手机上卸载 CommaView。
    screen: device-settings-forget
    pins:
      - target: forget-row
        text: "**忘记这台 comma**。"
fixes:
  - q: "“因 SSH 权限错误，卸载失败”"
    a: "[检查 SSH 设置](/zh-cn/guides/setup#step-comma-ssh) → [刷新 comma 上的密钥](/zh-cn/guides/setup-troubleshooting#fixes) → **再次卸载**。"
  - q: "“comma 无法卸载 CommaView，因此保持原状”"
    a: "没有移除任何东西。请在车辆挂入 P 挡时重试。"
  - q: "“已安排卸载，等待车辆挂入 P 挡”"
    a: "车辆正在行驶。请挂入 P 挡并让 openpilot 处于未启用状态，保持车辆通电，comma 会自行移除 CommaView。"
  - q: "“卸载”按钮呈灰色"
    a: "CommaView 已在更新或卸载运行环境。请等它完成后重试。"
related: [setup, update-runtime, forks]
---

## 卸载会恢复什么

- **在列出的分支版本上**，它会撤销 CommaView 加在分支版本屏幕界面中的小钩子。
- **在 CommaView 未列出的分支版本上**（尽力支持），它会把分支版本的文件恢复原状。
- **仅视频** 模式没有改动分支版本的任何文件，卸载会移除运行环境。

[在 SunnyPilot-TeslaHW1 上切换分支版本](/zh-cn/guides/forks#sunnypilot-teslahw1)

## 重新设置 CommaView

卸载后，这台 comma 仍会保存在您的手机上。运行[引导设置](/zh-cn/guides/setup)，即可作为全新安装重新安装。
