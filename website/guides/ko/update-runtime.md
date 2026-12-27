---
title: "comma 런타임 업데이트하기"
description: "홈 또는 기기 설정에서 런타임을 업데이트하세요. 완료될 때까지 comma의 전원을 유지하세요."
topic: account
order: 1
kind: walkthrough
lede: "홈 또는 기기 설정에서 런타임을 업데이트하세요. 완료될 때까지 comma의 전원을 유지하세요."
updated: 2026-12-26
needs:
  - title: "휴대폰과 comma가 함께 있음"
    text: "comma와 같은 Wi‑Fi나 comma의 핫스팟에 연결되어 있어야 합니다."
  - title: "차가 켜져 있음"
    text: "차를 켠 채 P단에 두세요. 상시 전원 하네스가 없으면 차를 끌 때 comma도 꺼집니다."
howItWorks:
  - title: "CommaView"
    text: "설치된 런타임 버전과 업데이트 가능한 버전을 표시합니다."
  - title: "comma"
    text: "정차 후 기어를 P에 놓고 openpilot을 해제하세요. 10초 동안 주차 상태를 유지하세요."
    edge: "재시작"
  - title: "Live View"
    text: "comma가 재시작하면 다시 시작합니다."
steps:
  - id: app-first
    title: "먼저 CommaView 업데이트하기"
    body: |
      런타임을 업데이트하기 전에 [앱을 업데이트](/ko/guides/releases#step-app-update)하세요.
    note: "런타임을 업데이트하기 전에 이 comma를 보는 모든 휴대폰, 태블릿, 차량 화면에서 CommaView를 업데이트하세요."
  - id: open
    title: "런타임 업데이트 열기"
    tabs:
      - label: "홈에서"
        body: "**설치됨** 및 **사용 가능** 버전을 비교하세요. **런타임 업데이트 준비됨**에서 **런타임 업데이트**를 누르면 요청이 즉시 전송됩니다. 필요한 경우 comma가 대기합니다. 홈에 런타임이 너무 오래되었다는 안내가 뜨면 **업데이트 검토** 버튼이 있는지 확인하고 누르세요. 차량 상태를 확인한 뒤 준비되면 **런타임 업데이트**, 기다리려면 **업데이트 대기열에 추가** 버튼을 누르세요."
        screen: home-runtime-update-review
      - label: "장치 설정에서"
        body: "comma의 **장치 설정**을 열고 **런타임**을 여세요(준비된 것이 있으면 **업데이트**가 표시됩니다). 페이지에 설치된 런타임과 사용 가능한 런타임이 나옵니다. **지금 업데이트**를 누르세요."
        screen: device-runtime
        pins:
          - target: update-now
            text: "**지금 업데이트**."
  - id: install
    title: "업데이트 설치 / 업데이트 대기열에 추가"
    body: |
      **장치 설정에서** · 준비되면 **업데이트 설치**, 주행 중이거나 차량 상태를 알 수 없으면 **업데이트 대기열에 추가** 버튼을 누르세요.

      정차 후 기어를 P에 놓고 openpilot을 해제하세요. 10초 동안 주차 상태를 유지하세요. 실시간 표시에서 **기어** → **주차**, openpilot → **해제됨** 상태를 확인하세요. comma는 매초 확인하며 신호가 끊기면 카운트다운이 초기화됩니다. 시동을 끈 경우 약 1분 정도 기다리세요. 차량 미연결이 확인되면 대기하지 않습니다.

      요청 전에는 2초마다 상태가 갱신됩니다. 대기 중에는 진행 막대와 comma가 알려 주는 남은 시간을 확인하세요.
  - id: queued
    title: "백그라운드에서 실행"
    body: |
      대기 중에는 **백그라운드에서 실행**, 일시 중지 중에는 **닫기** 버튼을 누르세요. 홈 카드를 누르면 다시 열립니다. 기기 설정 창을 닫으면 2분 뒤 홈에서 진행 상황을 확인할 수 있습니다. 예약은 유지됩니다.

      **업데이트 일시 중지** — 차량 신호가 끊겼습니다. comma가 계속 확인하므로 새 카운트다운이 시작될 때까지 P단을 유지하세요.

      **다시 연결하는 중…** — 설치가 진행 중일 수 있습니다. 재시도 전에 comma에 다시 연결하고 홈을 확인하세요.
    screen: runtime-safe-update-countdown
  - id: progress
    title: "진행되게 두기"
    body: |
      **다운로드 중** → **설치 중** → **comma 재시작**

      comma가 릴리스를 내려받고, 완전하고 변조되지 않았는지 확인하고, 설치한 다음 CommaView를 재시작하며, 앱에 각 단계가 표시됩니다. Android에서는 다른 앱으로 전환하거나 휴대폰을 잠가도 업데이트가 계속되며, 알림에 진행 정도가 나옵니다. iPhone과 iPad에서는 화면에 없는 앱을 iOS가 잠시만 실행해 두므로 CommaView를 열어 두세요. 화면에 없는 동안 업데이트가 끝나면 알림으로 알려 줍니다.

      comma가 설치를 시작하기 전까지는 **업데이트 취소**로 멈출 수 있으며, comma에서는 아무것도 바뀌지 않습니다.
    screen: runtime-update-progress
  - id: reboot
    title: "comma를 재시작해 마무리하기"
    body: |
      런타임 업데이트 후 CommaView가 다시 스트리밍하려면 comma를 재시작해야 합니다. openpilot은 comma가 재시작할 때만 CommaView의 새 화면 코드를 불러옵니다. 앱은 절대 알아서 재시작하지 않습니다.

      차를 끄거나 P단에 둔 상태에서 홈 카드의 **comma 재시작** 또는 대화 상자의 **지금 comma 재시작**을 누르세요. openpilot이 약 1분간 멈춥니다. comma 자체의 **설정 → 장치 → 재시작**에서 재시작할 수도 있습니다.
check: "**최신 버전** · 재시작 후 Live View가 오버레이와 함께 재생됩니다."
fixes:
  - q: "“이 comma의 런타임이 이 앱이 설치하는 것보다 최신입니다”"
    a: "CommaView를 업데이트한 다음 다시 시도하세요. comma에서 바뀐 것은 없습니다."
  - q: "“업데이트 필요”"
    a: "이 앱과 이 comma의 런타임이 서로에게 충분히 최신이 아닙니다. 먼저 CommaView를, 그다음 런타임을 업데이트하세요."
  - q: "“comma가 … 버전을 설치하지 않았습니다. CommaView 목록에 없는 … 포크를 실행 중이므로”"
    a: "기존 런타임은 그대로 유지됩니다. [목록에 없는 포크의 설치 옵션](/ko/guides/forks#step-unlisted)을 확인하세요. [설정 과정에서 comma를 선택](/ko/guides/setup#step-choose-comma)한 다음 **SSH로 다시 설치 또는 복구**가 표시되면 누르세요."
  - q: "“시작할 때마다 차량이 다시 켜져서 comma가 시도를 멈췄습니다”"
    a: "출발로 설치 시작이 5번 중단되면 주차한 뒤 **다시 시도** 버튼을 누르세요."
  - q: "“런타임 업데이트 되돌림”"
    a: "comma가 이전 런타임으로 되돌렸습니다. 다시 시도하고, 또 실패하면 [지원 번들을 보내세요](/ko/guides/support-bundle)."
  - q: "“CommaView가 이미 런타임을 업데이트하거나 제거하는 중입니다”"
    a: "런타임 작업은 한 번에 하나만 실행됩니다. 끝난 뒤 다시 시도하세요."
  - q: "업데이트 후 오버레이나 텔레메트리가 없습니다"
    a: "comma가 아직 재시작하지 않았습니다. 차를 끄거나 P단에 둔 상태에서 재시작하세요."
related: [releases, uninstall, another-phone]
---
