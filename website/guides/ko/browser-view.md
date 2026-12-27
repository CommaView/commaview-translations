---
title: "차량 브라우저에 Live View 표시하기"
description: "Browser View · 휴대폰에서 로컬 Wi-Fi로 차량의 호환 브라우저에 Live View를 전송합니다. 차량에 설치할 필요가 없습니다."
topic: screens
order: 2
kind: walkthrough
lede: "휴대폰에서 로컬 Wi-Fi로 차량의 호환 브라우저에 Live View를 전송합니다. 차량에 설치할 필요가 없습니다."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View 작동"
    text: "Android 휴대폰, iPhone 또는 iPad의 CommaView가 comma와 페어링되어 있어야 합니다. 아직이라면 [CommaView를 설정하세요](/ko/guides/setup)."
  - title: "차 안의 브라우저"
    text: "Tesla, 웹 브라우저가 있는 다른 차, 또는 차 안의 태블릿이나 노트북."
  - title: "하나의 네트워크"
    text: "차와 comma가 휴대폰의 핫스팟에 연결되어 있거나, 셋이 함께 쓰는 네트워크."
howItWorks:
  - title: "comma"
    text: "평소처럼 휴대폰에 Live View를 보냅니다."
  - title: "휴대폰"
    text: "화면을 8자리 코드로 보호된 웹 페이지로 제공합니다."
    edge: "핫스팟"
  - title: "차량 브라우저"
    text: "페이지를 엽니다. 초당 20프레임, 720p 또는 1080p, 브라우저는 최대 4개."
steps:
  - id: hotspot
    title: "하나의 네트워크"
    body: |
      차량 Wi-Fi 설정에서 휴대폰 및 comma와 같은 네트워크에 연결했는지 확인하세요. [집 Wi‑Fi 없이 차 안에서 연결하기](/ko/guides/connect-in-the-car#step-network)
  - id: start
    title: "Live View의 세부 정보에서 Browser View 시작하기"
    body: |
      [Live View](/ko/guides/live-view#step-details) → **세부 정보** → **Browser View**

      **세부 정보**에서 **Browser View**를 누르세요. 열린 패널의 카드를 읽고 하단의 **시작**을 누르세요.
    screen: live-view-browser-view
  - id: vpn
    title: "짧은 링크 기다리기"
    body: |
      휴대폰에서 로컬 HTTPS 인증서 설정이 끝날 때까지 기다리세요. **세부 정보**에서 직접 연결 주소와 연결 상태를 확인하세요.
    screen: live-view-browser-view-on
  - id: open
    title: "차량 브라우저에 짧은 링크 입력하기"
    body: |
      카드에 `commaview.app/48291374`처럼 8자리 코드가 붙은 짧은 링크가 표시됩니다. 차량 브라우저에 입력하고 **열기**를 누르세요. 차가 온라인이고 CommaView에 로그인되어 있으면, 페이지가 휴대폰을 찾아 보안 연결로 Live View를 엽니다.
    warn: "**차량에 인터넷이 없나요?** 짧은 링크에는 인터넷이 필요합니다. 대신 휴대폰 자체의 주소를 쓰세요: [차에 인터넷이 없을 때](#차에-인터넷이-없을-때)를 보세요."
    screen: live-view-browser-view-row
  - id: bookmark
    title: "페이지를 북마크하기"
    body: |
      페이지 주소는 그대로이므로, 다음에는 차가 온라인일 때 짧은 링크를 입력하는 대신 북마크를 여세요. 새 코드를 만들면 기존 북마크는 사용할 수 없습니다.
check: "화면이 움직이는지 보고 **세부 정보**에서 브라우저 수와 프레임 속도를 확인하세요. `Chrome · H.264 over HTTPS via the LAN name · 20 fps`. **중지**를 누르면 Browser View가 끝납니다."
fixes:
  - q: "“차량 브라우저 대기 중”에서 아무것도 열리지 않습니다"
    a: "차량 Wi-Fi 설정에서 휴대폰 및 comma와 같은 네트워크에 연결했는지 확인하세요. [집 Wi‑Fi 없이 차 안에서 연결하기](/ko/guides/connect-in-the-car#step-network)"
  - q: "“이 휴대전화의 핫스팟을 켜고…”"
    a: "휴대폰이 Wi‑Fi에도, 차와 공유할 수 있는 핫스팟에도 연결되어 있지 않습니다. 둘 중 하나가 켜지면 5초 안에 주소가 나타납니다."
  - q: "넘어갈 수 없는 경고가 나옵니다"
    a: "차가 온라인일 때 짧은 링크를 쓰거나, 기본 화질을 쓰세요([차에 인터넷이 없을 때](#차에-인터넷이-없을-때))."
  - q: "D단에서 화면이 멈춥니다"
    a: "차량에서 화면 표시를 중단할 수 있습니다(`0 fps · hidden`). 신고할 때 차종과 소프트웨어 버전을 알려 주세요. [지원 번들 보내기](/ko/guides/support-bundle#step-keep-diagnostics)"
related: [car-screens, ai-box, go-live]
blogPost: commaview-0-0-166-languages-browser-view
---

## 차에 인터넷이 없을 때

**Browser View** → **세부 정보**

휴대폰에 표시된 주소만 사용하세요. HTTPS에서는 인증서 경고가 나타날 수 있습니다. HTTP는 암호화 없이 기본 화질로 전송하므로 신뢰하는 네트워크에서만 사용하세요.

## 카드의 옵션

- **Browser View 화질: 720p 또는 1080p.** 1080p가 더 선명하지만 휴대폰과 핫스팟에 부담이 더 큽니다. 고르기 전까지는 720p입니다.
- **Live View와 함께 시작.** Live View를 열 때마다 Browser View가 시작되요. 중지하면 다음에 Live View를 열 때까지 중지된 상태로 있습니다.
- **새 코드.** 새 8자리 코드를 만들어, 다른 사람이 본 주소를 더 이상 쓸 수 없게 합니다. 차에서 새 주소를 여세요.
- **차량 화면의 조작 버튼.** 오른쪽 아래 메뉴를 끌어 옮기세요. Fit은 전체를 보여 주고 Fill은 가장자리가 잘릴 수 있습니다. 제어 버튼을 숨기거나 다시 표시하고 지원되는 경우 전체 화면을 사용하세요. 제어가 켜져 있으면 화면을 두 번 눌러 순간을 저장하세요. [Live View에서 주행 녹화하기](/ko/guides/record#step-recording)
- **운전자 카메라**도 Live View의 **운전자 카메라**가 켜져 있는 동안 차에 표시됩니다.

## 실행 중에는

- **Android에서는 Browser View가 휴대폰이 잠겨 있어도 계속됩니다.** 다른 앱을 써도 마찬가지입니다. 알림에 “Browser View에서 Live View 표시 중”이 나오며, 알림의 **중지**로 끝낼 수 있습니다.
- **iPhone과 iPad에서는 CommaView가 화면에 있는 동안 Browser View가 실행됩니다.** 휴대폰을 잠그거나 다른 앱을 써도 계속되게 하려면 설정 › 라이브 방송에서 **화면이 꺼져도 계속 실행**을 켜세요. 그러면 Browser View가 실행되는 동안 CommaView가 휴대폰의 위치를 사용합니다.
- **Live View를 나가면 끝납니다.** 라이브 방송과 실시간 사본도 마찬가지입니다.
- Browser View는 무음입니다. 새 방송이나 라이브 복사본에는 선택한 [마이크](/ko/guides/go-live#step-choices)를 사용할 수 있습니다. [소리가 없으면](/ko/guides/go-live#fixes) Browser View를 열어 둔 채 해당 방송이나 복사를 소리와 함께 다시 시작하세요.

## 개인정보 보호와 보안

- 화면은 코드가 있는, 휴대폰의 핫스팟이나 Wi‑Fi에 있는 브라우저로만 갑니다. 모바일 데이터나 CommaView 서버를 거치지 않습니다.
- 한 기기에서 1분 안에 코드를 10번 틀리면 그 기기는 1분 동안 차단됩니다. 이미 보고 있는 기기는 계속 볼 수 있습니다.
- Browser View가 실행되는 동안 휴대폰은 짧은 링크가 휴대폰을 찾을 수 있도록 CommaView 계정 서비스에 코드, 포트, 핫스팟이나 Wi‑Fi의 사설 주소를 보냅니다. Browser View가 실행되는 동안과 예기치 않게 멈춘 뒤 최대 2시간 동안, 코드를 가진 사람은 이 정보와 휴대폰의 `commaview.app` 이름을 볼 수 있습니다. 하지만 휴대폰의 핫스팟이나 Wi‑Fi 없이는 어느 것도 아무것도 열 수 없습니다. 이 정보는 Browser View를 마지막으로 실행한 뒤 30일 후에 삭제됩니다. 휴대폰의 `commaview.app` 이름과 마지막 인증서의 날짜는 계정이 있는 동안 남습니다. 인증서는 공개되므로 그 이름은 Certificate Transparency 로그에 남지만, 사용자, 차량, comma에 대해서는 아무것도 알려 주지 않습니다. 자세한 내용은 [개인정보 처리방침](/privacy)에 있습니다.

## 자주 묻는 질문

**AI 박스나 새 헤드 유닛이 필요한가요?** 아니요. Browser View는 차에 이미 있는 브라우저를 씁니다. 차에 대신 CarPlay나 Android Auto가 있다면 [Android AI 박스](/ko/blog/android-ai-box-commaview)로 차량 화면에서 직접 CommaView를 실행할 수 있습니다. [Android AI 박스에서 CommaView 실행하기](/ko/guides/ai-box)

**모바일 데이터를 쓰나요?** 화면은 쓰지 않습니다. 휴대폰에서 핫스팟을 통해 차로 갑니다. 짧은 링크의 페이지와 차 자체의 핫스팟 사용은 모바일 데이터를 씁니다.

## 안전

Browser View 설정은 주차 상태에서 하고, 그다음에는 건드리지 마세요. 운전 중에는 CommaView를 조작하지 마세요. openpilot이 요구하는 대로 눈은 도로에, 손은 핸들에 두세요. comma 자체의 알림과 차량 계기판이 우선입니다. CommaView는 comma가 보는 것을 보여 줄 뿐입니다.
