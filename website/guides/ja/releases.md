---
title: "CommaView のリリースのしくみ"
description: "CommaView アプリと comma のランタイムのリリース方法：アルファの後にベータ、Google Play と TestFlight からのアップデート、対になるランタイム、P レンジを待つアップデート。"
topic: account
order: 2
kind: reference
lede: "まず CommaView をアップデートします。comma のランタイムは、アプリに案内が表示された場合のみアップデートしてください。"
updated: 2026-12-26
steps:
  - id: version
    title: "使っているバージョンを確認する"
    body: |
      設定 › **このアプリについて** でインストール済みのバージョンを確認します。Android では、その下に **最新です** または利用可能なアップデートが表示されます。
    screen: support-about
    pins:
      - target: version
        text: "アプリのバージョン。"
      - target: up-to-date
        text: "**最新です**、または用意されたリリース。"
  - id: app-update
    title: "ストアからアプリをアップデートする"
    body: |
      Android では、ホーム上部または **このアプリについて** に **アップデート** が表示されたらタップし、Google Play の案内に従います。iPhone や iPad では TestFlight を開き、利用可能な最新の CommaView をインストールします。 画面の幅が狭いと更新アイコンだけが表示されることがあります。

      当サイトからインストールした旧 Android 版で最後のアップデートが案内されたら、指示に従って Google Play に移行してください。登録した comma、設定、録画はそのまま残ります。
  - id: runtime
    title: "ホームでランタイムの更新を確認する"
    body: |
      ホームに **ランタイムのアップデートの準備ができました** と表示されたら、[事前の準備](/ja/guides/update-runtime)を確認し、[アップデートの詳細を開きます](/ja/guides/update-runtime#step-open)。
related: [update-runtime, uninstall, setup]
---

## アルファの後にベータ

- 各バージョンは、まず少数のテスター向けに一連のアルファとしてリリースされます。
- アルファが問題なく使えると、そのバージョンのベータになり、招待された全員に届きます。
- Google Play と TestFlight が、あなたに合ったリリースを届けます。入手先は [my.commaview.com](https://my.commaview.com) に表示されます。 [CommaView を初めてインストールする](/ja/guides/setup#step-get-the-app)

## 署名付きで、対になっている

- Google Play や TestFlight のアプリはどれも署名付きのリリースビルドで、デバッグビルドではありません。
- アプリの各リリースには、テストに使ったランタイムが決まっていて、アプリは comma にそのランタイムだけをインストールします。
- 古いアプリに、テストしていないランタイムが提案されることはありません。アプリがインストールするものより新しいランタイムを持つ comma では、その旨が表示されます。CommaView をアップデートしてから、もう一度お試しください。

## comma を安全にアップデートする

- [アップデートの待機中](/ja/guides/update-runtime#step-queued) · [comma の再起動](/ja/guides/update-runtime#step-reboot)
- ランタイムはデバイス設定からいつでも削除できます：[comma から CommaView を削除する](/ja/guides/uninstall)。

## お知らせの届き方

- 新しいリリースの準備ができると、アプリが知らせます。
- [新機能](/whats-new)にすべての変更が載っています。
- 重要な変更はメールでお知らせします。アプリからはいつでもフィードバックを送れます（設定 › **サポートと診断**）。
