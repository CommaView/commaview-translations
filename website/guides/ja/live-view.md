---
title: "Live View で comma を見る"
description: "Live View を開いて、comma の道路カメラと走行画面をスマートフォンで見ます。操作ボタン、詳細、問題があるときの表示について。"
topic: screens
order: 1
kind: walkthrough
lede: "**Live View** は、comma の道路カメラをライブで、走行画面（comma four、comma 3X、または CommaView 独自のもの）を重ねて表示します。映像はインターネットではなく、あなた自身のネットワークを通って comma から直接届きます。"
parked: true
updated: 2026-12-26
needs:
  - title: "CommaView のセットアップ済み"
    text: "スマートフォンの CommaView が comma とペアリング済みであること。まだの場合は [CommaView をセットアップ](/ja/guides/setup)してください。"
  - title: "車の電源が入っている"
    text: "openpilot は走行中にだけ映像を送ります。車の電源が切れていると Live View は待機し、車が始動すると自動で始まります。"
  - title: "1 つのネットワーク"
    text: "スマートフォンと comma が同じ Wi‑Fi かテザリングにつながっていること。車内では[車内で接続する](/ja/guides/connect-in-the-car)をご覧ください。"
steps:
  - id: open
    title: "ホームから Live View を開く"
    body: |
      **ホーム** で、comma が接続済みで車の電源が入っている状態で **Live View を開く** をタップします。数秒以内に道路が表示され、配信状態のピルに **ライブ** と表示されます。
    screen: phone-home
    pins:
      - target: open-live-view
        text: "ホームのメインボタン、**Live View を開く**。"
    note: "車の電源が切れていると、Live View に **comma はオンラインですが、走行していません** と表示されます。車が始動すると自動で始まり、**更新** ですぐに始めることもできます。"
  - id: controls
    title: "映像の下の操作ボタンを覚える"
    body: |
      縦向きでは、映像が表示領域の横幅いっぱいに広がり、その下に操作ボタンが並びます。

      - [**録画**](/ja/guides/live-copy#step-record) は Live View をスマートフォンの録画に保存します。
      - [**保存**](/ja/guides/record#step-recording) はドライブに目印を付けます。後でそこからクリップを作成できます。 映像をダブルタップすると場面を保存できます。保存ボタンは、駐車中に「詳細」の「操作をカスタマイズ」で戻せます。
      - [走行画面を選ぶ](/ja/guides/overlays#step-switch)
      - **配信を開始** は、設定済みなら Live View に表示される内容を配信します。[ライブ配信する](/ja/guides/go-live#step-go)をご覧ください。配信中はマイクアイコンの横にあるタイマーをタップすると、配信の操作パネルが開きます。
      - **ドライバーカメラ** は、映像の隅にドライバーカメラを表示します。この小窓は視聴者にも見えたり、ライブコピーに残ったりする場合があります。
      - **詳細** は、Live View の情報を開きます。
      - 対応する iPhone や iPad では、**フロート** をタップすると、ピクチャ・イン・ピクチャでほかのアプリの上に Live View を表示できます。

      スマートフォンの幅と文字サイズで収まらないものは **その他** に入ります。縮小されたり切れたりするものはありません。
    note: "録画中は、走行画面の切り替えと **ドライバーカメラ** が淡色表示になります。**録画** をタップする前に選んでおいてください。"
    screen: phone-live-view-save-moment
  - id: details
    title: "詳細を開く"
    body: |
      **詳細** をタップするか、画面下端のシートを引き上げます。配信の状態、映像、ランタイム、comma のソフトウェアとアドレス、配信中かどうかが表示されます。[**Browser View**](/ja/guides/browser-view#step-start) の行をタップすると専用のシートが開きます。リンクから **録画** と comma の **デバイス設定** を開けます。

      地図の出典を見るには、画面の隅にある地図の ⓘ をタップします。地図が小さくて ⓘ が表示されない場合は、**詳細 › 地図のクレジット** を開きます。
    screen: phone-live-view-details
  - id: turn
    title: "スマートフォンを横にする、または大きな画面を使う"
    body: |
      スマートフォンを横にすると映像が画面全体に広がり、操作ボタンは運転席側のレールに並びます。**詳細** は映像の横に開き、**終了** で Live View を離れます。レールには同じ操作ボタンが並びます。縦の短い画面ではコンパクトになります。[車の画面で CommaView を使う](/ja/guides/car-screens#step-live-view)
    screen: phone-live-view-landscape
  - id: auto
    title: "Live View が自動で開くようにする"
    body: |
      Live View を表示するためだけに置いたスマートフォンやカーナビでは、**設定 › 表示** を開き、**Live View を開いています** の **接続したら Live View を開く** をオンにします。車の電源が入った状態で comma が接続すると、Live View が自動で開きます。閉じると、次の機会まで閉じたままです。

      そのすぐ下の **ステータスバーを表示** をオンにすると、画面全体を使わずに、Live View の上にシステムの時計を表示します。
    screen: settings-display-opening-live-view
    pins:
      - target: open-live-view-when-connected
        text: "**接続したら Live View を開く**。"
  - id: leave
    title: "終わったら Live View を離れる"
    body: |
      駐車したら **終了** か戻るをタップします。Live View を離れると、ライブ配信、Browser View、[ライブコピー](/ja/guides/live-copy#step-choose)も終了します。Live View を開けるのは一度に 1 台のスマートフォンかカーナビだけなので、別の端末で開く前に、いま開いている端末で閉じてください。
check: "配信状態のピルに **ライブ** と表示され、道路が動き、詳細の配信状態が **良好** になっています。"
fixes:
  - q: "「comma はオンラインですが、走行していません」"
    a: "車の電源が切れているか、openpilot が起動していません。車が始動してから 30 秒以内に Live View が自動で戻ります。**更新** をタップしても構いません。"
  - q: "「この comma に接続できません」"
    a: "スマートフォンは comma と同じ Wi‑Fi か、comma のテザリングにつながっている必要があります。comma が応答すると Live View が再接続します。**再試行** をタップしても構いません。それでもだめなら、[CommaView が comma を見つけられない](/ja/guides/comma-not-found#step-network)をご覧ください。"
  - q: "「Live View は別のデバイスで開かれています」"
    a: "comma は一度に 1 台のスマートフォンかカーナビにだけ配信します。もう一方の CommaView でホームに戻ると、こちらで Live View が自動で始まります。"
  - q: "「車のデータが届きません」"
    a: "映像は届いていますが、車の速度、ウインカー、アラートが届いていません。comma を再起動すると直ります。"
  - q: "「映像が遅延」"
    a: "1 秒間、新しいフレームが届いていません。Live View は映像の横にそう表示し、映像が戻らなければ自動で再接続します。"
  - q: "「この comma の映像を再生できません」"
    a: "スマートフォンのどの動画デコーダーでも再生できませんでした。CommaView は試行を続けます。CommaView が調べられるよう、設定からサポートに報告を送ってください：[サポートに報告を送る](/ja/guides/support-bundle)をご覧ください。"
related: [navigation, overlays, record, browser-view, car-screens]
---

## Live View でのナビ

[CommaView でナビを使う](/ja/guides/navigation#step-where-to)

## 安全のために

Live View は停車中に開き、その後は触らないでください。運転中に CommaView を操作しないでください。openpilot が求めるとおり、目は道路に、手はハンドルに。comma 自身のアラートと車の計器が最優先です。CommaView は comma が見ているものを表示するだけです。
