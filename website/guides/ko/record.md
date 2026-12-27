---
title: "주행 기록에서 클립 만들기"
description: "주차한 뒤 comma에 남아 있는 영상에서 원하는 구간을 골라 휴대폰에서 잘라내세요."
topic: recordings
order: 1
kind: walkthrough
lede: "주차한 뒤 comma에 남아 있는 영상에서 원하는 구간을 골라 휴대폰에서 잘라내세요. [실시간 사본](/ko/guides/live-copy)을 녹화하지 않아도 됩니다."
parked: true
updated: 2026-12-26
steps:
  - id: choose
    title: "주행"
    body: "먼저 주차하세요. comma 전원을 켜 두고 페어링된 휴대폰을 같은 네트워크에 연결한 뒤 **주행** 탭을 여세요."
    screen: drives-list
  - id: start
    title: "주행 기록 찾기"
    body: "날짜와 시간으로 주행 기록을 고르고 타임라인을 드래그해 미리 보기를 확인하세요."
    screen: drive-editor
  - id: recording
    title: "저장한 순간 사용하기"
    body: "동승자는 [Live View](/ko/guides/live-view#step-controls) 영상을 두 번 눌러 순간을 저장할 수 있습니다. 주차 후 주행 기록에서 **저장됨** 표시가 있는 순간을 누르면 해당 시점 전후의 클립이 만들어집니다."
    screen: phone-live-view-save-moment
  - id: make-replay
    title: "시작과 끝 조정하기"
    body: "저장한 순간이 없으면 원하는 장면으로 이동해 **…부터 새 클립** 버튼을 누르세요. 선택 영역 양끝의 핸들을 드래그하세요. HUD를 넣으려면 10분 이내로 맞추세요."
    screen: clip-trim
  - id: export
    title: "내보내기"
    body: "로그가 없으면 남아 있는 도로 영상만 내보내세요. **클립 1개 내보내기** 버튼을 누르세요. **영상** → HUD 포함 / 도로 영상만\n\n**파일** → 개별 파일 / 하나로 합치기\n\nHUD 포함으로 하나로 합치는 클립은 주행 중 최대 12분 범위에서만 가져올 수 있습니다. 개별 파일로 내보내거나 도로 영상만 선택하세요.\n\n마지막으로 **내보내기** 버튼을 누르세요."
    warn: "HUD가 있는 클립에는 실내 영상이 포함될 수 있습니다. **운전자 카메라**에는 Live View 설정이 적용됩니다. 실내 영상을 제외하려면 내보내기 전에 끄세요."
    screen: clip-export
  - id: watch
    title: "클립"
    body: "내보내기가 끝나면 **주행 › 클립** 메뉴에서 영상을 누르세요. [클립 공유](/ko/guides/export-share#step-actions)"
    screen: drives-clips
check: "선택한 구간이 재생됩니다."
fixes:
  - q: "아직 주행이 없습니다"
    a: "필터로 가려진 경우 **모든 주행 보기** 버튼을 누르세요. 연결을 확인하고 안내가 나타나면 comma에서 CommaView를 업데이트하세요."
related: [export-share, live-copy, live-view]
---
