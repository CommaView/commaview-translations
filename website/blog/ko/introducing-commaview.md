---
title: "CommaView를 소개합니다: comma 장치를 위한 로컬 카메라 스트리밍"
description: "CommaView는 comma 장치의 카메라를 로컬로 스트리밍하는 Android, iPhone, iPad용 앱입니다. MICI 스타일 오버레이, 런타임 설정, 녹화, 주행 다시 보기를 지원합니다."
date: 2026-05-02
updatedDate: 2026-12-13
slug: introducing-commaview
tags:
  - CommaView
  - comma device camera streaming
  - Android app
  - openpilot tools
heroLabel: "제품 노트"
draft: false
---

CommaView는 comma 장치의 카메라에 로컬로 접근하는 일이 SSH 세션에 스크립트를 덕지덕지 붙인 것이 아니라 제대로 된 제품처럼 느껴져야 한다는 생각에서 시작했습니다.

목표는 간단합니다. Android 기기, iPhone 또는 iPad를 comma와 페어링하고, 도로 카메라를 로컬로 스트리밍하고, 주행에 유용한 오버레이를 보여 주고, 설정을 좋은 의미로 지루하게 만드는 것입니다.

## 왜 로컬 우선인가

CommaView는 클라우드 대시보드가 되려는 것이 아닙니다. 앱은 로컬 연결로 comma 장치와 직접 통신하고, 핵심 작업을 하드웨어 가까이에서 처리합니다.

이것이 중요한 이유는 로컬 우선 comma 카메라 스트리밍 앱이라야 빠르고, 이해하기 쉽고, 개인정보를 존중할 수 있기 때문입니다. 내 장치가 보고 있는 것을 보는 데 계정이 필요해서는 안 됩니다.

## CommaView가 하는 일

현재 Alpha는 매일 하는 테스트를 덜 번거롭게 만드는 부분에 집중합니다.

- Android, iPhone, iPad로 도로 카메라 로컬 스트리밍
- MICI 스타일의 경로, 차선, 상태, 운전자 모니터링 오버레이
- comma 쪽 `commaviewd` 서비스의 안내 설정
- 주행 녹화와 다시 보기 내보내기
- 테스터가 호환되는 빌드를 설치하도록 앱과 런타임 버전 맞추기

## Android 먼저, 그다음 iPhone과 iPad

CommaView가 Android에서 시작한 것은 이 작업에 Android가 현실적인 대상이었기 때문입니다. 휴대폰, 태블릿, 로컬 네트워킹, 차량에 맞는 하드웨어가 모두 Android에서 잘 맞아떨어집니다.

CommaView 0.1.0부터는 같은 공유 코드로 만든 같은 앱이 TestFlight를 통해 iPhone과 iPad에서도 실행됩니다.

## 다음 계획

초기 테스터의 도움으로 설치 과정을 다듬고, 장치 호환성을 확인하고, 더 많은 차량과 comma 구성에서 실시간 오버레이의 정렬을 개선하겠습니다.

참여하고 싶다면 홈페이지에서 얼리 액세스 명단에 등록하세요. CommaView가 성장하는 동안 이 블로그에서 릴리스 노트, 테스터 소식, 기술 노트를 전해 드리겠습니다.
