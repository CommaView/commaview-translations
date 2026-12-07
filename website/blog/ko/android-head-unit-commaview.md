---
title: "순정 오디오를 CommaView용 Android 헤드 유닛으로 바꾸기"
description: "Android 헤드 유닛은 차의 순정 오디오를 대신해 자체 화면에서 CommaView의 Live View를 띄웁니다. 고를 때 확인할 것과 저희 RAV4에 단 Dasaita를 소개합니다."
date: 2026-12-07
slug: android-head-unit-commaview
tags:
  - CommaView
  - Android head unit
  - Dasaita
  - Toyota RAV4
  - CarPlay
  - Android Auto
heroLabel: "구매 가이드"
---

**Android 헤드 유닛**은 차의 순정 오디오를 Android가 돌아가는 화면으로 바꿉니다. CommaView는 다른 Android 기기처럼 여기에 설치되고, comma와 페어링해 운전할 때마다 대시보드에 Live View를 띄웁니다. 대부분의 제품은 휴대폰용 무선 CarPlay와 Android Auto도 지원하며, 좋은 키트라면 스티어링 휠 버튼, 후방 카메라, 순정 스피커도 그대로 쓸 수 있습니다.

CommaView 팀도 이것으로 운전합니다. 저희 Toyota RAV4(2013~2018년형)는 직접 장착한 **Dasaita** 10.2인치 헤드 유닛에서 CommaView를 실행하며, JBL 사운드, 스티어링 휠 버튼, 후방 카메라를 모두 그대로 씁니다. 운전할 때마다 Live View를 띄우고, 주차 중에는 녹화를 업로드합니다. [테스트한 하드웨어](/guides/car-screens#테스트한-하드웨어) 목록에도 올라 있습니다.

**Dasaita를 사시나요?** [Dasaita 공식 스토어](https://www.dasaita.com/?ref=Rhyno_Tech)는 저희 추천 링크입니다. 여기서 구매하면 추가 비용 없이 CommaView가 수수료를 받습니다. 어느 쪽이든 저희가 추천하는 제품은 같습니다.

## 헤드 유닛일까, AI 박스일까?

차량 자체 화면에 CommaView를 띄우는 방법은 두 가지입니다. 어느 쪽이 맞는지는 지금 차에 무엇이 있는지에 달려 있습니다.

| | Android 헤드 유닛 | [Android AI 박스](/blog/android-ai-box-commaview) |
| --- | --- | --- |
| 무엇인가 | 순정 오디오 대신 다는, 자체 화면이 있는 새 오디오 | 차의 CarPlay나 Android Auto용 USB 포트에 꽂는 작은 박스 |
| 차에 필요한 것 | 그 차종용으로 만든 헤드 유닛, 또는 대시 키트와 하네스 | 순정 **유선** CarPlay나 Android Auto |
| 장착 | 대시보드 트림을 떼어 냄. 직접 하거나 카오디오 전문점에서 | 꽂기만 하면 끝 |
| Live View | 헤드 유닛이 직접 그려, 화면 해상도를 최대한 살림 | CarPlay나 Android Auto를 거쳐 전송되어 약간 덜 선명함 |
| 되돌리기 | 순정 오디오를 다시 장착 | 뽑기 |

헤드 유닛은 CarPlay나 Android Auto가 없는 차(2013~2018년형 RAV4처럼), 순정 화면이 작은 차, 또는 화면이 허락하는 만큼 선명한 Live View를 원하는 사람에게 맞습니다. 차에 이미 유선 CarPlay나 Android Auto가 있고 그 화면에 만족한다면 AI 박스가 더 쉬운 선택입니다.

## CommaView가 헤드 유닛에 요구하는 것

사기 전에 다음을 확인하세요.

1. **내 차종용으로 만든 제품.** 특정 차종과 연식용으로 파는 제품에는 대시보드에 맞는 프레임과, 대개 순정 커넥터에 꽂는 하네스가 들어 있어 배선을 자를 필요가 없습니다. 차의 연식**과** 트림에 맞는지 확인하세요. 프리미엄 사운드 시스템(Toyota의 JBL), 순정 카메라, 360° 카메라는 각각 다른 하네스나 어댑터가 필요할 수 있습니다.
2. **Android 8 이상**이며, 파일로 앱을 설치할 수 있을 것. 저희 제품은 됩니다.
3. **Qualcomm 칩.** comma의 영상은 1928 × 1208로 1080p보다 조금 크며, 칩의 영상 디코더가 이를 따라가야 합니다. Snapdragon 665 같은 Qualcomm의 휴대폰용 칩이 가장 안전한 선택입니다. 그 밖에 보게 될 칩에 대한 평가는 [AI 박스 가이드의 헤드 유닛 부분](/blog/android-ai-box-commaview#이미-android-헤드-유닛이-있나요)에 있습니다.
4. **충분한 메모리.** RAM은 최소 4 GB, 8 GB면 CommaView, 지도, 음악을 동시에 돌릴 여유가 있습니다.
5. comma와 같은 네트워크에 연결할 **Wi‑Fi**. 4G 모뎀과 SIM 슬롯이 있는 제품은 자체 핫스팟을 공유할 수 있어, comma가 운전할 때마다 차의 네트워크에 연결됩니다.

## 저희 RAV4의 Dasaita

Dasaita는 특정 차종용 Android 헤드 유닛을 만들며, 각 제품에는 그 차종용 하네스가 들어 있습니다. 현행 제품은 Android 13에서 Qualcomm Snapdragon 665를 쓰고, 무선 CarPlay와 Android Auto, 4G, QLED 화면을 갖췄습니다. 2026년 12월 기준으로 Dasaita가 RAV4용으로 올려 둔 제품은 다음과 같습니다.

| RAV4 | Dasaita 화면 | 해상도 | 메모리 | 그대로 쓸 수 있는 것 |
| --- | --- | --- | --- | --- |
| 2013~2018년형 | 10.33인치 QLED | 1600 × 720 | 6 + 64 GB 또는 8 + 256 GB | JBL(포함된 CAN 버스 디코더 사용), 스티어링 휠 버튼, 가이드라인이 있는 후방 카메라, 공조 정보 |
| 2019~2025년형 | 12.3인치 QLED, 볼륨 노브 포함 | 1920 × 720 | 8 + 256 GB | 스티어링 휠 버튼, 후방 카메라, 360° 카메라. JBL은 맞는 하네스가 필요하며, Dasaita는 주문 전에 순정 오디오를 확인하라고 안내합니다 |

- **저희 것은 2013~2018년형 RAV4용 구형 10.2인치 제품**으로, 화면은 1280 × 720이며 운전할 때마다 Live View를 띄웁니다. 이 RAV4용으로 Dasaita는 이제 화면이 더 선명한 10.33인치 제품을 팝니다.
- **8 GB 버전을 사세요.** 지도와 음악 옆에 CommaView를 띄울 여유가 있습니다.
- **가격:** RAV4용 제품은 버전과 할인에 따라 약 500~700달러입니다. Dasaita는 미국 창고에서 영업일 기준 2~5일 안에 보내거나 중국에서 보내는데, 중국에서 오면 관세가 붙을 수 있습니다. 보증 1년, 30일 반품을 내걸고 있습니다.
- **장착:** 하네스는 순정 커넥터에 꽂습니다. 키트에는 프레임, 트림 분리 공구, 설명서, 배선도가 들어 있고, Dasaita는 RAV4 장착 전 과정을 담은 영상 링크를 제공합니다. 대시보드를 뜯는 일이 부담스럽다면 Dasaita는 전문 장착을 권합니다.

다른 차를 타시나요? Dasaita는 다른 많은 차종용 제품도 만듭니다. [공식 스토어](https://www.dasaita.com/?ref=Rhyno_Tech)에서 차종과 연식을 검색하고, 칩, 메모리, 하네스를 같은 방식으로 확인하세요.

<figure class="post-figure">
<img src="/product/app-car-live-view-433b29dde4.webp" width="2112" height="1080" loading="lazy" decoding="async" alt="실제 주행 중 넓은 차량 화면을 가득 채운 CommaView의 Live View: 운전석 쪽의 조작 버튼 레일, 차선 안에 청록색으로 그린 경로, 거리와 함께 상자로 표시한 앞차, 속도 클러스터.">
<figcaption>실제 주행 중 대시보드의 넓은 화면에 띄운 Live View. 헤드 유닛은 직접 그려, 화면 해상도를 최대한 살립니다.</figcaption>
</figure>

## 설정하기

모두 주차한 상태에서 하세요. 모든 단계는 [차량 화면](/guides/car-screens) 가이드에 있습니다.

1. **CommaView를 설치하세요.** 헤드 유닛의 브라우저에서 초대받은 이메일로 my.commaview.com에 로그인하고 Get the app에서 CommaView를 내려받으세요. 이번 설치에만 브라우저의 설치를 허용하고, 끝나면 다시 끄세요.
2. **헤드 유닛과 comma를 같은 네트워크에 연결하세요.** 헤드 유닛에 SIM이 있다면 그 핫스팟을 켜고 comma를 연결하세요. 없다면 둘 다 휴대폰 핫스팟에 연결하거나, comma의 핫스팟(openpilot에서는 테더링이라고 합니다)을 켜고 헤드 유닛에서 연결하세요.
3. **헤드 유닛을 comma와 페어링하세요.** 휴대폰에서 이미 그 comma와 CommaView를 쓰고 있다면, 휴대폰에서 comma의 장치 설정을 열고 다른 휴대폰 페어링 › 다른 휴대폰 추가 › **초대 코드 표시**를 누른 다음, 헤드 유닛에서 코드를 입력하거나 QR 코드를 스캔하세요.
4. **운전할 때 Live View를 여세요.** 설정 › 디스플레이 › **Live View를 열 때** 항목에서 헤드 유닛이 켜질 때 CommaView를 열고, comma가 연결되면 바로 Live View로 들어가게 할 수 있습니다.

comma의 런타임을 업데이트할 때는 comma를 보는 다른 모든 기기처럼 헤드 유닛의 CommaView를 먼저 업데이트하세요.

## 안전

헤드 유닛 설정은 주차한 상태에서 하고, 그다음에는 손대지 마세요. 운전 중에 CommaView를 조작하지 마세요. openpilot이 요구하듯 눈은 도로에, 손은 핸들에 두세요. comma 자체의 경고와 차량 계기판이 우선입니다. CommaView는 comma가 보는 것을 보여 줄 뿐입니다.

## 자주 묻는 질문

**CarPlay나 Android Auto를 못 쓰게 되나요?** 아니요. Dasaita 제품은 대부분의 제품처럼 휴대폰의 무선 CarPlay와 Android Auto를 지원하며, 그것과 CommaView가 실행되는 헤드 유닛 자체의 Android 사이를 전환해 씁니다.

**순정 오디오로 되돌릴 수 있나요?** 네. Dasaita의 RAV4용 하네스처럼 배선을 자르지 않고 순정 커넥터에 꽂는 하네스라면, 순정 오디오도 같은 방식으로 다시 달 수 있습니다. 순정 오디오와 그 트림은 안전한 곳에 보관해 두세요.

**헤드 유닛에 SIM 카드가 필요한가요?** Live View에는 필요 없습니다. Live View는 comma와 헤드 유닛이 함께 쓰는 로컬 네트워크로 comma에서 헤드 유닛으로 갑니다. SIM이 있으면 헤드 유닛이 핫스팟을 공유하고, comma가 운전할 때마다 거기에 연결됩니다. 베타 기간에 CommaView는 이용권을 갱신하려고 가끔 인터넷이 필요하며, SIM, 휴대폰 핫스팟, 집 Wi‑Fi 중 어느 것이든 됩니다.

**휴대폰과 헤드 유닛이 같은 comma를 함께 볼 수 있나요?** 네. 각각을 comma와 페어링하세요. Live View는 한 번에 한 대만 쓸 수 있습니다.
