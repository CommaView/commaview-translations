---
title: "CommaView のダウンロードを確認する"
description: "ダウンロードした CommaView アプリが、私たちがリリースしたものとまったく同じか確かめます。パソコンやスマートフォンで、SHA-256 チェックサムを my.commaview.com のものと比べます。"
topic: account
order: 4
kind: reference
lede: "my.commaview.com では、どのダウンロードにも横に SHA-256 チェックサムが表示されます。ファイルの指紋のようなものです。ダウンロードしたファイルの指紋が同じなら、それは私たちがリリースしたファイルそのもので、途中で何も変わっていません。確認は任意で、1 分ほどで終わります。"
updated: 2026-11-28
needs:
  - title: "my.commaview.com のチェックサム"
    text: "my.commaview.com のダウンロードボタンの下、**SHA-256** の後にある、英字と数字 64 文字です。"
  - title: "ダウンロードしたファイル"
    text: "ふつうは **ダウンロード** にあり、`CommaView-1.2.3.apk` のような名前です（開発ビルドは `CommaView-Car-Test-…apk`）。"
check: "コマンドが **OK**（Mac、Linux）または **True**（Windows）と表示するか、2 つのチェックサムが 1 文字残らず同じなら確認できています。その後インストールします：[CommaView をセットアップ](/guides/setup)。"
fixes:
  - q: "一致しない"
    a: "そのファイルはインストールしないでください。削除して、[my.commaview.com](https://my.commaview.com) からもう一度ダウンロードし、再度確認してください。ファイル名のバージョンがページに表示されているものと同じかも確認してください。それでも一致しない場合は、my.commaview.com の **Feedback** からご連絡ください。"
  - q: "「No such file」や「cannot find path」と表示される"
    a: "コマンドが探している場所にファイルがないか、ファイル名が違います（2 回目のダウンロードは `CommaView-1.2.3 (1).apk` という名前になることがあります）。ファイルの正確な名前を使うか、ファイルをターミナルのウインドウにドラッグしてパスを入力してください。"
  - q: "確認は必須ですか？"
    a: "いいえ。Android は以前の CommaView の上に、私たちの鍵で署名されたアプリしかインストールしません。また、アプリは自分でダウンロードするアップデートのチェックサムを、インストールを提案する前に必ず確認します。最初のダウンロードを手で確認するのは、確実に確かめたい方のためです。"
related: [releases, setup]
---

## Mac の場合

**ターミナル**（アプリケーション › ユーティリティ）を開きます。ファイル名と my.commaview.com のチェックサムを使って次のように入力し、return キーを押します：

```sh
cd ~/Downloads
shasum -a 256 CommaView-1.2.3.apk
```

ファイルのチェックサムと名前が表示されます。my.commaview.com のものと比べてください。Mac に比べさせることもできます。`<チェックサム>` を my.commaview.com のチェックサムに置き換えると、一致した場合に `CommaView-1.2.3.apk: OK` と表示されます。

```sh
echo "<チェックサム>  CommaView-1.2.3.apk" | shasum -a 256 -c
```

## Linux の場合

ターミナルで：

```sh
cd ~/Downloads
sha256sum CommaView-1.2.3.apk
```

自動で比べるには（`OK` と表示されます）：

```sh
echo "<チェックサム>  CommaView-1.2.3.apk" | sha256sum -c
```

## Windows の場合

**PowerShell** を開きます（スタートから検索します）。次に：

```powershell
Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk"
```

チェックサムは大文字で表示されますが、問題ありません。大文字か小文字かは関係ありません。自動で比べるには（`True` と表示されます）：

```powershell
(Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk").Hash -eq "<チェックサム>"
```

## Android スマートフォンの場合

Android にはチェックサムを調べるツールが付いていません。Google Play のチェックサムアプリ（「hash checker」や「checksum」で検索）を使います。APK をそのアプリで開き、**SHA-256** を選んで、my.commaview.com のチェックサムを貼り付けて比べます。

スマートフォンでは省略してもかまいません。アプリは各アップデートを自分で確認します。リリースの署名については[CommaView のリリースのしくみ](/guides/releases#signed-and-matched)で説明しています。
