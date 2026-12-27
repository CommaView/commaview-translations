---
title: "ドライブからクリップを作成する"
description: "駐車後、comma に残っている映像から必要な区間を選び、スマートフォンで切り出します。"
topic: recordings
order: 1
kind: walkthrough
lede: "駐車後、comma に残っている映像から必要な区間を選び、スマートフォンで切り出します。 [ライブコピー](/ja/guides/live-copy)を録画していなくても作成できます。"
parked: true
updated: 2026-12-26
steps:
  - id: choose
    title: "ドライブ"
    body: "駐車してから操作してください。comma の電源を入れたまま、ペアリング済みのスマートフォンを同じネットワークに接続し、**ドライブ** を開きます。"
    screen: drives-list
  - id: start
    title: "ドライブを探す"
    body: "日時でドライブを選び、タイムラインをドラッグしてプレビューを確認します。"
    screen: drive-editor
  - id: recording
    title: "保存した場面を使う"
    body: "同乗者は [Live View](/ja/guides/live-view#step-controls) の映像をダブルタップして場面を保存できます。 駐車後、ドライブで **保存済み** の付いた場面をタップすると、その前後のクリップができます。"
    screen: phone-live-view-save-moment
  - id: make-replay
    title: "開始位置と終了位置を調整する"
    body: "保存した場面がなければ、目的の位置に移動して **… から新しいクリップ** をタップします。選択範囲の両端をドラッグします。HUD を含めるには 10 分以内にします。"
    screen: clip-trim
  - id: export
    title: "書き出し"
    body: "ログがない場合でも映像が残っていれば道路映像のみを書き出せます。 **1 件のクリップを書き出し** をタップします。 **映像** → HUD 付き / 道路映像のみ\n\n**ファイル** → 個別のファイル / 1 つに結合\n\nHUD 付きで 1 つに結合するクリップは、ドライブのうち最大 12 分の範囲から選べます。個別のファイルで書き出すか、道路映像のみを選んでください。\n\n最後に **書き出し** をタップします。"
    warn: "HUD 付きクリップには車内映像が含まれることがあります。**ドライバーカメラ**には Live View の設定が引き継がれます。車内を映したくない場合は書き出す前にオフにしてください。"
    screen: clip-export
  - id: watch
    title: "クリップ"
    body: "完了したら **ドライブ › クリップ** で動画をタップします。 [クリップを共有する](/ja/guides/export-share#step-actions)"
    screen: drives-clips
check: "選んだ区間が再生されます。"
fixes:
  - q: "ドライブはまだありません"
    a: "フィルターで非表示の場合は **すべてのドライブを表示** をタップします。接続を確認し、求められたら comma の CommaView を更新します。"
related: [export-share, live-copy, live-view]
---
