---
title: "CommaView 0.1.0: Google Play, iPhone과 iPad용 TestFlight, 내 포크의 설정"
description: "CommaView 0.1.0은 회원을 Google Play와 iPhone·iPad용 TestFlight로 옮기고, 내 포크의 설정을 모두에게 열며, 처리되지 않던 녹화를 고칩니다."
date: 2026-12-06
slug: commaview-0-1-0-google-play-testflight
tags:
  - google play
  - fork settings
  - iphone
  - recordings
  - runtime
heroLabel: "릴리스 노트"
draft: false
---

CommaView 0.1.0을 베타 참여자 모두에게 배포했습니다. 이제 회원은 Android에서는 **Google Play**, **iPhone과 iPad에서는 TestFlight**로 CommaView를 받으며, 스토어가 앱을 최신 상태로 유지합니다. **내 포크의 설정**이 장치 설정에서 모두에게 열렸고, 포크 자체 화면이 허용하는 대로 차가 켜져 있어도 바꿀 수 있습니다. **처리되지 않던 녹화**(“invalid source snapshot clock”)를 고쳤고, 런타임은 부팅할 때 openpilot의 영상 인코더가 안정될 때까지 기다립니다.

런타임 `v0.0.64-beta`가 함께 나옵니다. 먼저 CommaView를 업데이트한 다음, 앱이 안내하면 앱에서 런타임을 업데이트하고, 앱이 요청하면 comma를 재시작하세요. 0.0.167과 0.0.168 알파의 모든 내용이 포함되어 있습니다.

스토어로 옮기면서 버전이 0.0.168에서 0.1.0으로 올라갑니다. 앞으로 패치(0.1.1, 0.1.2)는 수정이고, 다음 마이너 버전(0.2.0)에 새 기능이 들어갑니다.

## Google Play와 TestFlight

[my.commaview.com](https://my.commaview.com)에 로그인하세요. **Get the app**에 스토어 링크(Android는 Google Play 테스트, iPhone과 iPad는 TestFlight)와 각각 해야 할 일이 나옵니다. 저희 사이트에서는 더 이상 앱을 내려받을 수 없습니다.

- **Android에서는** Google Play가 CommaView를 설치하고 업데이트합니다. 앱의 업데이트 알림은 그대로 있고, 누르면 Google Play가 열립니다. Google Play는 Google 계정으로 테스터를 초대하므로, Google 주소가 없는 계정에는 먼저 **Google 계정 추가**가 나옵니다.
- **이미 저희 사이트에서 설치했나요?** 앱이 사이트에서 마지막 업데이트를 한 번 안내하며, **CommaView가 Google Play로 옮겨 갑니다**가 표시됩니다. 같은 앱이므로 Play가 그 자리에서 업데이트하고, comma, 설정, 녹화는 그대로 남습니다.
- **iPhone과 iPad에서는** TestFlight가 CommaView를 설치합니다. 하나의 공유 코드로 만든 같은 앱이며, Android 앱보다 새롭습니다. 빠진 것이나 잘못된 것이 있으면 [Discord](https://discord.gg/UuMhz9K8ft)나 문제 신고 또는 아이디어 보내기로 알려 주세요.
- **둘 다 테스트.** 한 플랫폼의 회원은 계정 페이지에서 다른 플랫폼도 요청할 수 있습니다.
- **로그인**은 모든 플랫폼에서 Google, Apple 또는 이메일 코드로 합니다. 휴대폰마다 같은 방법으로 로그인하세요. 이메일을 가리는 Apple 로그인이나, 이메일이 Google 계정과 다른 Apple ID를 쓰면 별도의 계정이 만들어집니다.

Google과 Apple이 로그인을 위해 무엇을 받는지는 [개인정보 처리방침](/privacy)(영어)에 나와 있습니다.

## 내 포크의 설정

주행 소프트웨어 자체의 설정이 장치 설정의 그 이름 아래에 있습니다: **sunnypilot 설정**, **StarPilot 설정** 등입니다. 테스터용으로 시작했고, 이제 모두에게 켜졌습니다. CommaView는 포크가 설명하는 대로 설정을 보여 주고, comma가 모든 변경을 확인합니다.

- **차가 켜져 있을 때.** 런타임 `v0.0.64-beta`에서는 차가 켜져 있어도 설정이 더 이상 잠기지 않습니다. 각 설정은 포크 자체 화면을 따르며, 포크가 잠그는 설정에는 “차량이 꺼져 있을 때만” 또는 “openpilot이 꺼져 있을 때만”이 표시되고, 나머지는 바로 바뀝니다.
- **기다리는 변경.** 차가 아직 받을 수 없는 변경은 comma에서 기다리다가, 예를 들어 주차했을 때처럼 차가 허용하면 적용됩니다. 기다리는 변경은 카드에 나오며, 실행 취소할 수 있습니다.
- **먼저 묻는 변경.** 주행이나 개인정보에 관한 변경은 무엇을 하는지 설명하는 시트가 열리고, 확인한 뒤에 바뀝니다.
- **백업.** 포크의 설정을 백업하고 복원할 수 있으며, 백업은 휴대폰에만 보관됩니다.
- **큰 화면.** 태블릿이나 차량 화면에서는 연 페이지 옆 왼쪽에 메뉴가 계속 보입니다.

CommaView가 목록에 올린 모든 포크의 설정이 이렇게 정리되어 있습니다. 내 포크가 포크 자체 화면과 다르게 동작하면 [Discord](https://discord.gg/UuMhz9K8ft)로 알려 주세요.

## 처리되지 않던 녹화

녹화가 매번 “invalid source snapshot clock”과 함께 “다운로드 중”에서 멈출 수 있었습니다. 대부분 comma가 재시작한 뒤 첫 주행에서 만든 녹화였습니다. comma가 시각 없이 차량 정보를 녹화에 저장했고, 앱이 녹화 전체를 거부했습니다. 이제 CommaView는 이미 comma에 있는 녹화를 포함해 이런 녹화를 처리하며, 런타임 `v0.0.64-beta`는 더 이상 그렇게 저장하지 않습니다.

## 더 튼튼한 런타임

- **부팅 후 영상.** 일부 부팅에서 openpilot의 영상 인코더가 시작 몇 초 뒤 뒤처져 그 부팅 내내 멈췄고, 그래서 재시작할 때까지 Live View와 openpilot 자체 녹화에 영상이 없었습니다. 런타임 업데이트 후 첫 부팅에서 가장 많이 보였습니다. 이제 런타임은 부팅할 때 인코더가 안정적으로 돌아갈 때까지(또는 openpilot이 오프로드가 되거나 2분이 지날 때까지) 기다린 뒤 시작합니다. 이것으로 해결될 것으로 보지만, 부팅 후 Live View가 검게 나오면 설정 › 지원 및 진단에서 보고서를 보내 주세요.
- **더 튼튼한 서비스.** 열 수 없는 스트림 포트 때문에 영상 브리지가 멈추지 않고, 실패한 텔레메트리 연결은 모든 시청자를 함께 끊지 않고 그것만 닫히며, 로그 순환 중에 기록된 내용이 더 이상 사라지지 않습니다.
- **마지막 휴대폰 삭제.** comma의 마지막 휴대폰을 삭제할 수 없을 때, 삭제된 것처럼 보여 주지 않고 이제 CommaView에 그렇게 알려 줍니다.
- **openpilot의 최신 staging.** openpilot의 staging 빌드가 실험 모드 설정을 일부러 없앴기 때문에, CommaView도 거기서는 숨깁니다.

## 0.1.0의 그 밖의 변경

- **Android 16.** Google Play의 요구에 따라 앱이 Android 16을 대상으로 합니다.
- **다시 보기 내보내기.** HEVC 인코더가 없는 휴대폰은 H.264로 내보내고, 저장 공간이 가득 찬 휴대폰에는 “여유 공간이 부족합니다”라고 표시합니다.
- **보고서에 보낸 빌드가 표시되고**, 어느 시스템에서 보냈는지도 표시되므로 TestFlight 빌드를 서로 구별할 수 있습니다.

## 얼리 액세스

내 Mapbox 계정의 경로, X, Twitch, Kick, Facebook으로 라이브 방송, FrogPilot과 KisaPilot용 영상 전용, 오버레이 팩 만들기, Surround는 계속 기능 플래그 뒤에서 제한된 테스터 그룹에게만 공개합니다. 테스트를 돕고 싶다면 [Discord](https://discord.gg/UuMhz9K8ft)로 연락해 주세요. 실제 주행에서 어땠는지 알려 주시면 큰 도움이 됩니다.

## 업데이트 방법

CommaView는 초대제 베타입니다. 참여 중이라면 [my.commaview.com](https://my.commaview.com)에 로그인하고 내 휴대폰에 맞는 **Get the app** 안내를 따르세요. 저희 사이트에서 설치한 앱은 마지막 업데이트를 알아서 안내하고 어디로 가야 하는지 알려 줍니다. 그다음 앱에서 comma의 런타임을 업데이트하고, 요청하면 comma를 재시작하세요.

## 더 읽어 보기

- [CommaView 릴리스 방식](/ko/guides/releases)
- [CommaView와 함께 쓸 수 있는 openpilot 포크](/forks)
- 모든 릴리스의 [새로운 기능](/whats-new)

CommaView는 비공식 앱이며 comma.ai, Google, Apple 및 언급한 포크와 관련이 없습니다. 베타 소프트웨어이며 안전 시스템이 아닙니다. 운전에 방해가 되지 않도록 하세요.

Google Play 및 Google Play 로고는 Google LLC의 상표입니다. TestFlight, iPhone, iPad는 Apple Inc.의 상표입니다.
