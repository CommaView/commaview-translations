---
title: "車のブラウザに Live View を表示する"
description: "Browser View · スマートフォンからローカル Wi-Fi 経由で車の対応ブラウザに Live View を送ります。車へのインストールは不要です。"
topic: screens
order: 2
kind: walkthrough
lede: "スマートフォンからローカル Wi-Fi 経由で車の対応ブラウザに Live View を送ります。車へのインストールは不要です。"
parked: true
updated: 2026-12-26
needs:
  - title: "Live View が使えること"
    text: "Android スマートフォン、iPhone、または iPad の CommaView が comma とペアリング済みであること。まだの場合は [CommaView をセットアップ](/ja/guides/setup)してください。"
  - title: "車内のブラウザ"
    text: "Tesla、Web ブラウザのあるほかの車、または車内のタブレットやノートパソコン。"
  - title: "1 つのネットワーク"
    text: "車と comma がスマートフォンのテザリングにつながっているか、3 台すべてが共有するネットワーク。"
howItWorks:
  - title: "comma"
    text: "いつもどおり Live View をスマートフォンに送ります。"
  - title: "スマートフォン"
    text: "映像を 8 桁のコードで保護した Web ページとして配信します。"
    edge: "テザリング"
  - title: "車のブラウザ"
    text: "ページを開きます。毎秒 20 フレーム、720p または 1080p、ブラウザは最大 4 台。"
steps:
  - id: hotspot
    title: "1 つのネットワーク"
    body: |
      車の Wi-Fi 設定で、スマートフォンや comma と同じネットワークに接続しているか確認してください。 [自宅の Wi‑Fi なしで車内で接続する](/ja/guides/connect-in-the-car#step-network)
  - id: start
    title: "Live View の詳細から Browser View を開始する"
    body: |
      [Live View](/ja/guides/live-view#step-details) → **詳細** → **Browser View**

      **詳細** で **Browser View** をタップします。開いたパネルのカードを読み、下部の **開始** をタップします。
    screen: live-view-browser-view
  - id: vpn
    title: "短いリンクを待つ"
    body: |
      スマートフォンがローカル HTTPS 用の証明書を設定するまで待ちます。**詳細** を開くと直接接続用アドレスと接続状況がわかります。
    screen: live-view-browser-view-on
  - id: open
    title: "車のブラウザに短いリンクを入力する"
    body: |
      カードに、`commaview.app/48291374` のような 8 桁のコード付きの短いリンクが表示されます。車のブラウザに入力して **開く** をタップします。車がオンラインで CommaView がログイン済みなら、ページがスマートフォンを見つけ、安全な接続で Live View を開きます。
    warn: "**車内にインターネットがない場合は？** 短いリンクにはインターネットが必要です。代わりにスマートフォン自身のアドレスを使ってください：[車内にインターネットがない場合](#車内にインターネットがない場合)をご覧ください。"
    screen: live-view-browser-view-row
  - id: bookmark
    title: "ページをブックマークする"
    body: |
      ページのアドレスは変わらないので、次回からは車がオンラインのときに、短いリンクを入力する代わりにブックマークを開いてください。 新しいコードを発行すると古いブックマークは使えません。
check: "映像が動くことを確認し、**詳細** でブラウザ数とフレームレートを確認します。 `Chrome · H.264 over HTTPS via the LAN name · 20 fps`. **停止** で Browser View を終了します。"
fixes:
  - q: "「車のブラウザを待っています」のまま何も開かない"
    a: "車の Wi-Fi 設定で、スマートフォンや comma と同じネットワークに接続しているか確認してください。 [自宅の Wi‑Fi なしで車内で接続する](/ja/guides/connect-in-the-car#step-network)"
  - q: "「このスマートフォンのテザリングをオンにして…」"
    a: "スマートフォンが Wi‑Fi にも、車と共有できるテザリングにもつながっていません。どちらかがオンになってから 5 秒以内にアドレスが表示されます。"
  - q: "先に進めない警告が表示される"
    a: "車がオンラインの状態で短いリンクを使うか、標準画質を使ってください（[車内にインターネットがない場合](#車内にインターネットがない場合)）。"
  - q: "ドライブに入れると映像が止まる"
    a: "車が描画を停止することがあります（`0 fps · hidden`）。報告には車種とソフトウェアのバージョンを添えてください。 [サポートバンドルを送る](/ja/guides/support-bundle#step-keep-diagnostics)"
related: [car-screens, ai-box, go-live]
blogPost: commaview-0-0-166-languages-browser-view
---

## 車内にインターネットがない場合

**Browser View** → **詳細**

スマートフォンに表示されたアドレスのみを使います。HTTPS では証明書の警告が出ることがあります。HTTP は簡易映像で暗号化されないため、信頼できるネットワークでのみ使ってください。

## カードの選択肢

- **Browser View の画質：720p または 1080p。** 1080p の方が鮮明ですが、スマートフォンとテザリングの負荷が大きくなります。選ぶまでは 720p です。
- **Live View と一緒に開始。** Live View を開くたびに Browser View が始まります。停止すると、次に Live View を開くまで停止したままです。
- **新しいコード。** 新しい 8 桁のコードを作成し、ほかの人に見られたアドレスを使えなくします。車で新しいアドレスを開いてください。
- **車内での操作。** 右下のメニューはドラッグで移動できます。Fit は全体を表示し、Fill は端が切れることがあります。操作ボタンの表示と非表示を切り替え、対応していれば全画面にできます。操作が有効なときは映像をダブルタップしてその瞬間を保存します。 [Live View からドライブを録画する](/ja/guides/record#step-recording)
- **ドライバーカメラ** も、Live View の **ドライバーカメラ** がオンの間は車に表示されます。

## 実行中

- **Android では、Browser View はスマートフォンをロックしても続きます。** ほかのアプリに切り替えても同様です。通知に「Browser View で Live View を表示中」と表示され、その **停止** で終了します。
- **iPhone と iPad では、Browser View は CommaView が画面に表示されている間動きます。** スマートフォンをロックしたりほかのアプリに切り替えたりしても続けるには、設定 › ライブ配信 で **画面オフでも動作を続ける** をオンにします。Browser View が動いている間、CommaView がスマートフォンの位置情報を使います。
- **Live View を離れると終了します。** ライブ配信やライブコピーと同じです。
- Browser View は無音です。新しい配信やライブコピーでは選択した[マイク](/ja/guides/go-live#step-choices)を使えます。[音が出ない場合](/ja/guides/go-live#fixes)は Browser View を開いたまま対象の配信やコピーを音声付きで再開してください。

## プライバシーとセキュリティ

- 映像は、スマートフォンのテザリングか Wi‑Fi 上の、コードを持つブラウザにだけ届きます。モバイルデータ経由や CommaView のサーバー経由では決して送りません。
- 1 台のデバイスから 1 分間に 10 回コードを間違えると、そのデバイスは 1 分間締め出されます。すでに視聴中のデバイスはそのまま続きます。
- Browser View の実行中、スマートフォンは短いリンクがスマートフォンを見つけられるよう、CommaView のアカウントサービスに、コード、ポート、テザリングまたは Wi‑Fi のプライベートアドレスを送ります。Browser View の実行中と、予期せず止まってから最大 2 時間は、コードを持つ人ならこれらとスマートフォンの `commaview.app` の名前を見られます。ただし、スマートフォンのテザリングか Wi‑Fi がなければ、どれも何も開けません。これらは Browser View を最後に使ってから 30 日後に削除されます。スマートフォンの `commaview.app` の名前と最後の証明書の日付は、アカウントがある間は残ります。証明書は公開されるため、その名前は Certificate Transparency のログに残りますが、あなた、車、comma については何も示しません。詳しくは[プライバシーポリシー](/privacy)をご覧ください。

## よくある質問

**AI ボックスや新しいカーナビが必要ですか？** いいえ。Browser View は車にすでにあるブラウザを使います。車に CarPlay や Android Auto がある場合は、[Android AI ボックス](/ja/blog/android-ai-box-commaview)を使えば車の画面そのもので CommaView を動かせます。 [Android AI ボックスで CommaView を使う](/ja/guides/ai-box)

**モバイルデータを使いますか？** 映像は使いません。スマートフォンからテザリング経由で車に届きます。短いリンクのページと、車自身によるテザリングの利用はモバイルデータを使います。

## 安全のために

Browser View の設定は停車中に行い、その後は触らないでください。運転中に CommaView を操作しないでください。openpilot が求めるとおり、目は道路に、手はハンドルに。comma 自身のアラートと車の計器が最優先です。CommaView は comma が見ているものを表示するだけです。
