---
title: "別のスマートフォンやタブレットを追加する"
description: "10 分間有効な招待で、別のスマートフォン、タブレット、車の画面に comma 用の専用の鍵を渡す方法と、鍵を持つスマートフォンの確認と削除。"
topic: start
order: 4
kind: walkthrough
lede: "comma を見るスマートフォンには、それぞれ専用の鍵があります。別のスマートフォン、タブレット、車の画面を追加するには、comma をすでに使っているスマートフォンで招待を表示し、新しい方で入力するかスキャンします。SSH も再セットアップも不要です。"
parked: true
updated: 2026-12-26
needs:
  - title: "鍵を持つスマートフォン"
    text: "comma とペアリング済みのスマートフォンが 1 台必要です。 [CommaView をセットアップ](/ja/guides/setup#step-choose-comma)"
  - title: "新しい端末の CommaView"
    text: "インストールしてログインしてください。 [アプリを入手する](/ja/guides/setup#step-get-the-app)。"
  - title: "同じネットワーク"
    text: "両方が comma と同じ Wi‑Fi か、comma のテザリングにつながっていること。"
howItWorks:
  - title: "スマートフォン"
    text: "comma に招待を求めます。コードまたは QR コードで、10 分間有効です。"
  - title: "新しいスマートフォン"
    text: "招待で参加し、専用の鍵を受け取ります。"
    edge: "ローカルネットワーク"
  - title: "comma"
    text: "鍵を持つすべてのスマートフォンに、新しいスマートフォンが鍵を取得したことを知らせます。"
steps:
  - id: device-settings
    title: "スマートフォンで「別のスマートフォンをペアリング」を開く"
    body: |
      comma をすでに使っているスマートフォンで、ホームから comma の **デバイス設定** を開き、**別のスマートフォンをペアリング** を開きます。
    screen: device-settings
    pins:
      - target: pairing-row
        text: "**別のスマートフォンをペアリング**：別のスマートフォンやタブレットが接続できる、短時間有効なコード。"
  - id: show-invitation
    title: "招待を表示する"
    body: |
      **鍵を持つスマートフォン** の下にある **別のスマートフォンを追加** で、この comma をまだ持っていないスマートフォン用の招待を表示します。**招待を表示** をタップします。
    screen: device-pairing
    clip: invitation
    pins:
      - target: show-invitation
        text: "**招待を表示**。"
      - text: "この comma の鍵を持つスマートフォン。このスマートフォンが先頭です。"
  - id: invitation
    title: "招待を画面に表示したままにする"
    body: |
      **別のスマートフォンを追加** に、3 つのグループに分かれたコード、QR コード、comma の IP アドレスが表示されます。10 分間有効で、1 回だけ使えます。期限が切れたら新しい招待を表示してください。 4 文字ずつ 3 組、計 12 文字を入力します。ハイフンは省略できます。
    screen: invitation-dialog
    pins:
      - target: code
        text: "新しいスマートフォンで入力するコード。"
      - target: qr
        text: "またはスキャンする QR コード。"
      - text: "**残り … で期限切れ**：表示してから 10 分間。"
  - id: add-comma
    title: "新しいスマートフォンで comma を追加する"
    body: |
      新しいスマートフォンで、**comma を接続** の **CommaView を実行している comma をペアリング** をタップします。すでに comma が登録されている場合は、代わりにホームの **comma を追加** をタップします。

      comma が **このネットワーク上** に表示されます。それをタップするか、**QR コードをスキャン** をタップして招待をスキャンします。表示されない場合は **アドレスとコードを入力** をタップします。 [comma の IP アドレスを調べる](/ja/guides/comma-not-found#step-address)
    screen: add-comma
    pins:
      - target: found-comma
        text: "このネットワーク上で見つかった comma。"
      - target: scan-qr
        text: "**QR コードをスキャン** で招待をスキャンします。"
      - target: enter-address
        text: "表示されない場合は **アドレスとコードを入力**。"
  - id: pair
    title: "招待を入力してペアリングする"
    body: |
      **comma の IP** を確認し、**招待コード** に招待を入力して（または QR ボタンをタップしてスキャンして）、**comma をペアリング** をタップします。新しいスマートフォンが専用の鍵を受け取り、ホームに comma が表示されます。
    screen: pair-comma-dialog
  - id: new-key
    title: "ほかのスマートフォンで確認する"
    body: |
      鍵を持つ各スマートフォンに、**新しいスマートフォンが鍵を取得しました** と、その名前と日時が通知されます。**自分のものです** をタップします。自分のものでなければ **削除** をタップします。**スマートフォンを確認** で **別のスマートフォンをペアリング** が開き、鍵を持つすべてのスマートフォンが一覧表示されます。
    screen: new-phone-key-alert
    pins:
      - target: mine
        text: "自分のスマートフォンやタブレットなら **自分のものです**。"
      - target: review
        text: "**スマートフォンを確認** で鍵を持つすべてのスマートフォンを一覧表示します。"
check: "新しいスマートフォンのホームに comma が表示され、Live View が開きます。最初のスマートフォンでは、**別のスマートフォンをペアリング** の **鍵を持つスマートフォン** に表示されます。"
fixes:
  - q: "「その招待では参加できませんでした」"
    a: "IP アドレスと 12 文字すべてを確認します。使用済みまたは期限切れの場合は、ペアリング済みのスマートフォンで [招待を表示](/ja/guides/another-phone#step-show-invitation) をタップします。"
  - q: "「この comma のランタイムはスマートフォンの鍵より前のものです」"
    a: "先に comma のランタイムをアップデートしてください：[comma のランタイムをアップデートする](/ja/guides/update-runtime#step-app-first)。その後に招待を表示します。"
  - q: "「この comma に接続できません」"
    a: "両方のスマートフォンが comma と同じ Wi‑Fi か、comma のテザリングにつながっている必要があります。[車内で接続する](/ja/guides/connect-in-the-car)。"
  - q: "ペアリング済みのスマートフォンが手元にない場合"
    a: "[CommaView をセットアップ](/ja/guides/setup#step-choose-comma)"
related: [car-screens, update-runtime, connect-in-the-car, setup]
blogPost: commaview-0-0-166-languages-browser-view
---

## スマートフォンを削除する

鍵を持つスマートフォンで comma の **デバイス設定** を開き、**別のスマートフォンをペアリング** を開きます。一覧からスマートフォンを選び、**削除** をタップします。そのスマートフォンは、招待または comma のセットアップでもう一度追加されるまで、この comma に接続できなくなります。

## 古い CommaView を使っているスマートフォン

[車載画面を含むすべての端末で、先に CommaView をアップデートしてください。](/ja/guides/update-runtime#step-app-first)

最初のスマートフォンが鍵を受け取ってから 90 日間は、ペアリング済みの端末で共有トークンを使えます。期間内に各端末をアップデートして再接続すると、専用の鍵を受け取れます。

**今すぐ停止** をタップすると、鍵のない端末はすぐに接続できなくなります。先に一覧を確認してください。
