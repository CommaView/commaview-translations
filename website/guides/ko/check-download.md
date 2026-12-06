---
title: "CommaView 다운로드 확인하기"
description: "내려받은 CommaView 앱이 저희가 릴리스한 바로 그 앱인지 확인하세요. 컴퓨터나 휴대폰에서 SHA-256 체크섬을 my.commaview.com의 체크섬과 비교합니다."
topic: account
order: 4
kind: reference
lede: "my.commaview.com은 모든 다운로드 옆에 SHA-256 체크섬을 보여 줍니다. 파일의 지문입니다. 내려받은 파일의 지문이 같다면, 저희가 릴리스한 파일 그대로이며 도중에 바뀐 것이 없습니다. 선택 사항이며 1분이면 됩니다."
updated: 2026-11-28
needs:
  - title: "my.commaview.com의 체크섬"
    text: "my.commaview.com의 다운로드 버튼 아래, **SHA-256** 뒤에 있는 영문자와 숫자 64자입니다."
  - title: "내려받은 파일"
    text: "보통 **다운로드**에 있으며, 이름은 `CommaView-1.2.3.apk`와 같은 형식입니다(개발 빌드: `CommaView-Car-Test-…apk`)."
check: "명령어가 **OK**(Mac, Linux) 또는 **True**(Windows)를 출력하거나, 두 체크섬이 한 글자도 빠짐없이 같습니다. 그런 다음 설치하세요: [CommaView 설정하기](/guides/setup)."
fixes:
  - q: "일치하지 않아요"
    a: "그 파일은 설치하지 마세요. 파일을 삭제하고 [my.commaview.com](https://my.commaview.com)에서 다시 내려받은 다음 다시 확인하세요. 파일 이름의 버전이 페이지에 표시된 버전과 같은지도 확인하세요. 그래도 일치하지 않으면 my.commaview.com의 **Feedback**에서 저희에게 알려 주세요."
  - q: "“No such file” 또는 “cannot find path”"
    a: "명령어가 찾는 위치에 파일이 없거나 이름이 다릅니다(두 번째로 내려받은 파일은 `CommaView-1.2.3 (1).apk`라는 이름일 수 있습니다). 파일의 정확한 이름을 쓰거나, 파일을 터미널 창으로 끌어다 놓아 경로를 입력하세요."
  - q: "꼭 해야 하나요?"
    a: "아니요. Android는 이전 CommaView 위에 저희 키로 서명된 앱만 설치하며, 앱은 직접 내려받는 모든 업데이트의 체크섬을 확인한 뒤에 설치를 제안합니다. 첫 다운로드를 직접 확인하는 것은 확실히 하고 싶은 분을 위한 것입니다."
related: [releases, setup]
---

## Mac에서

**터미널**(응용 프로그램 › 유틸리티)을 엽니다. 파일 이름과 my.commaview.com의 체크섬을 넣어 다음을 입력한 다음 Return 키를 누르세요.

```sh
cd ~/Downloads
shasum -a 256 CommaView-1.2.3.apk
```

파일의 체크섬과 이름이 출력됩니다. my.commaview.com의 체크섬과 비교하세요. Mac이 비교하게 할 수도 있습니다. `<체크섬>` 자리에 my.commaview.com의 체크섬을 넣으면, 일치할 때 `CommaView-1.2.3.apk: OK`를 출력합니다.

```sh
echo "<체크섬>  CommaView-1.2.3.apk" | shasum -a 256 -c
```

## Linux에서

터미널에서:

```sh
cd ~/Downloads
sha256sum CommaView-1.2.3.apk
```

또는 대신 비교하게 하려면(`OK`를 출력합니다):

```sh
echo "<체크섬>  CommaView-1.2.3.apk" | sha256sum -c
```

## Windows에서

**PowerShell**을 엽니다(시작에서 검색하세요). 그런 다음:

```powershell
Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk"
```

체크섬이 대문자로 출력되지만 괜찮습니다. 대소문자는 상관없습니다. 또는 대신 비교하게 하려면(`True`를 출력합니다):

```powershell
(Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk").Hash -eq "<체크섬>"
```

## Android 휴대폰에서

Android에는 자체 체크섬 도구가 없습니다. Google Play의 체크섬 앱(“hash checker” 또는 “checksum”으로 검색)으로 할 수 있습니다. 그 앱에서 APK를 열고 **SHA-256**을 선택한 뒤, my.commaview.com의 체크섬을 붙여 넣어 비교하세요.

휴대폰에서는 건너뛰어도 됩니다. 앱이 모든 업데이트를 직접 확인하며, 릴리스가 어떻게 서명되는지는 [CommaView 릴리스 방식](/guides/releases#signed-and-matched)에서 설명합니다.
