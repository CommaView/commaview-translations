---
title: "집 Wi‑Fi 없이 차 안에서 연결하기"
description: "차 안에서 휴대폰과 comma를 한 네트워크에 연결하는 방법(휴대폰 핫스팟, comma 핫스팟, 차량 화면의 핫스팟)과 CommaView가 comma에 연결할 수 없을 때 할 일."
topic: start
order: 3
kind: walkthrough
lede: "Live View는 인터넷이 아니라 로컬 네트워크를 통해 comma에서 휴대폰으로 바로 옵니다. CommaView는 누구의 네트워크인지 상관하지 않습니다. 휴대폰과 comma가 같은 네트워크에 있기만 하면 됩니다. 차 안에서는 보통 핫스팟입니다."
parked: true
updated: 2026-12-26
needs:
  - title: "CommaView 설정 완료"
    text: "comma가 이 휴대폰과 페어링되어 있어야 합니다. 아직이라면 [CommaView를 설정하세요](/ko/guides/setup)."
  - title: "차가 켜져 있음"
    text: "차가 꺼져 있으면 comma는 절전 상태입니다. 차를 켜고 P단에 두세요."
howItWorks:
  - title: "comma"
    text: "연결된 네트워크에서 Live View와 녹화를 제공합니다."
    edge: "하나의 핫스팟"
  - title: "휴대폰"
    text: "네트워크를 바꿔도 페어링은 유지됩니다."
steps:
  - id: network
    title: "휴대폰과 comma를 한 네트워크에 연결하기"
    body: |
      차에 맞는 방법을 고르세요. 차를 켤 때 함께 켜지는 방법이 보통 가장 간편합니다. comma를 네트워크에 연결하려면 comma 화면의 **설정 › 네트워크**를 사용합니다.
    tabs:
      - label: "휴대폰의 핫스팟"
        body: "휴대폰의 핫스팟을 켜고 comma를 연결하세요. 같은 휴대폰의 CommaView가 그 핫스팟으로 comma에 연결하고, comma도 그 핫스팟으로 인터넷을 씁니다."
      - label: "comma의 핫스팟"
        body: "comma의 핫스팟을 켜고(openpilot에서는 테더링이라고 합니다. comma four에서는 **설정 › 네트워크 › 테더링 사용**, comma 3X에서는 **설정 › 네트워크 › 고급 설정 › 테더링 사용**) 휴대폰의 Wi‑Fi 설정에서 연결하세요. comma의 핫스팟으로는 인터넷을 쓸 수 없습니다."
      - label: "차량 화면의 핫스팟"
        body: "AI 박스나 헤드 유닛이 핫스팟을 공유할 수 있다면(SIM 카드가 있는 기기는 대부분 가능합니다) 켜고 comma와, 휴대폰을 쓴다면 휴대폰도 연결하세요. 자세한 내용은 [차량 화면](/ko/guides/car-screens)에 있습니다."
  - id: home
    title: "CommaView 열기"
    body: |
      comma가 새 네트워크에서 응답하면 홈에 **연결됨**이 표시됩니다.

      계속 오프라인이면 [연결을 확인하세요](/ko/guides/comma-not-found#step-home). 다른 VPN이 로컬 통신을 차단하면 잠시 끄고 다시 시도하세요.
  - id: live-view
    title: "Live View 열기"
    body: |
      홈에서 **Live View 열기**를 누르세요.

      [Live View 조작법](/ko/guides/live-view#step-open) · [화면이 안 나올 때](/ko/guides/comma-not-found#step-live-view) · [기타 메시지](/ko/guides/comma-not-found#fixes)
    screen: phone-home
    pins:
      - target: open-live-view
        text: "홈의 주 버튼인 **Live View 열기**."
  - id: address
    title: "그래도 찾지 못하면 주소 입력하기"
    body: |
      네트워크가 자동 검색을 차단하면 [comma의 IP 주소를 입력하세요](/ko/guides/comma-not-found#step-address). 핫스팟이 기기 간 통신을 차단하면 다른 핫스팟을 사용하세요.
check: "홈에 comma가 **연결됨**으로 표시되고, Live View에서 도로가 재생되며 경로가 위에 그려집니다."
fixes:
  - q: "CommaView가 갱신하려면 인터넷이 필요하다고 합니다"
    a: "베타 기간에는 CommaView가 가끔 이용권을 갱신하는데, comma의 핫스팟은 인터넷으로 치지 않습니다. 잠시 휴대폰을 모바일 데이터나 인터넷이 되는 Wi‑Fi에 연결하세요."
related: [comma-not-found, car-screens, browser-view, setup-troubleshooting]
---
