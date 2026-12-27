---
title: "Android AI ボックスで CommaView を使う"
description: "Android AI ボックスで、車の CarPlay や Android Auto の画面に Live View を表示します。差し込み、CommaView のインストール、comma のネットワークへの接続、ペアリング、画面合わせ。"
topic: screens
order: 4
kind: walkthrough
lede: "車に純正の **有線** CarPlay または Android Auto があれば、**Android AI ボックス** で CommaView の Live View を車の画面に表示できます。オーディオの交換も配線も不要です。ボックスは、スマートフォンを差し込む USB ポートにつなぐ小型の Android コンピューターです。CommaView はボックス上で動くので、スマートフォンは通話や地図に使えます。"
parked: true
updated: 2026-12-26
needs:
  - title: "有線の CarPlay または Android Auto"
    text: "純正の有線 CarPlay か有線 Android Auto で、データを通す USB ポートがあること。ボックスが車の方式に対応しているか確認してください。"
  - title: "本物の Android が動くボックス"
    text: "Google Play が使える Android 8 以降。my.commaview.com に表示される Google アカウントでログインできることを確認してください。 [どのボックスを買うか](/ja/blog/android-ai-box-commaview)。"
  - title: "スマートフォンの CommaView"
    text: "先にスマートフォンから comma をセットアップし、その後でボックスをペアリングします。[CommaView をセットアップ](/ja/guides/setup)。"
howItWorks:
  - title: "comma"
    text: "ローカルネットワークで Live View をボックスに送ります。"
    edge: "Wi‑Fi"
  - title: "AI ボックス"
    text: "ほかの Android デバイスと同じように CommaView を動かします。"
    edge: "USB"
  - title: "車の画面"
    text: "CarPlay を表示するのと同じように、ボックスの画面を表示します。"
steps:
  - id: plug-in
    title: "ボックスを差し込み、CommaView をインストールする"
    body: |
      ボックスを車の CarPlay または Android Auto の USB ポートに差し込み、起動させます。ひとまず、インターネットにつながる Wi‑Fi に接続します。

      [アプリを入手してログイン](/ja/guides/setup#step-get-the-app)
    note: "CommaView はボックスの Android モードで動かしてください。スマートフォンの CarPlay を中継するモードではありません。"
  - id: network
    title: "ボックスと comma を同じネットワークにつなぐ"
    body: |
      ボックス、スマートフォン、comma がローカルネットワーク上で相互に通信できる必要があります。 [ほかの接続方法](/ja/guides/connect-in-the-car#step-network)

      SIM カード付きのボックスは、たいていテザリングを共有できます。オンにして、comma の **設定 › ネットワーク** で comma を参加させます。
    note: "多くのボックスはワイヤレス CarPlay のためにスマートフォンとの接続にも Wi‑Fi を使い、その間は Wi‑Fi のインターネットが切れるものもあります。ボックスの VPN はオフにしてください。"
  - id: pair
    title: "ボックスを comma とペアリングする"
    body: |
      [ペアリング済みのスマートフォンで招待を表示します](/ja/guides/another-phone#step-device-settings)。ボックスで comma を選び、12 文字すべてを 4 文字ずつ 3 組に分けて入力します。カメラは不要です。
  - id: edges
    title: "車が切り取る端からアプリを内側に寄せる"
    body: |
      車によっては、ボックスが送る映像の端を切り取ってしまい、Android はそれを検知できません。**設定 › 表示 › 画面の端** を開きます。アプリの端を示す線が表示されるので、線が一周すべて見えるまで **−** と **+** で各辺を内側に動かし、**完了** をタップします。**リセット** でオフにできます。

      その後、ホーム、Live View、設定が内側に収まっているか確認します。
    screen: settings-screen-edges
    pins:
      - target: done
        text: "**−** と **+** で各辺を内側に動かし、**完了** で保存します。"
  - id: auto
    title: "自動で開くようにする"
    body: |
      **設定 › 表示** の **Live View を開いています** で：

      - **このデバイスの起動時に CommaView を開く**：車と一緒に再起動するボックス向け。
      - **Bluetooth 接続時に自動で開く**：スマートフォンを選びます。再起動せずスリープするボックス向け。
      - **接続したら Live View を開く**：車の電源が入った状態で comma が接続したら、すぐに Live View に入ります。

      [自動で開くようにする](/ja/guides/car-screens#step-auto)
  - id: check
    title: "Live View の再生を確認してから運転する"
    body: |
      車の電源を入れた状態で、ボックスで Live View を開きます。操作ボタンは運転席側のレールに並び、縦の短い画面ではコンパクトになります。運転する前に、映像が再生され、何も切れていないことを確認してください。
    screen: ai-box-live-view
    pins:
      - target: exit
        text: "一番下のボタンが欠けていないか確認します。"
    note: "ボックスの画面は映像として車に届くため、Live View は途中でもう一度エンコードされます。手に持ったスマートフォンより、少しぼやけて少し遅れると考えてください。"
check: "**ライブ** と表示され、映像が動き、操作バー全体が見えることを確認します。"
fixes:
  - q: "ボックスに CommaView をインストールできない"
    a: "CommaView は Google Play から入手するため、ボックスには my.commaview.com に表示された Google アカウントでログインした Google Play が必要です。Google Play のないボックスや、システムが閉じていてアプリの一覧が固定されたボックスには、今のところインストールできません。"
  - q: "ボックスが comma を見つけられない"
    a: "両方が同じネットワークにあること、ボックスがワイヤレス CarPlay のために Wi‑Fi を切っていないことを確認してください。[comma の IP アドレスを入力する](/ja/guides/connect-in-the-car#step-address)"
  - q: "映像がカクつく、または再生されない"
    a: "comma は道路カメラを 1928 × 1208 の HEVC（H.265）で送るため、安価なボックスのデコーダーでは力不足のことがあります。デコーダーが失敗すると、CommaView はボックスのほかのデコーダーを自動で試します。どれも使えない場合、Live View に **この comma の映像を再生できません** と表示されます。ボックスからサポートに報告を送ってください。 [サポートと診断を開く](/ja/guides/support-bundle#step-open)"
  - q: "「Live View は別のデバイスで開かれています」"
    a: "comma は一度に 1 台のスマートフォンかカーナビにだけ配信します。スマートフォンの CommaView でホームに戻ると、ボックスで Live View が自動で始まります。 [終わったら Live View を離れる](/ja/guides/live-view#step-leave)"
  - q: "スマートフォンの CarPlay も引き続き使えますか？"
    a: "はい。多くのボックスはスマートフォンの CarPlay や Android Auto をワイヤレスで中継し、それとボックスの Android を切り替えて使います。CommaView はボックスの Android モードで動きます。"
  - q: "ボックスに SIM カードは必要ですか？"
    a: "Live View には不要です。Beta の間、CommaView はアクセスパスの更新のためにときどきインターネットが必要ですが、自宅の Wi‑Fi、スマートフォンのテザリング、ボックスの SIM のどれでも構いません。"
related: [car-screens, browser-view, another-phone, connect-in-the-car]
blogPost: android-ai-box-commaview
---

## 4 種類の「CarPlay アダプター」

店では、まったく異なる 4 つのものが同じ名前で売られています。CommaView が動くのは 1 つだけです。

| 種類 | できること | CommaView が動くか |
| --- | --- | --- |
| **Android AI ボックス** | 車の画面で完全な Android が動き、スマートフォンと同じようにアプリをインストールできる | **動く** |
| **閉じた「動画」ボックス** | ロックされたシステムに、いくつかの動画配信アプリが組み込まれている | 動かない |
| **ワイヤレスアダプター** | 有線の CarPlay や Android Auto をワイヤレスにする。独自の Android はない | 動かない |
| **ポータブル CarPlay 画面** | スマートフォンの CarPlay 用の別画面。中身が Android でないことが多い | 動かない |

[CommaView に最適な Android AI ボックス](/ja/blog/android-ai-box-commaview)で、買う価値のあるボックスを比較しています。Tesla には CarPlay も Android Auto もないので、代わりに [Browser View](/ja/guides/browser-view) を使ってください。

Carlinkit か Ottocast のボックスを買うなら、[Carlinkit の公式ストア](https://carlinkitmall.com/?ref=Rhyno_Tech)と [Ottocast の公式ストア](https://www.ottocast.com/Rhyno_Tech)は私たちの紹介リンクです。そこで購入すると、あなたの負担なしで CommaView に手数料が入ります。

comma のランタイムをアップデートするときは、comma を見るほかのデバイスと同じように、先にボックスの CommaView をアップデートしてください。 [先に CommaView をアップデートする](/ja/guides/update-runtime#step-app-first)

## 安全のために

ボックスの設定は停車中に行い、その後は触らないでください。運転中に CommaView を操作しないでください。openpilot が求めるとおり、目は道路に、手はハンドルに。comma 自身のアラートと車の計器が最優先です。CommaView は comma が見ているものを表示するだけです。
