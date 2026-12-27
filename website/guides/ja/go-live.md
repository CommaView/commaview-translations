---
title: "YouTube、X、Twitch、Kick、Facebook やほかのサーバーにライブ配信する"
description: "Live View に表示される道路と走行画面を、YouTube、X、Twitch、Kick、Facebookや任意の RTMP サーバーに 720p または 1080p で配信します。一度設定すれば、あとは Live View から配信できます。"
topic: screens
order: 5
kind: walkthrough
lede: "**配信を開始** は、Live View に表示される道路と走行画面を、スマートフォンから YouTube、X、Twitch、Kick、Facebookや任意の RTMP サーバーに 720p または 1080p で配信します。設定で一度セットアップすれば、あとは Live View から開始できます。"
parked: true
updated: 2026-12-26
needs:
  - title: "Live View が使えること"
    text: "Android スマートフォン、iPhone、または iPad の CommaView が comma とペアリング済みであること。まだの場合は [CommaView をセットアップ](/ja/guides/setup)してください。"
  - title: "配信先"
    text: "YouTube にログインするか、YouTube、X、Twitch、Kick、Facebook またはほかの RTMP サーバーからストリームキーを取得します。"
  - title: "スマートフォンのインターネット"
    text: "comma の Wi‑Fi にインターネットがない場合、配信はスマートフォンのモバイルデータを使います。720p で 1 時間あたり約 1.4 GB です。"
howItWorks:
  - title: "comma"
    text: "いつもどおり Live View をスマートフォンに送ります。"
  - title: "スマートフォン"
    text: "Live View が描画する内容を、毎秒 20 フレーム、720p または 1080p で配信します。"
    edge: "インターネット"
  - title: "YouTube、X、Twitch、Kick、Facebook またはあなたのサーバー"
    text: "視聴を許可した人に表示します。"
steps:
  - id: settings
    title: "設定 › ライブ配信 を開く"
    body: |
      **設定** を開き、**ライブ配信** をタップします。設定するまで、その行には **設定する** と表示されます。
    screen: settings-streaming-row
    pins:
      - target: live-streaming-row
        text: "**ライブ配信**。"
  - id: destination
    title: "配信先を選ぶ"
    tabs:
      - label: "YouTube でログイン"
        body: |
          **YouTube でログイン** をタップします。ブラウザで Google のログインが開くので、アカウントとチャンネルを選びます。ログインすると、ライブ配信のたびにチャンネルに配信枠が作られ、YouTube が自動で開始します。ストリームキーも、YouTube Studio で押すボタンもありません。その後、**配信先** カードにチャンネルと **ログイン済み** が表示されます。
        screen: settings-live-streaming
        pins:
          - target: destination-row
            text: "YouTube でログイン"
        note: "Google 自身のログインページは載せていません。"
      - label: "ストリームキーまたはサーバー"
        body: |
          **ストリームキーを使う**（または **配信先を設定**）をタップし、**プラットフォーム** で **YouTube**、**X**、**Twitch**、**Kick**、**Facebook** か **その他のサーバー** を選んで、ストリームキーを貼り付けます。YouTube の場合は、YouTube Studio で 作成 › ライブ配信を開始 › ストリーム を開いてストリームキーをコピーし、映像が届いたら配信が始まるよう、そこで自動開始をオンにします。ほかのサーバーの場合は、その `rtmp://` または `rtmps://` アドレスも貼り付けます。**配信先を保存** をタップします。

          - **X** — Media Studio Producer で同じソースの RTMPS URL とストリームキーをコピーします。 「配信を開始」で配信が始まったら、Media Studio Producer で各配信を開始してください。
          - **Twitch** — Twitch の Creator Dashboard › Settings › Stream で、プライマリストリームキーをコピーしてください。 Twitch は配信が届くとライブになります。
          - **Kick** — Creator Dashboard で Stream URL とその横のストリームキーをコピーします。 Kick は配信が届くとライブになります。
          - **Facebook** — Facebook の Live Producer で「ストリーミングソフトウェア」を選び、永続ストリームキーをオンにしてコピーしてください。オンにしないと、配信ごとにキーが変わります。 配信が Facebook の Live Producer に届いたら、そこでライブを開始してください。
        screen: settings-live-streaming-destination
        pins:
          - target: platform
            text: "**プラットフォーム**。"
          - target: stream-key
            text: "ストリームキー。このスマートフォンだけに保存され、送り先のサーバーにだけ送られます。"
          - target: save
            text: "**配信先を保存**。"
        note: "`rtmp://` ではストリームキーが暗号化されずに送られます。サーバーが対応していれば `rtmps://` を使ってください。"
  - id: choices
    title: "視聴できる人、画質、音声を確認する"
    body: |
      - **視聴できる人**（YouTube にログインしている場合）：**公開**、**限定公開**、**非公開**。最初は **限定公開** です。YouTube のストリームキーの場合は YouTube Studio で選びます。視聴者には、あなたがどこを走っているかが見えます。 X、Twitch、Kick では誰でも視聴できます。 ライブを開始する前に、Live Producer で視聴できる人を選んでください。
      - **タイトルと説明**（YouTube にログインしている場合）：各配信の名前。日付、車などを入れるチップがあります。
      - **画質**：720p または 1080p。それぞれ 1 時間あたりのモバイルデータの目安が表示されます。
      - **サウンド**：comma のマイクかこのスマートフォンのマイクを選ばない限りオフです。車内の全員、同乗者の声も入ります。音声は配信とライブコピーにだけ入り、CommaView には送られません。
      - **通話中はマイクをミュート** 初期設定ではオンです。この端末の通話だけが対象で、検出できない場合もあります。音楽の再生だけではミュートになりません。

      **配信を始める前に** に、データ使用量、ドライバーカメラ、配信が止まるタイミングがまとめられています。
    screen: settings-live-streaming
    pins:
      - target: sound-row
        text: "**サウンド**。"
  - id: go
    title: "Live View で「配信を開始」をタップする"
    body: |
      [Live View](/ja/guides/live-view#step-open) を開き、**配信を開始** をタップします。**開始中…** と表示された後、配信時間が表示されます。出発する前に開始し、その後は触らないでください。

      タイマーの横にあるマイクの状態を確認し、タイマーをタップして操作メニューを開きます。 私的な会話や別の端末での通話の前に **ミュート** をタップします。同時に録画中のライブコピーも無音になります。自動でミュートになった場合は、通話終了後に **ミュートを解除** をタップして音声を再開します。 小さい画面では [その他](/ja/guides/live-view#step-controls) にあります。
    warn: "**ドライバーカメラ** がオンの間は配信にドライバーカメラが映り、**ドライバーカメラ** に **ライブ** と表示されます。ドライバーカメラを配信に映したくない場合は、**ドライバーカメラ** をオフにしてください。"
    screen: phone-live-view-go-live
  - id: share
    title: "視聴リンクをシェアする"
    body: |
      **詳細** で、配信の行に **配信中** と配信時間、送信レート、データ使用量、ネットワークが表示されます。YouTube にログインしている場合は、その下の **視聴リンクをシェア** で配信の `youtu.be` リンクをシェアできます。
  - id: stop
    title: "駐車したら配信を停止する"
    body: |
      タイマーをタップし、**ライブ配信を停止** を選んで確定します。 Live View を離れたとき、映像が止まってから 1 分後にも自動で停止します。Android では、アプリを切り替えたりスマートフォンをロックしたりしても続き、通知に **停止** があります。iPhone と iPad では、先に 設定 › ライブ配信 で **画面オフでも動作を続ける** をオンにします。配信中は CommaView がスマートフォンの位置情報を使い、画面がオフでもほかのアプリが前面にあっても動作を続けます。
check: "Live View の **配信を開始** に配信中の色でタイマーが表示され、詳細に **配信中** と表示され、YouTube、X、Twitch、Kick、Facebook やサーバーで配信が再生されます。"
fixes:
  - q: "Live View に「配信を開始」がない"
    a: "ライブ配信がまだ設定されていません。詳細に **ここから配信するには、設定でライブ配信を設定してください** と表示されます。または、操作ボタンが収まらない場合は **その他** に入っています。 [非表示の操作ボタンを表示する](/ja/guides/live-view#step-controls)"
  - q: "「『設定 › ライブ配信』でストリームキーを追加してください」"
    a: "配信先がありません。**設定 › ライブ配信** で YouTube にログインするか、ストリームキーを追加してください。"
  - q: "ストリームキーで YouTube の配信が始まらない"
    a: "ストリームキーの場合は、YouTube Studio のライブ配信で毎回配信を開始するか、そこで自動開始をオンにしてください。YouTube でログインしている場合は自動で始まります。"
  - q: "X や Facebook で配信が始まらない"
    a: "「配信を開始」で配信が始まったら、Media Studio Producer で各配信を開始してください。 配信が Facebook の Live Producer に届いたら、そこでライブを開始してください。"
  - q: "「キーにスペースが含まれています」"
    a: "配信サービスからキーをもう一度コピーして貼り付けてください。"
  - q: "音が出ない"
    a: "Browser View はそのままで、無音の録画や配信を停止し、マイクを選んで再開してください。"
  - q: "配信が勝手に止まる"
    a: "送信が途切れると再接続の表示が出ます。カメラ映像が 1 分間途切れると配信は終了します。予期せず終了した場合は警告が残ります。"
  - q: "アプリが落ちたら YouTube 配信は終了しますか？"
    a: "YouTube にログインしている場合、開始時と再接続時に YouTube の配信確認を待ちます。自動停止はオフです。アプリが落ちたら YouTube Studio で続いている配信を終了してください。キーの場合はご自身の設定が適用されます。"
related: [live-view, browser-view, live-copy]
blogPost: commaview-0-0-165-go-live-send-to-commaview
---

## 配信ごとにコピーを残す

[配信画質で MP4 を自動保存する](/ja/guides/live-copy#配信中は)

## 配信に入るもの、入らないもの

- **入るもの：** 道路とそこに重ねた走行画面、そして **ドライバーカメラ** がオンの間のドライバーカメラ。
- **入らないもの：** Live View の操作ボタン、詳細、メッセージ。ナビの地図は、設定で選べる場合に **配信に地図を表示** をオンにしたときだけ、CommaView の隅の地図だけが入ります。 [Live View の地図](/ja/guides/navigation#live-view-の地図)
- 録画とライブ配信は独立しています。ドライブを録画しながら配信することもできます。

## 安全のために

ライブ配信の設定と開始は停車中に行い、その後は触らないでください。運転中に CommaView を操作しないでください。openpilot が求めるとおり、目は道路に、手はハンドルに。視聴者には、あなたがどこを走っているかが見えます。
