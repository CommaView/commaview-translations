---
title: "检查您下载的 CommaView"
description: "确认您下载的 CommaView 应用正是我们发布的那一个：在电脑或手机上，把它的 SHA-256 校验码与 my.commaview.com 上的校验码进行比较。"
topic: account
order: 4
kind: reference
lede: "my.commaview.com 会在每个下载旁边显示 SHA-256 校验码：它是文件的指纹。如果您下载的文件指纹相同，它就正是我们发布的文件，传输途中没有任何改动。这一步是可选的，只需一分钟。"
updated: 2026-11-28
needs:
  - title: "my.commaview.com 上的校验码"
    text: "它在 my.commaview.com 的下载按钮下方，**SHA-256** 之后：由 64 个字母和数字组成。"
  - title: "您下载的文件"
    text: "通常在 **下载** 中，文件名类似 `CommaView-1.2.3.apk`（开发构建：`CommaView-Car-Test-…apk`）。"
check: "命令输出 **OK**（Mac、Linux）或 **True**（Windows），或者两个校验码每个字符都相同。然后安装它：[设置 CommaView](/guides/setup)。"
fixes:
  - q: "校验码不一致"
    a: "不要安装那个文件。删除它，从 [my.commaview.com](https://my.commaview.com) 重新下载，然后再检查一次。确认文件名中的版本与页面上显示的版本相同。如果仍然不一致，请通过 my.commaview.com 上的 **Feedback** 联系我们。"
  - q: "“No such file”或“cannot find path”"
    a: "文件不在命令查找的位置，或者名称不同（第二次下载的文件可能叫 `CommaView-1.2.3 (1).apk`）。请使用文件的准确名称，或者把文件拖到终端窗口中来输入它的路径。"
  - q: "我必须这样做吗？"
    a: "不必。Android 只会用我们的密钥签名的应用覆盖安装之前的 CommaView，而且应用在提供安装之前，会先检查它自己下载的每个更新的校验码。手动检查第一次下载，是给想要确认无误的人准备的。"
related: [releases, setup]
---

## 在 Mac 上

打开 **终端**（在“应用程序 › 实用工具”中）。输入以下内容，换成您的文件名和 my.commaview.com 上的校验码，然后按 Return 键：

```sh
cd ~/Downloads
shasum -a 256 CommaView-1.2.3.apk
```

它会输出文件的校验码和名称。请与 my.commaview.com 上的校验码比较。也可以让 Mac 帮您比较：把 `<校验码>` 换成 my.commaview.com 上的校验码，两者一致时它会输出 `CommaView-1.2.3.apk: OK`。

```sh
echo "<校验码>  CommaView-1.2.3.apk" | shasum -a 256 -c
```

## 在 Linux 上

在终端中：

```sh
cd ~/Downloads
sha256sum CommaView-1.2.3.apk
```

或者让它帮您比较（它会输出 `OK`）：

```sh
echo "<校验码>  CommaView-1.2.3.apk" | sha256sum -c
```

## 在 Windows 上

打开 **PowerShell**（从“开始”中搜索）。然后：

```powershell
Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk"
```

它输出的校验码是大写的：没关系，大小写不影响。或者让它帮您比较（它会输出 `True`）：

```powershell
(Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk").Hash -eq "<校验码>"
```

## 在 Android 手机上

Android 没有自带的校验码工具。可以用 Google Play 上的校验码应用（搜索“hash checker”或“checksum”）：在其中打开 APK，选择 **SHA-256**，然后粘贴 my.commaview.com 上的校验码进行比较。

在手机上可以跳过这一步：应用会自行检查每个更新，[CommaView 的版本发布方式](/guides/releases#signed-and-matched)介绍了版本是如何签名的。
