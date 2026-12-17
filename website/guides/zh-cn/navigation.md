---
title: "使用 CommaView 导航"
description: "用您自己的 Stadia Maps 或 Mapbox 密钥规划路线，在 Live View 中跟随下一处转弯提示、语音提示和车道上的箭头，还可以把地点发送到 comma 自己的导航。"
topic: navigation
order: 1
kind: walkthrough
lede: "**导航** 会在 Live View 中引导您前往某个地点。在首页用 **要去哪里？** 搜索地点，或从 Google Maps 或 Apple Maps 分享过来，选择路线后点按 **开始**。然后跟随下一处转弯提示、用您的语言播报的语音提示，以及 CommaView 画在您车道上的箭头，地图则显示在视频旁或视频的角落。路线由 Stadia Maps 提供，或由带实时路况的 Mapbox 提供，使用您自己的密钥，密钥加密保存在您的手机上。**发送到 comma** 会把地点交给您分支版本自己的导航。导航仅供显示，绝不会控制车辆。"
appVersion: "0.0.167"
parked: true
updated: 2026-12-13
needs:
  - title: "已登录"
    text: "CommaView 0.0.167 或更高版本，并用您的 Beta 账号登录。未登录时不提供导航。"
  - title: "一把 Stadia Maps 密钥或一个 Mapbox 令牌"
    text: "来自您自己的 Stadia Maps 或 Mapbox 账户。路线请求在您的账号及其条款下进行。Mapbox 的免费额度每月约可规划 100,000 条路线。"
  - title: "开启车辆位置"
    text: "导航跟随您 comma 的 GPS。请在首页为您的 comma 开启 **车辆位置**。"
  - title: "手机能上网"
    text: "用于搜索和获取路线。comma 的 Wi‑Fi 无法上网时，它们会使用移动数据。"
howItWorks:
  - title: "要去哪里？"
    text: "标准搜索使用 Photon 查找 comma 附近的地点。开启 **Mapbox 导航** 后，搜索请求会发往 Mapbox Search Box。"
    edge: "您的密钥"
  - title: "Stadia Maps 或 Mapbox"
    text: "规划路线，由您的手机用您的密钥发出请求：Mapbox 的路线带实时路况。不经过 CommaView。"
  - title: "Live View"
    text: "根据 comma 的位置引导您：下一处转弯提示、车道上的箭头、地图和语音提示。"
steps:
  - id: open
    title: "打开地图与导航"
    body: |
      点按 **设置**，然后点按 **地图与导航**。登录后，它就在原来“离线地图”所在的那一行。
    screen: support-settings
    pins:
      - target: maps-row
        text: "**地图与导航**。"
  - id: get-key
    title: "选择 Stadia Maps 或 Mapbox，并获取密钥"
    body: |
      使用自己的 Stadia Maps 密钥或 Mapbox 令牌。如有 **Mapbox 导航**，请从这里开始设置 Mapbox。否则，在 **路线来源** 下选择 **Mapbox**。
    tabs:
      - label: "Stadia Maps"
        body: |
          在 **您的 Stadia Maps 密钥** 下，**API 密钥** 显示 **尚未添加**。点按 **从 Stadia Maps 获取密钥**：它会在浏览器中打开 Stadia 的注册页面。注册后，从您的 Stadia Maps 控制台复制 API 密钥。
        screen: settings-maps-navigation
        pins:
          - target: own-key-panel
            text: "**您的 Stadia Maps 密钥**：“路线需要你自己的 Stadia Maps 密钥…”"
          - target: get-key
            text: "**从 Stadia Maps 获取密钥** 会打开 Stadia 的注册页面。"
          - target: add-key
            text: "复制好密钥后，点按 **添加**。"
        note: "Stadia 的网站没有配图：那是他们的网站。它的控制台会显示您密钥的用量、套餐和限额。"
      - label: "Mapbox"
        body: |
          从 account.mapbox.com 复制公开令牌。**公开令牌（pk.）** 用于这里的路线，以及您 comma 上 openpilot 和 carrot 的导航。秘密令牌（sk.）为选填项，仅您 comma 上的 StarPilot 导航需要。它的权限范围必须包含 Directions。
        screen: settings-maps-navigation-mapbox
        pins:
          - target: get-token
            text: "**获取 Mapbox 令牌**"
        note: "**您的 Mapbox 账户** 会打开 account.mapbox.com，用于管理令牌、用量和账单。"
  - id: add-key
    title: "粘贴密钥，然后检查并保存"
    body: |
      回到 CommaView，点按 **添加**。点按 **粘贴** 把密钥填入字段，然后点按 **检查并保存**。CommaView 会请求一条两个固定地点之间的短路线来检查密钥，不涉及您的任何信息。密钥被接受后，会以遮盖形式显示，例如 **•••• e1f0**。
    tabs:
      - label: "Stadia Maps"
        body: |
          **正在向 Stadia Maps 检查…**，然后 **API 密钥** 会以遮盖形式显示您的密钥。
        screen: stadia-key-dialog
        clip: stadia-key
        pins:
          - target: key-field
            text: "**您的 Stadia Maps API 密钥**，已遮盖。"
          - target: paste
            text: "从剪贴板 **粘贴**。"
          - target: check-and-save
            text: "**检查并保存**。"
      - label: "Mapbox"
        body: |
          点按 **Mapbox 导航** 旁的 **添加**，或点按 **Mapbox 令牌** / **公开令牌（pk.）** 旁的 **添加**。在公开令牌栏点按 **粘贴**，再点按 **检查并保存**。启用后，您的搜索词、附近位置、路线和地图请求会通过您的账户发送给 Mapbox。保存后，如果看到开关并同意，请打开 **Mapbox 导航** 开关。
        screen: mapbox-token-dialog
        pins:
          - target: token-field
            text: "**公开令牌（pk.）**"
          - target: paste
            text: "**粘贴**"
          - target: check-and-save
            text: "**检查并保存**"
    note: "您的密钥绝不会出现在支持数据包或崩溃报告中，也绝不会发送到 CommaView。"
  - id: where-to
    title: "在首页点按“要去哪里？”"
    body: |
      停车时，点按首页上 comma 卡片下方的 **要去哪里？**。输入地点或地址，或点按麦克风用应用的语言说出来：说“带我去公司”可以，说“take me to work”也可以。保存过之后，**家** 和 **公司** 在卡片上一点即达。

      已经在 Google Maps 或 Apple Maps 里找到了？分享它并选择 **用 CommaView 导航**（在 iPhone 和 iPad 上是 **CommaView**）：它的路线预览会在首页打开。
    screen: home-where-to
    clip: navigation-search
    pins:
      - target: search
        text: "**要去哪里？** 会打开搜索。"
      - target: voice
        text: "**用语音说要去哪里**。"
      - target: home-chip
        text: "**家**，保存后显示。"
  - id: pick
    title: "选择地点"
    body: |
      结果按离您 comma 的远近排列，每个都显示地址和距离，之后是您已保存和最近的地点。点按您要去的那个。

      开启 **Mapbox 导航** 后，可在地图上查看结果，并用 **正在营业** 筛选。仅保存搜索词。每次都需选择结果。这些结果无法发送到 comma。
    screen: navigation-search
    pins:
      - target: search-field
        text: "**搜索地点或地址**。"
      - target: first-result
        text: "一个结果，显示地址以及与您 comma 的距离。"
    note: "车辆行驶时无法输入文字：“车辆行驶中无法输入文字。请使用语音或已保存的地点。”"
  - id: start
    title: "选择路线并点按“开始”"
    body: |
      路线预览会在地图上显示路线、时间、距离和预计到达时间。每条路线都有一个标签：**最快**、**路线 2** 等。点按 **开始**：导航开始，并打开 Live View。

      使用标准搜索时，**保存为家** 和 **保存为公司** 会保存这个地点，之后在首页一点即达。对于 Mapbox 搜索结果，这两个按钮只保存搜索词。下次请重新选择结果。
    screen: navigation-route-preview
    pins:
      - target: routes
        text: "路线：**最快**、**路线 2**…"
      - target: start
        text: "**开始**。"
      - target: save-home
        text: "**保存为家**，旁边是 **保存为公司**。"
  - id: follow
    title: "在 Live View 中跟随导航"
    body: |
      地图顶部显示下一处转弯的箭头、距离和街道名称。底部显示到达时间、剩余时间和剩余距离，旁边是圆形扬声器按钮和 **结束行程** 按钮。小窗格内的转弯提示只有一行，且不显示剩余距离。每个转弯前约 20 秒会有一次语音提示，快到时再提示一次，到达时也会提示，使用应用的语言和您的距离单位。

      点按标准地图即可查看整条蓝色路线。目的地在画面内时会以图钉标记。点按 **回到当前位置** 或等待十秒，地图就会重新跟随带蓝色轮廓的车辆。

      Mapbox 地图上的琥珀色路段表示车速较慢。点按延误时间可查看路况详情和最新估计。即使没有路况数据，也可能堵车。

      接近目的地时，点按 **停车场** 或 **充电** 即可在地图上查看带编号的地点。每次搜索最多会使用您 Mapbox 账户的七次请求。比较开车到各地点的时间和从那里步行到原目的地的距离。直线距离会另行标明。请自行确认是否有空位及充电接口是否兼容。

      选择地点并点按 **规划前往…的路线** 确认，即可更改应用内的驾车目的地。**停车后** 会显示原目的地，导航时点按 **撤销** 即可恢复。应用不会保存临时地点，也不会将其发送到 comma。

      在 CommaView 自己的行车画面中，路线直接画在道路上：您所在的车道以及转弯的出口处会画上箭头标记，地图则融入视频的角落。

      错过转弯后，几秒内就会有新路线。到达并熄火后，行程会自行结束。
    tabs:
      - label: "CommaView 的画面"
        body: |
          把 **行车画面** 设为 CommaView 自己的画面后，箭头会在您的车道上和出口处指示方向；把 **Live View 地图** 设为 **角落** 后，地图会放在视频的角落，道路保持全宽显示。
        screen: car-live-view-navigation-corner
        pins:
          - target: chevrons
            text: "您车道上以及转弯出口处的箭头。"
          - target: map-corner
            text: "融入视频角落的地图。"
          - target: turn-card
            text: "转向卡片。"
      - label: "手机"
        body: |
          竖屏时，地图位于视频下方，下一处转弯提示叠加在地图上。
        screen: phone-live-view-navigation
        pins:
          - target: turn-card
            text: "下一处转弯。"
          - target: end
            text: "**结束行程**"
          - target: mute
            text: "**导航语音静音**。"
          - target: map-button
            text: "**地图** 会在本次行程中隐藏地图，再点一次就会恢复。"
      - label: "车载屏幕"
        body: |
          车机屏幕空间足够时，地图会显示在视频旁的独立窗格中，下一处转弯提示叠加在地图上。没有空间时，CommaView 的画面会把地图融入视频的角落。拖动分隔线可以调整窗格的宽度。
        screen: car-live-view-navigation
        pins:
          - target: turn-card
            text: "下一处转弯。"
          - target: divider
            text: "分隔线，用来调整地图的宽度。"
          - target: map-button
            text: "**地图**。"
    warn: "请在停车时设置好行程。行驶中请勿操作 CommaView：下一处转弯提示和语音就是为了让您不必操作，而且 openpilot 和车辆自己的警报始终优先。"
  - id: send
    title: "如果分支版本支持，把地点发送到您的 comma"
    body: |
      对于自身导航可以接收目的地的分支版本，路线预览中 **开始** 下方会有 **发送到 comma**：StarPilot、carrotpilot，以及 openpilot 的导航（alpha），还有基于它的 sunnypilot 导航。其他分支版本不会显示。Mapbox 临时搜索结果无法发送，也不会自动发送。

      点按它。CommaView 会先询问，并根据分支版本当前的设置说明它会对驾驶产生什么影响，例如在转弯前减速。点按 **发送**：“已发送到 comma。StarPilot 会在那里规划自己的路线。”分支版本会用自己的服务规划路线，所以路线可能与 CommaView 的不同。**从 comma 清除** 会把它撤下，结束行程时也会一并清除。

      如果分支版本还没有可以用来规划路线的东西，**发送您的 Mapbox 密钥** 会把您自己的 Mapbox 令牌放到 comma 上分支版本读取的位置：StarPilot 用秘密令牌（sk.），openpilot 和 carrot 的导航用公开令牌（pk.）。它会一直留在 comma 上，直到您清除。如果 openpilot 的导航（alpha）已关闭，**开启导航（alpha）** 会把它打开。
    screen: send-to-comma-dialog
    pins:
      - target: send
        text: "**发送**。"
    note: "“发送到 comma”下方的 **将每次行程发送到此 comma** 会在您点按“开始”时发送支持的目的地。如果分支版本的驾驶设置发生变化，它会自动暂停，直到您再次同意。"
check: "在 **地图与导航** 中，您的密钥以遮盖形式显示，路线预览显示 **路线由 Stadia Maps 提供** 或 **路线由 Mapbox 提供**，然后是 **导航仅供显示，绝不会控制车辆。**"
fixes:
  - q: "“添加您自己的 Stadia Maps 或 Mapbox 密钥以获取路线：设置 › 地图与导航。”"
    a: "还没有保存密钥。在路线预览中点按 **添加密钥**，或按照[第 2 步和第 3 步](#step-get-key)操作。没有密钥时，“要去哪里？”、搜索和地点也能使用。"
  - q: "“Stadia Maps 不接受此密钥（401）。请确认您已从控制台完整复制。”"
    a: "从您的 Stadia Maps 控制台重新完整复制密钥，再粘贴一次。"
  - q: "“这不是 Stadia Maps 密钥。”"
    a: "您粘贴的内容不像 API 密钥，所以没有发送任何东西。请从您的 Stadia Maps 控制台复制 API 密钥：由字母、数字和连字符组成。"
  - q: "“Stadia Maps 拒绝了此密钥（403）：它的套餐可能不包含路线规划。”"
    a: "请在您的 Stadia Maps 控制台中查看套餐。"
  - q: "“您的 Stadia Maps 密钥已超出用量（429）”"
    a: "本月的额度已用完，或刚才请求太频繁。请在您的 Stadia Maps 控制台中查看。应用在五分钟内不会再用它发出请求。"
  - q: "“无法连接 Stadia Maps 来检查密钥。请检查这部手机的网络连接后重试。”"
    a: "您的手机现在无法上网。请使用移动数据或可以上网的 Wi‑Fi 再试一次。"
  - q: "“Mapbox 未接受此密钥（401）。请确认它是从 Mapbox 账户完整复制的，并且其权限范围包含 Directions。”"
    a: "从 account.mapbox.com 重新完整复制令牌，并确认它的权限范围包含 Directions。"
  - q: "“这不是 Mapbox 访问令牌。”"
    a: "Mapbox 令牌以 pk.（公开）或 sk.（秘密）开头。请从您的 Mapbox 账户复制一个。"
  - q: "“您的 Mapbox 密钥已超出限额（429）”"
    a: "请求过于频繁，或账户的用量已用完。请在 account.mapbox.com 中查看。"
  - q: "“StarPilot 需要 Mapbox 秘密令牌（sk.）。”"
    a: "在“设置 › 地图与导航”中点按 **Mapbox 令牌** 旁的 **更改**。在 **秘密令牌（sk.），可选** 中添加令牌，点按 **检查并保存**，然后再次点按 **发送您的 Mapbox 密钥**。"
  - q: "“您的 Mapbox 密钥已在 comma 上。请重启 comma 以使用它。”"
    a: "分支版本在启动时读取密钥。请在停车时重启 comma，然后再次发送地点。"
  - q: "首页上没有 **要去哪里？**"
    a: "导航从 CommaView 0.0.167 起向已登录的成员提供。未登录，或访问通行证校验不通过时，不会提供。在中国大陆不提供导航。"
  - q: "地图显示“车辆位置已关闭”"
    a: "导航需要您 comma 的位置。请在首页为这台 comma 开启 **车辆位置**。"
  - q: "地图显示“正在等待 GPS”"
    a: "导航会在 comma 首次定位后开始。请在开阔的天空下稍等片刻。"
  - q: "“单次行程太远”"
    a: "导航只规划 1500 公里（930 英里）以内的路线。请先选择途中的一个停靠点，再从那里继续。"
  - q: "没有 **发送到 comma**"
    a: "它只会在路线预览中显示，而且只适用于导航可以接收目的地的分支版本：StarPilot、carrotpilot，或 openpilot 和 sunnypilot 的导航（alpha）。Mapbox 临时搜索结果无法发送，也不会自动发送。"
  - q: "“无法连接到你的 comma 来发送这次行程。”"
    a: "请将这部手机连接到与 comma 相同的网络，然后点按 **重试**。"
  - q: "“comma 上 openpilot 的导航（alpha）已关闭。”"
    a: "请在停车时点按 **开启导航（alpha）**。在每次启动都会关闭它的正式版构建上，目前还无法让它保持开启。"
related: [live-view, car-screens, overlays]
---

## Live View 中的地图

**设置 › 地图与导航 › Live View 地图** 决定地图放在哪里：

- **布局**：**自动**（有空间时在视频旁，否则在角落）、**视频旁** 或 **角落**。comma 3X、comma four、StarPilot 和 Surround 画面总是把地图放在视频旁。
- **视频旁的宽度** 通过在 Live View 中拖动分隔线来设置。**重置** 会恢复默认。
- **角落** 在 CommaView 自己的行车画面中，会把地图融入视频的角落，紧挨着您车道上的箭头。
- **地图主题**：**与应用相同**（默认：CommaView 使用浅色时为浅色，使用深色时为深色）、**自动**（按 comma 所在地，日出到日落使用浅色）、**与手机相同**、**浅色** 或 **深色**。它适用于每张地图：Live View 的地图、首页的位置卡片、**车辆位置** 和路线预览。

## 语音引导和您的地点

- **语音引导** 用来开启或关闭语音提示。地图旁的扬声器按钮 **导航语音静音** 是同一项设置。
- **使用您的语言**：下一处转弯提示和语音跟随应用的语言，支持德语、西班牙语、法语、日语、韩语、葡萄牙语、土耳其语、乌克兰语和简体中文。路线服务暂不支持泰语和繁体中文，因此这两种语言下的导航仍为英语。如果手机没有该语言的文字转语音语音包，会用英语语音播报；页面会说明如何添加。
- **您的地点**：**家** 和 **公司**，以及 **最近的地点**，都保存在这部手机上。**清除** 会删除最近的地点。

## 来自其他应用的地点

在 Google Maps 或 Apple Maps 中分享一个地点，然后选择 **用 CommaView 导航**（在 iPhone 和 iPad 上是 **CommaView**）。它的路线预览会在首页您 comma 的卡片上打开；没有坐标的地址会打开搜索，并已填好该地址。短链接（maps.app.goo.gl）会先跳转到对应的地点。

## Mapbox

**Mapbox 导航** 会用您自己的 Mapbox 账户规划带实时路况的路线。您的令牌加密保存在手机上，只会发送到 Mapbox 和您自己 comma 的导航，绝不会发送到 CommaView。它们的用量计入您的 Mapbox 账户，受 Mapbox 条款约束。**清除** 会从手机上删除两个令牌。您发送到 comma 的令牌会一直留在那里，直到您从 comma 上清除。

## 隐私

您的 Stadia Maps 密钥和 Mapbox 令牌加密保存在这部手机上，绝不会被记录到日志或放进支持数据包。路线请求带着它们从您的手机发往 Stadia Maps 或 Mapbox；不会发送任何内容到 CommaView 的账号服务。标准搜索使用 Photon 查找 comma 附近的地点。开启 **Mapbox 导航** 后，搜索请求会发往 Mapbox Search Box。Mapbox 会收到 Search Box 所需的搜索词和附近位置信息，以及地图请求。使用 **停车场** 和 **充电** 时，系统会向 Mapbox 发送类别和原目的地坐标。驾车路线使用当前位置和候选地点，步行路线使用候选地点和原目的地。清除密钥或退出登录，就会把它从手机上删除。

## 安全

请在停车时设置好行程，让下一处转弯提示和语音来引导您。手机导航不会控制转向或制动。如果将目的地发送到 comma，分支软件可能会在转弯前减速。行驶中请勿操作 CommaView：按照 openpilot 的要求，眼睛看路，双手握住方向盘。
