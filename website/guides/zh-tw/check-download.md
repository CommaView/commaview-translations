---
title: "檢查您下載的 CommaView"
description: "確認您下載的 CommaView App 正是我們發布的那一個：在電腦或手機上，將它的 SHA-256 校驗碼與 my.commaview.com 上的校驗碼比對。"
topic: account
order: 4
kind: reference
lede: "my.commaview.com 會在每個下載檔旁邊顯示 SHA-256 校驗碼：它是檔案的指紋。如果您下載的檔案指紋相同，它就正是我們發布的檔案，傳輸途中沒有任何改動。這一步可以不做，只需要一分鐘。"
updated: 2026-11-28
needs:
  - title: "my.commaview.com 上的校驗碼"
    text: "它在 my.commaview.com 的下載按鈕下方，**SHA-256** 之後：由 64 個字母和數字組成。"
  - title: "您下載的檔案"
    text: "通常在 **下載項目** 中，檔名類似 `CommaView-1.2.3.apk`（開發建置：`CommaView-Car-Test-…apk`）。"
check: "指令輸出 **OK**（Mac、Linux）或 **True**（Windows），或是兩個校驗碼每個字元都相同。接著安裝它：[設定 CommaView](/guides/setup)。"
fixes:
  - q: "校驗碼不相符"
    a: "請不要安裝那個檔案。將它刪除，從 [my.commaview.com](https://my.commaview.com) 重新下載，然後再檢查一次。確認檔名中的版本與頁面上顯示的版本相同。如果仍然不相符，請透過 my.commaview.com 上的 **Feedback** 與我們聯絡。"
  - q: "「No such file」或「cannot find path」"
    a: "檔案不在指令尋找的位置，或檔名不同（第二次下載的檔案可能叫 `CommaView-1.2.3 (1).apk`）。請使用檔案的確切名稱，或將檔案拖進終端機視窗來輸入它的路徑。"
  - q: "一定要這樣做嗎？"
    a: "不用。Android 只會用我們的金鑰簽署的 App 覆蓋安裝之前的 CommaView，而且 App 在提供安裝之前，會先檢查它自己下載的每個更新的校驗碼。手動檢查第一次的下載檔，是給想要確定無誤的人用的。"
related: [releases, setup]
---

## 在 Mac 上

打開 **終端機**（在「應用程式 › 工具程式」中）。輸入以下內容，換成您的檔名和 my.commaview.com 上的校驗碼，然後按下 Return 鍵：

```sh
cd ~/Downloads
shasum -a 256 CommaView-1.2.3.apk
```

它會輸出檔案的校驗碼和名稱。請與 my.commaview.com 上的校驗碼比對。也可以讓 Mac 幫您比對：把 `<校驗碼>` 換成 my.commaview.com 上的校驗碼，兩者相符時它會輸出 `CommaView-1.2.3.apk: OK`。

```sh
echo "<校驗碼>  CommaView-1.2.3.apk" | shasum -a 256 -c
```

## 在 Linux 上

在終端機中：

```sh
cd ~/Downloads
sha256sum CommaView-1.2.3.apk
```

或是讓它幫您比對（它會輸出 `OK`）：

```sh
echo "<校驗碼>  CommaView-1.2.3.apk" | sha256sum -c
```

## 在 Windows 上

打開 **PowerShell**（從「開始」中搜尋）。然後：

```powershell
Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk"
```

它輸出的校驗碼是大寫的：沒關係，大小寫不影響。或是讓它幫您比對（它會輸出 `True`）：

```powershell
(Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk").Hash -eq "<校驗碼>"
```

## 在 Android 手機上

Android 沒有內建的校驗碼工具。可以使用 Google Play 上的校驗碼 App（搜尋「hash checker」或「checksum」）：在其中開啟 APK，選擇 **SHA-256**，然後貼上 my.commaview.com 上的校驗碼來比對。

在手機上可以略過這一步：App 會自行檢查每個更新，[CommaView 的版本發布方式](/guides/releases#signed-and-matched)說明了版本是如何簽署的。
