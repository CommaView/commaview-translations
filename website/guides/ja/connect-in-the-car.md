---
title: "自宅の Wi‑Fi なしで車内で接続する"
description: "車内でスマートフォンと comma を同じネットワークにつなぐ方法（スマートフォンのテザリング、comma のテザリング、車の画面のテザリング）と、CommaView が comma に接続できないときの対処。"
topic: start
order: 3
kind: walkthrough
lede: "Live View はインターネットではなく、ローカルネットワークを通って comma からスマートフォンに直接届きます。CommaView はどのネットワークかを問いません。スマートフォンと comma が同じネットワークにあればよいのです。車内ではたいていテザリングを使います。"
parked: true
updated: 2026-12-26
needs:
  - title: "CommaView のセットアップ済み"
    text: "comma がこのスマートフォンとペアリング済みであること。まだの場合は [CommaView をセットアップ](/ja/guides/setup)してください。"
  - title: "車の電源が入っている"
    text: "車の電源が切れていると comma はスリープします。車の電源を入れ、P レンジにしてください。"
howItWorks:
  - title: "comma"
    text: "接続しているネットワークで Live View と録画を提供します。"
    edge: "1 つのテザリング"
  - title: "スマートフォン"
    text: "ネットワークを変えてもペアリングは維持されます。"
steps:
  - id: network
    title: "スマートフォンと comma を同じネットワークにつなぐ"
    body: |
      車に合ったものを選んでください。車の始動と同時に自動で立ち上がるものが、たいてい一番手間がかかりません。comma をネットワークに参加させるには、comma 自身の画面の **設定 › ネットワーク** を使います。
    tabs:
      - label: "スマートフォンのテザリング"
        body: "スマートフォンのテザリングをオンにして、comma を参加させます。同じスマートフォンの CommaView はそのテザリング経由で comma に接続し、comma もそこからインターネットを使えます。"
      - label: "comma のテザリング"
        body: "comma のテザリングをオンにして（comma four では **設定 › ネットワーク › テザリングを有効化**、comma 3X では **設定 › ネットワーク › 詳細設定 › テザリングを有効化**）、スマートフォンの Wi‑Fi 設定から参加します。comma のテザリングではインターネットは使えません。"
      - label: "車の画面のテザリング"
        body: "AI ボックスやカーナビがテザリングを共有できる場合（SIM カード付きのものの多くは可能です）、オンにして comma と、使うならスマートフォンも参加させます。詳しくは[車の画面](/ja/guides/car-screens)をご覧ください。"
  - id: home
    title: "CommaView を開く"
    body: |
      comma が新しいネットワークで応答すると、ホームに **接続済み** と表示されます。

      オフラインのままなら[接続を確認](/ja/guides/comma-not-found#step-home)してください。別の VPN がローカル通信を遮断している場合は、一時停止して再試行します。
  - id: live-view
    title: "Live View を開く"
    body: |
      ホームで **Live View を開く** をタップします。

      [Live View の操作](/ja/guides/live-view#step-open) · [映像が出ない場合](/ja/guides/comma-not-found#step-live-view) · [その他のメッセージ](/ja/guides/comma-not-found#fixes)
    screen: phone-home
    pins:
      - target: open-live-view
        text: "ホームのメインボタン、**Live View を開く**。"
  - id: address
    title: "それでも見つからない場合はアドレスを入力する"
    body: |
      ネットワークが自動検出をブロックしている場合は、[comma の IP アドレスを入力](/ja/guides/comma-not-found#step-address)します。端末同士が通信できない場合は、別のアクセスポイントを使ってください。
check: "ホームで comma が **接続済み** と表示され、Live View で道路が再生され、走行経路が重ねて描かれます。"
fixes:
  - q: "CommaView が更新にインターネットが必要と表示する"
    a: "Beta の間、CommaView はときどきアクセスパスを更新します。comma のテザリングはインターネットとして扱われません。少しの間、スマートフォンをモバイルデータかインターネットにつながる Wi‑Fi に接続してください。"
related: [comma-not-found, car-screens, browser-view, setup-troubleshooting]
---
