---
title: "Safari 확장 설정 화면 바로 열기"
summary: "iOS 앱에서 자기 Safari 확장의 상세 화면을 바로 열고 켜졌는지 읽는 공식 API"
type: study
area: Apple
audience: ai
status: active
created: 2026-12-12
updated: 2026-12-12
projects:
  - "탭탭"
---

# Safari 확장 설정 화면 바로 열기

## 핵심 정리

- **열기**: `SFSafariSettings.openExtensionsSettings(forIdentifiers: [확장 번들 ID])`(iOS 26.2 이상, `SafariServices`). 식별자를 하나만 주면 그 확장의 상세 화면, 여럿이면 확장 목록이 열린다. 앱이 앞에 있을 때만 된다.
- **상태 읽기**: `SFSafariExtensionManager.stateOfExtension(withIdentifier:).isEnabled`(iOS 26.2 이상). 확장 스위치만 알려 준다. 「모든 웹사이트 허용」 여부는 알 수 없다.
- 26.2 미만은 `App-prefs:SAFARI` 같은 비공개 주소밖에 없다. 공식 API가 실패할 때의 대안으로만 둔다.
- **시뮬레이터의 설정 앱은 주소를 끝까지 따라가지 않는다.** 로그에는 `settings-navigation://com.apple.Settings.Apps/com.apple.mobilesafari/WEB_EXTENSIONS#<확장 ID>`가 맞게 들어오는데, 27.2는 첫 화면, 26.5는 앱 목록에 머문다. 이 화면으로 앱 코드를 의심하지 않는다. 상태 읽기는 시뮬레이터에서도 된다.

## 기록

### 2026-12-12: 온보딩의 확장 켜기를 네 단계에서 두 단계로 줄임
- 맥락: 탭탭 1.3.0, PR #4. `SafariExtensionClient`가 감싼다. 켜지 않고 돌아오면 알리고 전체 길 안내를 다시 보인다.
- 남은 확인: 실기기에서 상세 화면이 바로 열리는지.
