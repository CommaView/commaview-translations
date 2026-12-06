---
title: "Check your CommaView download"
description: "Make sure the CommaView app you downloaded is exactly the one we released: compare its SHA-256 checksum with the one on my.commaview.com, on a computer or a phone."
topic: account
order: 4
kind: reference
lede: "my.commaview.com shows a SHA-256 checksum beside every download: a fingerprint of the file. If the file you downloaded has the same fingerprint, it’s exactly the file we released, nothing changed on the way. It’s optional, and takes a minute."
updated: 2026-11-28
needs:
  - title: "The checksum from my.commaview.com"
    text: "It’s under the download button on my.commaview.com, after **SHA-256**: 64 letters and digits."
  - title: "The file you downloaded"
    text: "Usually in **Downloads**, named like `CommaView-1.2.3.apk` (a dev build: `CommaView-Car-Test-…apk`)."
check: "The command prints **OK** (Mac, Linux) or **True** (Windows), or the two checksums are the same, every character. Then install it: [Set up CommaView](/guides/setup)."
fixes:
  - q: "They don’t match"
    a: "Don’t install that file. Delete it, download it again from [my.commaview.com](https://my.commaview.com) and check again. Check that the version in the file name is the one shown on the page. If it still doesn’t match, write to us from **Feedback** on my.commaview.com."
  - q: "“No such file” or “cannot find path”"
    a: "The file isn’t where the command looks, or has another name (a second download may be named `CommaView-1.2.3 (1).apk`). Use the file’s exact name, or drag the file into the terminal window to type its path."
  - q: "Do I have to do this?"
    a: "No. Android installs only apps signed with our key over an earlier CommaView, and the app checks the checksum of every update it downloads itself before it offers to install it. Checking the first download by hand is for people who want to be sure."
related: [releases, setup]
---

## On a Mac

Open **Terminal** (in Applications › Utilities). Type this, with your file’s name and the checksum from my.commaview.com, then press Return:

```sh
cd ~/Downloads
shasum -a 256 CommaView-1.2.3.apk
```

It prints the file’s checksum and name. Compare it with the one on my.commaview.com. Or let the Mac compare them: put the checksum from my.commaview.com in place of `<checksum>`, and it prints `CommaView-1.2.3.apk: OK` when they match.

```sh
echo "<checksum>  CommaView-1.2.3.apk" | shasum -a 256 -c
```

## On Linux

In a terminal:

```sh
cd ~/Downloads
sha256sum CommaView-1.2.3.apk
```

Or, to compare for you (it prints `OK`):

```sh
echo "<checksum>  CommaView-1.2.3.apk" | sha256sum -c
```

## On Windows

Open **PowerShell** (search for it from Start). Then:

```powershell
Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk"
```

It prints the checksum in capitals: that’s fine, capitals don’t matter. Or, to compare for you (it prints `True`):

```powershell
(Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk").Hash -eq "<checksum>"
```

## On an Android phone

Android has no checksum tool of its own. A checksum app from Google Play (search for “hash checker” or “checksum”) does it: open the APK in it, choose **SHA-256**, and paste the checksum from my.commaview.com to compare.

You can skip it on the phone: the app checks every update itself, and [How CommaView releases work](/guides/releases#signed-and-matched) explains how releases are signed.
