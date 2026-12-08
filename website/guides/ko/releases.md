---
title: "CommaView 릴리스 방식"
description: "CommaView 앱과 comma의 런타임이 릴리스되는 방식: 알파 다음 베타, Google Play와 TestFlight를 통한 업데이트, 짝을 이루는 런타임, P단을 기다리는 업데이트."
topic: account
order: 2
kind: reference
lede: "CommaView에는 함께 업데이트되는 두 부분이 있습니다. 앱과 comma에서 실행되는 작은 런타임입니다. 릴리스가 어떻게 전달되는지, 업데이트가 어떻게 안전하게 유지되는지 설명합니다."
updated: 2026-12-08
steps:
  - id: version
    title: "사용 중인 버전 확인하기"
    body: |
      설정 › **정보**에 앱 버전과, **최신 버전**인지 또는 업데이트가 있다면 그 버전이 표시됩니다. Android에서는 CommaView가 Google Play에 새 릴리스가 있는지 확인하고 준비되면 알려 줍니다.
    screen: support-about
    pins:
      - target: version
        text: "앱 버전."
      - target: up-to-date
        text: "**최신 버전**, 또는 준비된 릴리스."
  - id: app-update
    title: "스토어에서 앱 업데이트하기"
    body: |
      CommaView는 Android에서는 Google Play, iPhone과 iPad에서는 TestFlight에서 받으며, 업데이트도 이들이 설치합니다. Android에서는 Google Play에 새 버전이 있으면 홈 맨 위와 **정보**에 **업데이트**가 표시되고, 누르면 Google Play의 업데이트가 열립니다. iPhone과 iPad에서는 TestFlight가 새 빌드를 알려 주고 설치합니다.

      2026년 12월 전에 저희 사이트에서 CommaView를 설치했나요? 마지막 업데이트를 한 번 안내하며, 이 업데이트로 comma, 설정, 녹화를 그대로 둔 채 Google Play로 옮겨 갑니다.
  - id: runtime
    title: "그다음 comma의 런타임 업데이트하기"
    body: |
      앱 릴리스마다 테스트한 런타임이 정해져 있습니다. 앱을 업데이트하면 홈에 **런타임 업데이트 준비됨**과 함께 그 런타임이 표시됩니다. 런타임 업데이트는 항상 앱에서 시작하며, 절대 알아서 시작되지 않습니다. 단계별 설명은 [comma 런타임 업데이트하기](/ko/guides/update-runtime)에 있습니다.
    screen: home-runtime-update
    pins:
      - target: update-card
        text: "**런타임 업데이트**: 설치된 런타임과 사용 가능한 런타임."
related: [update-runtime, uninstall, setup]
---

## 알파 다음 베타

- 각 버전은 먼저 소수의 테스터에게 일련의 알파로 릴리스됩니다.
- 알파가 문제없으면 그 버전의 베타가 되어 초대받은 모든 사람에게 전달됩니다.
- Google Play와 TestFlight가 나에게 맞는 릴리스를 전해 줍니다. 어디서 받는지는 [my.commaview.com](https://my.commaview.com)에 나옵니다.

## 서명되고 짝을 이룸

- Google Play나 TestFlight의 앱은 모두 디버그 빌드가 아닌 서명된 릴리스 빌드입니다.
- 앱 릴리스마다 테스트한 런타임이 정해져 있으며, 앱은 comma에 정확히 그 런타임을 설치합니다.
- 이전 앱에는 테스트하지 않은 런타임이 제안되지 않습니다. 앱이 설치하는 것보다 새 런타임을 가진 comma라면 그렇게 표시됩니다. CommaView를 업데이트한 다음 다시 시도하세요.

## comma를 안전하게 업데이트하기

- 런타임 업데이트는 홈이나 장치 설정에서 시작하며, 절대 알아서 시작되지 않습니다.
- 업데이트는 주행을 중단하지 않습니다. 차가 주행 중이면 안전 업데이트가 업데이트를 대기시키고, openpilot이 해제된 상태로 차가 P단에 있으면 comma가 설치합니다. 차를 끌 필요는 없습니다.
- 런타임 업데이트 후 CommaView가 다시 스트리밍하려면 comma를 재시작해야 합니다. 앱이 재시작을 요청합니다.
- 장치 설정에서 언제든 런타임을 제거할 수 있습니다: [CommaView 제거하기](/ko/guides/uninstall).

## 소식을 듣는 곳

- 새 릴리스가 준비되면 앱이 알려 줍니다.
- [새로운 기능](/whats-new)에 모든 변경 사항이 있습니다.
- 중요한 변경 사항은 이메일로 알려 드리며, 앱에서 언제든 피드백을 보낼 수 있습니다(설정 › **지원 및 진단**).
