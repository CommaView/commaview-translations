---
title: "멈춘 설정 해결하기"
description: "CommaView 설정 메시지가 뜻하는 것을 설정 순서(SSH, 설치, 페어링)대로 설명합니다. 보이는 메시지와 할 일을 찾아보세요."
topic: troubleshooting
order: 1
kind: fixes
lede: "화면에 나타난 메시지를 찾으세요. 안내에 따라 새로 설치할 때는 SSH를 사용합니다. comma에서 CommaView가 이미 실행 중이라면 SSH 없이 초대 코드로 페어링할 수 있습니다."
parked: true
updated: 2026-12-26
needs:
  - title: "P단"
    text: "openpilot을 해제하고 차를 P단에 둔 채 켜 두세요. 상시 전원 하네스가 없으면 차를 끌 때 comma도 꺼집니다."
  - title: "하나의 네트워크"
    text: "휴대폰이 comma와 같은 Wi‑Fi나 comma의 핫스팟에 연결되어 있어야 합니다. 노트북이 comma에 연결된다고 해서 휴대폰도 된다는 뜻은 아닙니다."
steps:
  - id: read
    title: "설정 메시지를 읽고 세부 정보 복사하기"
    body: |
      설치가 실패하면 설정이 무엇이 잘못됐는지, comma가 원래대로 되돌려졌는지, 무엇을 해야 하는지 알려 줍니다. 그 문장을 아래의 [잘 안 될 때](#fixes)에서 찾으세요.

      **세부 정보 복사**는 지원팀이 읽는 보고서(앱 버전, 릴리스, 설치 프로그램의 마지막 단계와 전체 출력)를 복사합니다. 메시지에서 안내하면 support@commaview.com으로 보내는 이메일에 붙여넣으세요. 설치 보고서와 지원 번들은 별개입니다.
    tabs:
      - label: "설치가 실패함"
        body: "설정이 실패한 내용을 알려 주고 **세부 정보 복사**를 제공합니다."
      - label: "SSH가 실패함"
        body: "아무것도 설치하기 전에, 설정이 comma에 들어갈 수 없었던 이유(**SSH 인증에 실패했습니다.** 등)와 확인할 것을 알려 줍니다."
  - id: address
    title: "comma의 주소 확인하기"
    body: |
      comma의 주소는 집 Wi‑Fi, 핫스팟, VPN 등 네트워크마다 다릅니다. 휴대폰이 지금 연결된 네트워크의 주소를 쓰세요. [comma 고르기](/ko/guides/setup#step-choose-comma)
  - id: pair-code
    title: "새 코드로 페어링하기"
    body: |
      페어링된 휴대폰에서 [초대 코드 표시](/ko/guides/another-phone#step-show-invitation)를 눌러 새 초대 코드를 받으세요.

      **수동 설치 후** — comma가 다시 시작되기 전에 10분 안에 초대 코드 12자를 모두 입력하세요. 하이픈은 생략해도 됩니다. 새 초대 코드를 받으려면 SSH로 comma에 연결하여 `/data/commaview/commaviewd phones screen-invite` 명령을 실행하세요.
    screen: setup-manual-add
  - id: runs
    title: "이미 설치되어 있다면 페어링하기"
    body: |
      **홈** → [comma 추가](/ko/guides/another-phone#step-add-comma) → **주소와 코드 입력**

      [기존 설치와 페어링](/ko/guides/setup#step-choose-comma) — 설치 시 또는 페어링된 휴대전화에서 받은 12자 초대를 사용하세요. 초대 코드가 없나요? **SSH로 다시 설치 또는 복구**
  - id: no-video
    title: "설치와 페어링은 됐지만 영상이 없을 때"
    body: |
      [Live View에서는 기다리거나 다시 시도하기](/ko/guides/comma-not-found#step-live-view)
fixes:
  - q: "“SSH 인증에 실패했습니다.”"
    a: "CommaView 키가 [GitHub](/ko/guides/setup#step-ssh-key)에 있는지(제목은 자유), comma에서 SSH가 켜져 있는지 확인하세요. 키를 추가하기 전에 comma에 GitHub 사용자 이름을 입력했다면, 지우고 다시 입력해서 comma가 키를 다시 가져오게 하세요. **다시 시도** · [**기존 설치와 페어링**](#step-runs)"
  - q: "“192.168.1.50:22에서 연결이 거부되었습니다. comma에서 SSH가 켜져 있는지 확인하세요.”"
    a: "comma에서 **설정 → Developer**로 가서 [SSH](/ko/guides/setup#step-comma-ssh)를 켜세요."
  - q: "“… 연결 시간이 초과되었습니다.” 또는 “…에 연결할 경로가 없습니다.”"
    a: "휴대폰이 그 주소에 연결할 수 없습니다. 휴대폰이 comma와 같은 Wi‑Fi나 comma의 핫스팟에 있는지, comma가 깨어 있는지(차가 켜져 있는지), IP 주소가 이 네트워크에서 comma의 주소인지 확인하세요."
  - q: "“…에서 comma를 찾을 수 없습니다. IP 주소를 확인하세요.”"
    a: "그 주소에서 아무것도 응답하지 않았습니다. comma의 **설정 → 네트워크**에서 IP를 확인하세요."
  - q: "“마지막 설정 이후 이 comma의 SSH 신원이 바뀌었습니다.”"
    a: "comma를 초기화했거나 다시 플래시했다면 설정을 다시 실행하세요."
  - q: "“CommaView가 이 휴대전화에서 SSH 키를 만들지 못했습니다. 다시 시도하거나 내 SSH 키를 사용하세요.”"
    a: "**다시 시도**를 누르거나, **내 SSH 키 사용**으로 GitHub에 이미 있는 키 쌍을 가져오세요."
  - q: "“설치가 대기 중입니다.”"
    a: "차가 주행 중이어서 comma가 주행을 중단하지 않고 설치를 대기시켰습니다. openpilot을 해제하고 차를 P단에 둔 뒤 차를 켠 채 1~2분 기다렸다가 **설정 완료**를 누르세요. [안전 설치 시작하기](/ko/guides/setup#step-safe-install)"
  - q: "“차량이 주행 중이어서 설치 작업을 실행하지 않았습니다.”"
    a: "openpilot을 해제하고 차를 P단에 둔 다음 다시 시도하세요."
  - q: "“comma에서 다른 CommaView 설치, 업데이트 또는 복구가 이미 진행 중입니다.”"
    a: "끝날 때까지 몇 분 기다린 다음 다시 시도하세요."
  - q: "“comma가 CommaView를 다운로드하지 못했습니다.”"
    a: "comma의 Wi‑Fi에 연결된 상태에서도 휴대폰으로 인터넷을 사용할 수 있는지 확인하거나 comma를 인터넷에 연결한 후 다시 시도하세요."
  - q: "“CommaView 다운로드가 불완전하거나 손상된 채로 comma에 도착했습니다.”"
    a: "다시 시도하세요. 또 그러면 세부 정보를 복사해 support@commaview.com으로 보내 주세요."
  - q: "“설치 작업 중 comma의 저장 공간이 부족해졌습니다.”"
    a: "나중에 다시 시도하세요. 또 그러면 세부 정보를 복사해 support@commaview.com으로 보내 주세요."
  - q: "“CommaView는 아직 comma의 주행 소프트웨어를 지원하지 않습니다.”"
    a: "comma가 CommaView를 설치할 수 없는 소프트웨어를 실행 중입니다. [어떤 포크를 지원하는지 확인하세요](/ko/guides/forks). 내 포크 지원을 요청하려면 세부 정보를 복사해 support@commaview.com으로 보내 주세요."
  - q: "“CommaView가 …에 화면을 안전하게 추가할 수 없습니다.”"
    a: "내 포크는 CommaView 목록에 없으며, 확인 결과 CommaView가 연결하는 부분에서 화면이 달랐습니다. comma에서 바뀐 것은 없습니다. 내 포크 지원을 요청하려면 세부 정보를 복사해 support@commaview.com으로 보내 주세요."
  - q: "“comma 3는 지원되지 않습니다”"
    a: "CommaView는 comma 3X와 comma four에서 작동합니다. comma 3의 openpilot 릴리스는 업스트림에서 업데이트가 멈췄고 화면을 다르게 그리기 때문에 CommaView가 오버레이를 표시할 수 없습니다."
  - q: "“설치 작업 후 comma에서 CommaView가 시작되지 않았습니다.”"
    a: "comma를 재시작한 다음 다시 시도하세요. 또 그러면 세부 정보를 복사해 support@commaview.com으로 보내 주세요."
  - q: "“확인 실패. 192.168.1.50:5002의 CommaView API에 연결하지 못했습니다.”"
    a: "설치는 끝났지만 휴대폰이 런타임에 연결할 수 없습니다. 휴대폰이 아직 comma의 네트워크에 있는지 확인한 다음 다시 시도하세요."
  - q: "페어링 코드를 사용할 수 없습니다."
    a: "코드가 만료됐거나, 이미 사용됐거나, 잘못 입력했습니다. 새 코드를 받으세요([새 코드로 페어링하기](#step-pair-code))."
  - q: "“페어링 실패: CommaView 런타임 API에 연결할 수 없습니다”"
    a: "휴대폰이 그 주소의 comma에 연결할 수 없습니다. 핫스팟이나 네트워크를 확인한 다음 다시 시도하세요."
  - q: "“재부팅 후 CommaView가 자동으로 시작되지 않습니다”"
    a: "CommaView는 설치되어 있지만, comma가 부팅할 때 CommaView를 시작하는 것이 없습니다. comma의 `/data/continue.sh`에 `exec ./launch_openpilot.sh` 줄이 없습니다. 그 줄을 추가한 다음 CommaView를 다시 설치하세요."
related: [setup, comma-not-found, support-bundle]
---

## 안내에 따른 새 설치

1. **SSH** · 22
2. **설치**: comma가 런타임을 내려받아 설치합니다. 다운로드에 실패하면 휴대폰이 대신 내려받아 comma로 보내 설치하도록 합니다. 그 뒤 단계를 보기 전에 이 결과부터 읽으세요.
3. **런타임**(comma의 포트 5002): 설정이 응답을 확인한 다음 페어링합니다.
4. **페어링**
5. **Live View** · 8200–8202

## 안전

설정, 설치, 문제 해결은 openpilot을 해제하고 차를 P단에 둔 상태에서 하세요. 운전 중에는 절대 설정하거나 앱을 조작하지 마세요.
