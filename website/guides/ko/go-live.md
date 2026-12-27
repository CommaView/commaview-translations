---
title: "YouTube, X, Twitch, Kick, Facebook이나 다른 서버로 라이브 방송하기"
description: "Live View에 보이는 도로와 주행 화면을 YouTube, X, Twitch, Kick, Facebook이나 RTMP 서버로 720p 또는 1080p로 방송합니다. 한 번 설정하면 Live View에서 바로 라이브를 시작할 수 있습니다."
topic: screens
order: 5
kind: walkthrough
lede: "**라이브 시작**은 Live View에 보이는 도로와 주행 화면을 휴대폰에서 YouTube, X, Twitch, Kick, Facebook이나 RTMP 서버로 720p 또는 1080p로 방송합니다. 설정에서 한 번 준비해 두면 Live View에서 시작할 수 있습니다."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View 작동"
    text: "Android 휴대폰, iPhone 또는 iPad의 CommaView가 comma와 페어링되어 있어야 합니다. 아직이라면 [CommaView를 설정하세요](/ko/guides/setup)."
  - title: "방송할 곳"
    text: "YouTube에 로그인하거나 YouTube, X, Twitch, Kick, Facebook 또는 다른 RTMP 서버에서 스트림 키를 받으세요."
  - title: "휴대폰의 인터넷"
    text: "comma의 Wi‑Fi에 인터넷이 없으면 방송은 휴대폰의 모바일 데이터를 씁니다. 720p에서 시간당 약 1.4 GB입니다."
howItWorks:
  - title: "comma"
    text: "평소처럼 휴대폰에 Live View를 보냅니다."
  - title: "휴대폰"
    text: "Live View가 그리는 화면을 초당 20프레임, 720p 또는 1080p로 방송합니다."
    edge: "인터넷"
  - title: "YouTube, X, Twitch, Kick, Facebook 또는 내 서버"
    text: "시청을 허용한 사람에게 보여 줍니다."
steps:
  - id: settings
    title: "설정 › 라이브 방송 열기"
    body: |
      **설정**을 열고 **라이브 방송**을 누르세요. 설정하기 전까지는 그 항목에 **설정하기**가 표시됩니다.
    screen: settings-streaming-row
    pins:
      - target: live-streaming-row
        text: "**라이브 방송**."
  - id: destination
    title: "방송할 곳 고르기"
    tabs:
      - label: "YouTube로 로그인"
        body: |
          **YouTube로 로그인**을 누르세요. 브라우저에서 Google 로그인이 열리면 계정과 채널을 고르세요. 로그인하면 라이브를 시작할 때마다 채널에 방송이 만들어지고 YouTube가 알아서 시작합니다. 스트림 키도, YouTube 스튜디오에서 누를 것도 없습니다. 그러면 **방송 대상** 카드에 채널과 **로그인됨**이 표시됩니다.
        screen: settings-live-streaming
        pins:
          - target: destination-row
            text: "YouTube로 로그인"
        note: "Google 자체의 로그인 페이지는 싣지 않았습니다."
      - label: "스트림 키 또는 서버"
        body: |
          **스트림 키 사용**(또는 **방송 대상 설정**)을 누르고, **플랫폼**에서 **YouTube**, **X**, **Twitch**, **Kick**, **Facebook**이나 **기타 서버**를 고른 다음 스트림 키를 붙여넣으세요. YouTube라면 YouTube 스튜디오에서 만들기 › 라이브 스트리밍 시작 › 스트림으로 가서 스트림 키를 복사하고, 영상이 도착하면 방송이 시작되도록 거기서 자동 시작을 켜세요. 다른 서버라면 `rtmp://`나 `rtmps://` 주소도 붙여넣으세요. **방송 대상 저장**을 누르세요.

          - **X** — Media Studio Producer에서 같은 소스의 RTMPS URL과 스트림 키를 복사하세요. 라이브 시작이 방송을 시작하면 Media Studio Producer에서 각 방송을 시작하세요.
          - **Twitch** — Twitch에서 Creator Dashboard › Settings › Stream으로 이동한 다음 기본 스트림 키를 복사하세요. 방송이 도착하면 Twitch 라이브가 시작됩니다.
          - **Kick** — Creator Dashboard에서 스트림 URL과 그 옆의 스트림 키를 복사하세요. 방송이 도착하면 Kick 라이브가 시작됩니다.
          - **Facebook** — Facebook의 Live Producer에서 스트리밍 소프트웨어를 선택하고, 영구 스트림 키를 켠 다음 복사하세요. 영구 키가 없으면 방송할 때마다 키가 바뀝니다. 방송이 도착하면 Facebook의 Live Producer에서 라이브를 시작하세요.
        screen: settings-live-streaming-destination
        pins:
          - target: platform
            text: "**플랫폼**."
          - target: stream-key
            text: "스트림 키. 이 휴대폰에만 보관되며, 해당 서버로만 보냅니다."
          - target: save
            text: "**방송 대상 저장**."
        note: "`rtmp://`는 스트림 키를 암호화하지 않고 보냅니다. 서버가 지원하면 `rtmps://`를 쓰세요."
  - id: choices
    title: "시청 대상, 화질, 소리 확인하기"
    body: |
      - **시청 가능 대상**(YouTube에 로그인한 경우): **공개**, **일부 공개**, **비공개**. 처음에는 **일부 공개**입니다. YouTube 스트림 키라면 YouTube 스튜디오에서 고르세요. 시청자는 내가 어디를 달리는지 볼 수 있습니다. X, Twitch, Kick에서는 누구나 시청할 수 있습니다. Live Producer에서 라이브를 시작하기 전에 시청 가능 대상을 선택하세요.
      - **제목 및 설명**(YouTube에 로그인한 경우): 방송마다 붙는 이름. 날짜, 차량 등을 넣는 칩이 있습니다.
      - **화질**: 720p 또는 1080p. 각각 시간당 모바일 데이터 사용량이 대략 표시됩니다.
      - **소리**: comma의 마이크나 이 휴대폰의 마이크를 고르지 않으면 꺼져 있습니다. 동승자를 포함해 차 안의 모든 사람의 소리가 들어갑니다. 소리는 방송과 실시간 사본에만 들어가며 CommaView로 보내지 않습니다.
      - **통화 중 마이크 음소거** 기본적으로 켜져 있습니다. 이 기기의 통화만 감지하며 놓치는 통화도 있습니다. 음악 재생만으로는 음소거되지 않습니다.

      **라이브 방송 전에**에 데이터 사용량, 운전자 카메라, 방송이 멈추는 경우가 정리되어 있습니다.
    screen: settings-live-streaming
    pins:
      - target: sound-row
        text: "**소리**."
  - id: go
    title: "Live View에서 라이브 시작 누르기"
    body: |
      [Live View](/ko/guides/live-view#step-open)를 열고 **라이브 시작**을 누르세요. **시작 중…**이 표시된 뒤 방송 시간이 나옵니다. 출발하기 전에 시작하고, 그다음에는 건드리지 마세요.

      타이머 옆 마이크 상태를 확인하세요. 타이머를 누르면 제어 메뉴가 열립니다. 사적인 대화나 다른 기기에서 통화를 시작하기 전에 **음소거** 버튼을 누르세요. 동시에 녹화하는 라이브 사본도 무음이 됩니다. 자동으로 음소거된 경우 통화가 끝난 뒤 **음소거 해제** 버튼을 눌러 소리를 다시 공유하세요. 작은 화면에서는 [더 보기](/ko/guides/live-view#step-controls)에서 찾으세요.
    warn: "**운전자 카메라**가 켜져 있으면 방송에 운전자 카메라가 나오며, **운전자 카메라**에 **실시간**이 표시됩니다. 방송에 운전자 카메라를 넣지 않으려면 **운전자 카메라**를 끄세요."
    screen: phone-live-view-go-live
  - id: share
    title: "시청 링크 공유하기"
    body: |
      **세부 정보**에서 방송 항목에 **방송 중**과 방송 시간, 전송 속도, 사용한 데이터, 네트워크가 표시됩니다. YouTube에 로그인했다면 그 아래의 **시청 링크 공유**로 방송의 `youtu.be` 링크를 공유할 수 있습니다.
  - id: stop
    title: "주차하면 방송 중지하기"
    body: |
      타이머를 누르고 **라이브 방송 중지** 버튼을 선택한 뒤 확인하세요. Live View를 나갈 때, 영상이 멈추고 1분이 지났을 때도 방송이 멈춥니다. Android에서는 다른 앱으로 전환하거나 휴대폰을 잠가도 계속되며, 알림에 **중지**가 있습니다. iPhone과 iPad에서는 먼저 설정 › 라이브 방송에서 **화면이 꺼져도 계속 실행**을 켜세요. 그러면 방송하는 동안 CommaView가 휴대폰의 위치를 사용해, 화면이 꺼지거나 다른 앱이 앞에 있어도 계속 실행됩니다.
check: "Live View의 **라이브 시작**에 방송 색으로 타이머가 돌아가고, 세부 정보에 **방송 중**이 표시되며, YouTube, X, Twitch, Kick, Facebook이나 서버에서 방송이 재생됩니다."
fixes:
  - q: "Live View에 라이브 시작이 없습니다"
    a: "아직 라이브 방송을 설정하지 않았습니다. 세부 정보에 **여기에서 라이브 방송을 하려면 설정에서 라이브 방송을 설정하세요**가 표시됩니다. 또는 조작 버튼이 다 들어가지 않아 **더 보기**에 있습니다. [숨긴 버튼 표시하기](/ko/guides/live-view#step-controls)"
  - q: "“설정 › 라이브 방송에서 스트림 키를 추가하세요”"
    a: "방송할 곳이 없습니다. **설정 › 라이브 방송**에서 YouTube로 로그인하거나 스트림 키를 추가하세요."
  - q: "스트림 키로는 YouTube 방송이 시작되지 않습니다"
    a: "스트림 키를 쓸 때는 YouTube 스튜디오의 라이브 스트리밍 시작으로 방송을 매번 시작하거나, 거기서 자동 시작을 켜세요. YouTube로 로그인했다면 알아서 시작됩니다."
  - q: "X 또는 Facebook에서 방송이 시작되지 않습니다"
    a: "라이브 시작이 방송을 시작하면 Media Studio Producer에서 각 방송을 시작하세요. 방송이 도착하면 Facebook의 Live Producer에서 라이브를 시작하세요."
  - q: "“키에 공백이 있습니다”"
    a: "스트리밍 서비스에서 키를 다시 복사해 붙여넣으세요."
  - q: "소리가 안 나요"
    a: "Browser View는 그대로 두세요. 소리 없는 녹화나 방송을 중지하고 마이크를 선택한 뒤 다시 시작하세요."
  - q: "방송이 저절로 멈춥니다"
    a: "업로드가 끊기면 재연결 시도가 표시됩니다. 카메라 영상이 1분간 끊기면 방송이 종료됩니다. 예기치 않게 종료되면 경고가 화면에 남습니다."
  - q: "앱이 꺼지면 YouTube 방송도 종료되나요?"
    a: "YouTube에 로그인한 경우 시작 및 재연결 시 YouTube의 방송 확인을 기다립니다. 자동 종료는 꺼져 있습니다. 앱이 비정상 종료되면 YouTube Studio에서 진행 중인 방송을 종료하세요. 키 사용 시에는 본인 설정이 적용됩니다."
related: [live-view, browser-view, live-copy]
blogPost: commaview-0-0-165-go-live-send-to-commaview
---

## 방송마다 사본 남기기

[방송 화질로 MP4 사본 자동 저장하기](/ko/guides/live-copy#라이브-방송-중에는)

## 방송에 들어가는 것과 들어가지 않는 것

- **들어가는 것:** 도로와 그 위에 그린 주행 화면, 그리고 **운전자 카메라**가 켜져 있는 동안의 운전자 카메라.
- **들어가지 않는 것:** Live View의 조작 버튼, 세부 정보, 메시지. 내비게이션 지도는 설정에서 고를 수 있을 때 **방송에 지도 표시**를 켠 경우에만, CommaView 모서리의 지도만 들어갑니다. [Live View의 지도](/ko/guides/navigation#live-view의-지도)
- 녹화와 라이브 방송은 따로 작동합니다. 주행을 녹화하면서 동시에 방송할 수 있습니다.

## 안전

라이브 방송 설정과 시작은 주차 상태에서 하고, 그다음에는 건드리지 마세요. 운전 중에는 CommaView를 조작하지 마세요. openpilot이 요구하는 대로 눈은 도로에, 손은 핸들에 두세요. 시청자는 내가 어디를 달리는지 볼 수 있습니다.
