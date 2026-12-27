---
title: "タブレットや車の画面で CommaView を使う"
description: "CommaView の Live View を大きな画面で：Android カーナビ、車の画面につなぐ Android AI ボックス、マウントしたタブレット。インストール、ネットワーク、ペアリング、レイアウト。"
topic: screens
order: 3
kind: walkthrough
lede: "comma 3X と comma four の画面は小さめです。CommaView は comma の Live View を、Android カーナビ、車の画面につなぐ Android AI ボックス、マウントしたスマートフォンやタブレットといった大きな画面に表示します。車の画面では CommaView が個別に動き、comma とペアリングします。"
parked: true
updated: 2026-12-26
needs:
  - title: "Android 8 以降、または iPad"
    text: "Android 8 以降で動き、アプリをインストールできるカーナビ、AI ボックス、スマートフォン、タブレット。マウントした iPad や iPhone でも使えます。"
  - title: "招待"
    text: "CommaView の招待が届いたメールアドレス。my.commaview.com とアプリへのログインに使います。"
  - title: "スマートフォンの CommaView"
    text: "いちばん簡単なのは、先にスマートフォンから comma をセットアップし、その後で車の画面をペアリングする方法です。[CommaView をセットアップ](/ja/guides/setup)。"
howItWorks:
  - title: "comma"
    text: "インターネットではなく、ローカルネットワークで Live View を送ります。"
    edge: "テザリングまたは Wi‑Fi"
  - title: "車の画面"
    text: "個別の CommaView が動き、comma とペアリングします。"
steps:
  - id: install
    title: "画面を選ぶ"
    body: |
      - **Android カーナビ。** Android 8 以降で動く社外品のカーナビ。スマートフォンと同じように CommaView をインストールでき、運転中も車の画面で動きます。
      - **Android の「AI ボックス」。** 車の有線 CarPlay や Android Auto のポートに差し込み、そこに自身の Android 画面を表示する小型の Android コンピューター。CommaView はスマートフォンではなくボックス上で動きます。[Android AI ボックスで CommaView を使う](/ja/guides/ai-box)をご覧ください。
      - **マウントしたスマートフォンやタブレット。** 視界を妨げないダッシュボードやエアコン吹き出し口のマウントに付けた、Android のスマートフォンやタブレット、iPhone、iPad。最も簡単で、多くの人が使っている方法です。
      - [車のブラウザに Live View を表示する](/ja/guides/browser-view)

      **使えないものとその理由**

      - **スマートフォンからの CarPlay と Android Auto。** CommaView は CarPlay や Android Auto のアプリではありません。これらのプラットフォームは、走行中にスマートフォンのアプリが映像を表示することを許可していません。
      - **スマートフォンの画面を車にミラーリングする方法。** CarPlay や Android Auto 経由でスマートフォンの画面をミラーリングするアダプターには対応していません。代わりに、CommaView 自体が動く Android AI ボックスかカーナビを使ってください。
      - **Google 搭載（Android Automotive）。** これらの車は専用の Play ストアからしかアプリをインストールできず、そこに CommaView はありません。

      [アプリを入手してログイン](/ja/guides/setup#step-get-the-app)

      Android では Google Play が必要です。comma のセットアップが済んでいる場合は、サインインまでで止めます。

      Beta の間はアクセスパスの更新のためにときどきインターネットが必要なので、少なくともたまにはインターネットにつながる Wi‑Fi に接続してください。
  - id: network
    title: "comma と同じネットワークにつなぐ"
    body: |
      Live View はローカルネットワークを通って comma から車の画面に直接届きます。同じネットワークにあればよく、車内ではたいていテザリングを使います。車の始動と同時に自動で立ち上がるものを選ぶのが、たいてい一番手間がかかりません。
    note: "車の画面の VPN はオフにしてください。テザリングによっては接続したデバイス同士を隔離するものがあります。あるテザリングで車の画面が comma を見つけられない場合は、別のものを試してください。詳しくは[車内で接続する](/ja/guides/connect-in-the-car#step-network)をご覧ください。"
  - id: pair
    title: "comma とペアリングする"
    body: |
      スマートフォンからすでに comma に CommaView を入れている場合は、セットアップし直すのではなく、車の画面をペアリングします。車の画面は専用の鍵を受け取ります。

      [スマートフォンで「別のスマートフォンをペアリング」を開く](/ja/guides/another-phone#step-device-settings)

      カメラがない場合は comma の IP アドレスと 12 文字の **招待コード** を入力します。ハイフンは省略できます。
  - id: fit
    title: "画面に合わせる"
    body: |
      横長の画面では、CommaView はダッシュボードとしてレイアウトされ、ナビゲーションは横のレールに入ります。本体の文字サイズは、ひと目で読める大きさにしておいてください。CommaView はそのサイズで使える広さに合わせてレイアウトします。

      Live View の操作ボタンは運転席側に並びます。**自動** では comma が報告する側に従います。自分で設定するには **設定 › 表示 › 運転席の位置** で **自動**、**左ハンドル**、**右ハンドル** から選びます。すべての画面で操作ボタンが左右反転します。
    tabs:
      - label: "タブレット"
        body: "初期設定では、幅に余裕があれば上段にウィジェットが 2 つ並び、その下に表彰台が横幅いっぱいに表示されます。"
      - label: "カーナビ"
        body: "スペースがあれば、ホームの週間合計の下に日ごとの走行距離が表示されます。"
        screen: car-home
        pins:
          - target: home-tab
            text: "**ホーム**"
          - target: open-live-view
            text: "**Live View を開く**。"
      - label: "AI ボックス経由"
        body: |
          [車が切り取る端からアプリを内側に寄せる](/ja/guides/ai-box#step-edges)
  - id: live-view
    title: "Live View を開いて再生を確認する"
    body: |
      車の電源を入れた状態で **Live View を開く** をタップします。操作ボタンは道路の横、運転席側のレールに並び、縦の短い画面ではコンパクトになります。
    tabs:
      - label: "タブレット"
        body: "**詳細** は映像の横のペインに開きます。"
        screen: tablet-live-view
        pins:
          - target: details-pane
            text: "映像の横の詳細。"
          - target: record-button
            text: "**録画**。"
          - target: go-live-button
            text: "**配信を開始**。"
      - label: "カーナビ"
        body: "レールには、録画、走行画面の切り替え、ドライバーカメラ、詳細、終了が並びます。"
        screen: car-live-view
        pins:
          - target: record-button
            text: "**録画**。"
          - target: onroad-screen-button
            text: "走行画面の切り替え。"
          - target: driver-cam-button
            text: "**ドライバーカメラ**。"
          - target: details
            text: "ドライバーカメラの下の **詳細**。"
          - target: exit
            text: "**終了**。"
  - id: auto
    title: "自動で開くようにする"
    body: |
      **設定 › 表示** の **Live View を開いています** で：

      - [接続したら Live View を開く](/ja/guides/live-view#step-auto)：車の電源が入った状態で comma が接続すると、自動で Live View を開きます。
      - **このデバイスの起動時に CommaView を開く**：車と一緒に再起動するカーナビ向けです。再起動せずスリープするものには、起動するアプリの一覧が別にある場合があります。
      - **Bluetooth 接続時に自動で開く**：選んだデバイス（車、カーナビならスマートフォン）が接続したときに開きます。

      **他のアプリの上に重ねて表示** が許可されていれば、CommaView は自動で開きます。許可されていない場合は、開くかどうかを通知で尋ねます。

      あとの 2 つは Android だけのものです。iOS ではアプリが自動で開くことはできません。iPad や iPhone では、代わりに **ショートカットで Live View を開く** と **接続時に通知** がここにあります。
    screen: settings-display-opening-live-view
    pins:
      - target: opening-live-view
        text: "このデバイスの起動時に CommaView を開く · Bluetooth 接続時に自動で開く"
check: "車の電源を入れると車の画面で Live View が開き、配信状態のピルに **ライブ** と表示され、すべての操作ボタンが画面の端の内側にあります。"
fixes:
  - q: "同じ comma で車の画面とスマートフォンの両方を使えますか？"
    a: "はい。それぞれを comma とペアリングしてください。Live View を使えるのは一度に一方だけなので、先にもう一方の Live View を閉じます。Live View に **Live View は別のデバイスで開かれています** と表示され、もう一方でホームに戻ると自動で始まります。"
  - q: "車の画面が comma を見つけられない"
    a: "[comma の IP アドレスを調べる](/ja/guides/comma-not-found#step-address)"
  - q: "ランタイムのアップデート後、車の画面に映像が届かなくなった"
    a: "[先に CommaView をアップデートする](/ja/guides/update-runtime#step-app-first) · 猶予期間はペアリング済みの端末にのみ適用され、早めに終了することがあります。 [古い CommaView を使っているスマートフォン](/ja/guides/another-phone#古い-commaview-を使っているスマートフォン)"
related: [ai-box, browser-view, another-phone, connect-in-the-car]
---

## テスト済みのハードウェア

CommaView チームが実際に走行して使った車の画面です。CommaView は Android 8 以降のデバイスならどれでも動くはずですが、確認済みなのは次のものです。

| デバイス | 種類 | 確認した内容 |
| --- | --- | --- |
| **Doro head unit**（Qualcomm QCM6125、Android 13、1280 × 720） | カーナビ | 市街地走行での Live View（2026 年 10 月）。 |
| **Dasaita 10.2″ head unit**（1280 × 720、2013〜2018 年式の Toyota RAV4 に搭載。[詳しく](/blog/android-head-unit-commaview)） | カーナビ | 走行中の Live View、停車中の録画のアップロード。 |

**テストにご協力ください。** 車の画面はそれぞれ異なります。カーナビやボックスで CommaView を使っている場合は、[結果を教えてください](#車の画面について教えてください)。確認できたらここに追加します。

## 車の画面について教えてください

報告に機種と画面サイズが含まれるよう、車の画面そのものから送ってください。

1. カーナビやボックスの CommaView で **設定 › サポートと診断** を開き、**問題を報告、またはアイデアを送る** をタップします。
2. **アイデア** を選び、**この端末の診断データ** をオンにします（アイデアではオフになっています）。メーカー、機種、画面サイズがわかります。
3. メモに、車、カーナビやボックス（ブランドと機種）、接続方法（誰のテザリングか、または Wi‑Fi）、うまくいったこととうまくいかなかったことを書いて、**送信** をタップします。

送った内容と返信は、[my.commaview.com](https://my.commaview.com/feedback) の Your feedback で確認できます。まだ Beta に参加していない、またはアプリが起動しない場合は、[CommaView Discord](https://discord.gg/UuMhz9K8ft) で教えてください。

## 安全のために

- インストール、ペアリング、レイアウトの設定は停車中に行ってください。運転する前に Live View が再生されることを確認してください。
- 運転中に CommaView を操作しないでください。openpilot が求めるとおり、目は道路に、手はハンドルに。
- comma 自身のアラートと車の計器が最優先です。CommaView は comma が見ているものを表示するだけです。
- スマートフォンやタブレットは、視界やエアバッグを妨げない場所に取り付け、車内の画面に関する地域の規則に従ってください。
