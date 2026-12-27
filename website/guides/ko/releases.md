---
title: "CommaView 릴리스 방식"
description: "CommaView 앱과 comma의 런타임이 릴리스되는 방식: 알파 다음 베타, Google Play와 TestFlight를 통한 업데이트, 짝을 이루는 런타임, P단을 기다리는 업데이트."
topic: account
order: 2
kind: reference
lede: "먼저 CommaView를 업데이트하세요. comma 런타임은 앱에 업데이트 안내가 표시될 때만 업데이트하면 됩니다."
updated: 2026-12-26
steps:
  - id: version
    title: "사용 중인 버전 확인하기"
    body: |
      설정 › **정보**에서 설치된 앱 버전을 확인하세요. Android에서는 그 아래에 **최신 버전** 또는 사용 가능한 업데이트가 표시됩니다.
    screen: support-about
    pins:
      - target: version
        text: "앱 버전."
      - target: up-to-date
        text: "**최신 버전**, 또는 준비된 릴리스."
  - id: app-update
    title: "스토어에서 앱 업데이트하기"
    body: |
      Android에서는 홈 상단이나 **정보**에 **업데이트**가 표시되면 누르고 Google Play의 안내를 따르세요. iPhone이나 iPad에서는 TestFlight를 열고 사용 가능한 최신 CommaView 빌드를 설치하세요. 화면이 좁으면 업데이트 아이콘만 보일 수 있습니다.

      웹사이트에서 설치한 이전 Android 버전에 마지막 업데이트 안내가 표시되면 안내에 따라 Google Play로 전환하세요. 등록한 comma, 설정, 녹화는 그대로 유지됩니다.
  - id: runtime
    title: "홈에서 런타임 업데이트 확인하기"
    body: |
      홈에 **런타임 업데이트 준비됨**이 표시되면 [준비 사항](/ko/guides/update-runtime)을 확인한 다음 [업데이트 내용을 검토하세요](/ko/guides/update-runtime#step-open).
related: [update-runtime, uninstall, setup]
---

## 알파 다음 베타

- 각 버전은 먼저 소수의 테스터에게 일련의 알파로 릴리스됩니다.
- 알파가 문제없으면 그 버전의 베타가 되어 초대받은 모든 사람에게 전달됩니다.
- Google Play와 TestFlight가 나에게 맞는 릴리스를 전해 줍니다. 어디서 받는지는 [my.commaview.com](https://my.commaview.com)에 나옵니다. [CommaView 처음 설치하기](/ko/guides/setup#step-get-the-app)

## 서명되고 짝을 이룸

- Google Play나 TestFlight의 앱은 모두 디버그 빌드가 아닌 서명된 릴리스 빌드입니다.
- 앱 릴리스마다 테스트한 런타임이 정해져 있으며, 앱은 comma에 정확히 그 런타임을 설치합니다.
- 이전 앱에는 테스트하지 않은 런타임이 제안되지 않습니다. 앱이 설치하는 것보다 새 런타임을 가진 comma라면 그렇게 표시됩니다. CommaView를 업데이트한 다음 다시 시도하세요.

## comma를 안전하게 업데이트하기

- [대기 중인 업데이트](/ko/guides/update-runtime#step-queued) · [comma 재부팅하기](/ko/guides/update-runtime#step-reboot)
- 장치 설정에서 언제든 런타임을 제거할 수 있습니다: [CommaView 제거하기](/ko/guides/uninstall).

## 소식을 듣는 곳

- 새 릴리스가 준비되면 앱이 알려 줍니다.
- [새로운 기능](/whats-new)에 모든 변경 사항이 있습니다.
- 중요한 변경 사항은 이메일로 알려 드리며, 앱에서 언제든 피드백을 보낼 수 있습니다(설정 › **지원 및 진단**).
