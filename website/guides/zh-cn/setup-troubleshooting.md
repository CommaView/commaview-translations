---
title: "设置中途停止时的解决方法"
description: "CommaView 设置消息的含义，按设置进行的顺序排列：SSH、安装，然后是配对。找到您看到的消息，以及该怎么处理。"
topic: troubleshooting
order: 1
kind: fixes
lede: "查找屏幕上的提示。首次按引导安装时需要 SSH。如果 CommaView 已在 comma 上运行，可以用邀请码配对，无需 SSH。"
parked: true
updated: 2026-12-26
needs:
  - title: "挂入 P 挡"
    text: "车辆挂入 P 挡、openpilot 未启用，并保持通电：没有常电线时，车辆熄火也会让 comma 关机。"
  - title: "同一个网络"
    text: "您的手机与 comma 连接同一个 Wi‑Fi，或连接它的热点。笔记本电脑能连接 comma，并不代表手机也能。"
steps:
  - id: read
    title: "阅读设置的说明，并复制详细信息"
    body: |
      安装失败时，设置会说明出了什么问题、您的 comma 是否已恢复原状，以及该怎么做。请在下方的[如果不成功](#fixes)中找到那句话。

      **复制详细信息** 会复制支持人员要看的报告：应用的版本、发布版本、安装程序的最后阶段及其完整输出。消息提示时，请把它粘贴到发往 support@commaview.com 的电子邮件中。 安装报告和支持包是分开的。
    tabs:
      - label: "安装失败"
        body: "设置会说明失败的原因，并提供 **复制详细信息**。"
      - label: "SSH 失败"
        body: "在安装任何东西之前，设置会说明它为什么无法登录 comma，例如 **SSH 验证失败**，以及需要检查什么。"
  - id: address
    title: "检查 comma 的地址"
    body: |
      comma 在每个网络中的地址都不同：家里的 Wi‑Fi、热点、VPN。请使用手机当前所在网络中的那个地址。 [选择您的 comma](/zh-cn/guides/setup#step-choose-comma)
  - id: pair-code
    title: "用新的配对码配对"
    body: |
      在已配对的手机上点按 [显示邀请码](/zh-cn/guides/another-phone#step-show-invitation) 即可获取新邀请码。

      **手动安装后** — 请在 10 分钟内、comma 重启前输入邀请码的全部 12 个字符。可以省略连字符。要获取新邀请码，请通过 SSH 在 comma 上运行 `/data/commaview/commaviewd phones screen-invite`。
    screen: setup-manual-add
  - id: runs
    title: "已经安装过？直接配对"
    body: |
      **首页** → [添加 comma](/zh-cn/guides/another-phone#step-add-comma) → **输入地址和配对码**

      [配对已安装的系统](/zh-cn/guides/setup#step-choose-comma) — 使用安装时或已配对手机提供的 12 位邀请码。 没有邀请码？ **通过 SSH 重新安装或修复**
  - id: no-video
    title: "已安装并配对，但没有视频"
    body: |
      [在 Live View 中：等待或重试](/zh-cn/guides/comma-not-found#step-live-view)
fixes:
  - q: "“SSH 验证失败。”"
    a: "请确认 CommaView 密钥已添加到 [GitHub](/zh-cn/guides/setup#step-ssh-key)（标题不限），并且 comma 已开启 SSH。如果您是在添加密钥之前在 comma 上输入的 GitHub 用户名，请移除后重新输入，让 comma 再获取一次您的密钥。 **重试** · [**配对已安装的系统**](#step-runs)"
  - q: "“192.168.1.50:22 拒绝连接。请确认您的 comma 已启用 SSH。”"
    a: "在 comma 上前往 **设置 → Developer**，开启 [SSH](/zh-cn/guides/setup#step-comma-ssh)。"
  - q: "“连接 … 超时。”或“无法连接到 …。”"
    a: "您的手机无法连接到那个地址。请确认手机与 comma 连接同一个 Wi‑Fi 或连接它的热点、comma 处于唤醒状态（车辆已通电），并且 IP 地址是 comma 在此网络中的地址。"
  - q: "“在 … 找不到 comma。请检查 IP 地址。”"
    a: "那个地址没有任何响应。请在 comma 的 **设置 → 网络** 中检查 IP。"
  - q: "“这台 comma 的 SSH 身份自上次设置后已更改。”"
    a: "如果您重置或重新刷机过这台 comma，请重新运行设置。"
  - q: "“CommaView 无法在这部手机上创建 SSH 密钥。请重试，或使用您自己的 SSH 密钥。”"
    a: "点按 **重试**，或点按 **使用我自己的 SSH 密钥**，导入您在 GitHub 上已有的密钥对。"
  - q: "“已安排安装。”"
    a: "车辆正在行驶，所以 comma 没有打断行程，而是先安排了安装。请将车辆挂入 P 挡并让 openpilot 处于未启用状态，保持车辆通电一两分钟，然后点按 **完成设置**。 [开始安全安装](/zh-cn/guides/setup#step-safe-install)"
  - q: "“车辆正在行驶，因此没有进行安装。”"
    a: "请将车辆挂入 P 挡并让 openpilot 处于未启用状态，然后重试。"
  - q: "“您的 comma 上已有另一项 CommaView 安装、更新或修复正在进行。”"
    a: "请等几分钟让它完成，然后重试。"
  - q: "“您的 comma 无法下载 CommaView。”"
    a: "请确认手机连接 comma 的 Wi‑Fi 时仍能上网，或将 comma 接入互联网，然后重试。"
  - q: "“您的 comma 收到的 CommaView 下载内容不完整或已损坏。”"
    a: "请重试。如果再次发生，请复制详细信息并发送到 support@commaview.com。"
  - q: "“您的 comma 在安装期间存储空间不足。”"
    a: "请稍后重试。如果再次发生，请复制详细信息并发送到 support@commaview.com。"
  - q: "“CommaView 尚不支持您 comma 上的驾驶软件。”"
    a: "您的 comma 运行的软件无法安装 CommaView。[查看支持哪些分支版本](/zh-cn/guides/forks)。如需申请支持您的软件，请复制详细信息并发送到 support@commaview.com。"
  - q: "“CommaView 无法安全地将其画面加入 …”"
    a: "您的分支版本不在 CommaView 的列表中，检查发现它的画面在 CommaView 接入的地方有所不同。您 comma 上没有任何更改。如需申请支持您的分支版本，请复制详细信息并发送到 support@commaview.com。"
  - q: "“不支持 comma 3”"
    a: "CommaView 支持 comma 3X 和 comma four。comma 3 的 openpilot 版本已在上游冻结，画面的绘制方式也不同，因此 CommaView 无法显示它的叠加图层。"
  - q: "“安装后，CommaView 没有在您的 comma 上启动。”"
    a: "请重启 comma，然后重试。如果再次发生，请复制详细信息并发送到 support@commaview.com。"
  - q: "“确认失败。无法连接 192.168.1.50:5002 上的 CommaView API。”"
    a: "安装已完成，但您的手机无法连接到运行环境。请确认手机仍在 comma 的网络中，然后重试。"
  - q: "无法兑换配对码。"
    a: "配对码已过期、已被使用或输入有误。请获取新的（[用新的配对码配对](#step-pair-code)）。"
  - q: "“配对失败：无法连接 CommaView 运行环境 API”"
    a: "您的手机无法通过那个地址连接到 comma。请检查热点或网络，然后重试。"
  - q: "“重启后 CommaView 不会自行启动”"
    a: "CommaView 已安装，但 comma 开机时没有任何东西启动它：您 comma 上的 `/data/continue.sh` 中没有 `exec ./launch_openpilot.sh` 这一行。加上这一行后，请重新安装 CommaView。"
related: [setup, comma-not-found, support-bundle]
---

## 首次按引导安装

1. **SSH** · 22
2. **安装**：comma 会下载并安装运行环境。如果下载失败，手机会代为下载并传给 comma 安装。请先看它的结果，再看后面的步骤。
3. **运行环境**，comma 上的端口 5002：设置会检查它是否有响应，然后与它配对。
4. **配对**
5. **Live View** · 8200–8202

## 安全

请在车辆挂入 P 挡且 openpilot 未启用时进行设置、安装和故障排除。行驶中切勿设置或操作应用。
