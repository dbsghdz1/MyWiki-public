---
title: "Safari 확장 설정 화면 바로 열기"
summary: "iOS 앱에서 자기 Safari 확장의 상세 화면을 바로 열고 켜졌는지 읽는 공식 API"
type: study
area: Apple
audience: ai
status: active
created: 2026-12-12
updated: 2026-12-13
projects:
  - "탭탭"
---

# Safari 확장 설정 화면 바로 열기

## 핵심 정리

- **열기**: `SFSafariSettings.openExtensionsSettings(forIdentifiers: [확장 번들 ID])`(iOS 26.2 이상, `SafariServices`). 식별자를 하나만 주면 그 확장의 상세 화면, 여럿이면 확장 목록이 열린다. 앱이 앞에 있을 때만 된다.
- **상태 읽기**: `SFSafariExtensionManager.stateOfExtension(withIdentifier:).isEnabled`(iOS 26.2 이상). 확장 스위치만 알려 준다. 「모든 웹사이트 허용」 여부는 알 수 없다.
- 26.2 미만은 `App-prefs:SAFARI` 같은 비공개 주소밖에 없다. 공식 API가 실패할 때의 대안으로만 둔다.
- **시뮬레이터의 설정 앱은 주소를 끝까지 따라가지 않는다.** 로그에는 `settings-navigation://com.apple.Settings.Apps/com.apple.mobilesafari/WEB_EXTENSIONS#<확장 ID>`가 맞게 들어오는데, 27.2는 첫 화면, 26.5는 앱 목록에 머문다. 이 화면으로 앱 코드를 의심하지 않는다. 상태 읽기는 시뮬레이터에서도 된다.
- **안내 동영상(PiP)을 같이 띄울 때는 PiP가 뜬 다음 설정을 연다.** 동시에 하면 앱이 먼저 뒤로 가서 `AVKitErrorDomain Code=-1001`(「activation state other than UISceneActivationStateForegroundActive, which is not allowed」)로 실패할 때가 있다. `isPictureInPicturePossible`을 기다리고 `pictureInPictureControllerDidStartPictureInPicture`를 받은 뒤 연다.
- **iPhone 시뮬레이터는 PiP를 지원하지 않는다**(`isPictureInPictureSupported() == false`, iOS 27.2). iPad 시뮬레이터는 지원한다.

## 기록

### 2026-12-13: 확장 화면에 맞춘 짧은 동영상
- 맥락: 탭탭 1.3.0, PR #6. iPad 시뮬레이터에서 동시에 열면 2번 중 1번 실패했고, 순서를 바꾼 뒤 온보딩 6번과 설정 화면 3번 모두 떴다. 설정이 뜨기까지 0.9초쯤 걸린다.
- `UIWindow`를 만드는 컨트롤러를 `async` 함수에서 만들자 메인 스레드 밖에서 돌아 앱이 꺼졌다. 클래스에 `@MainActor`를 붙여 컴파일러가 잡게 했다.
- 남은 확인: iPhone 실기기에서 동영상과 상세 화면이 함께 뜨는지.

### 2026-12-12: 온보딩의 확장 켜기를 네 단계에서 두 단계로 줄임
- 맥락: 탭탭 1.3.0, PR #4. `SafariExtensionClient`가 감싼다. 켜지 않고 돌아오면 알리고 전체 길 안내를 다시 보인다.
- 남은 확인: 실기기에서 상세 화면이 바로 열리는지.
