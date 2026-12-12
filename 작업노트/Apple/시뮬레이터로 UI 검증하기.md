---
title: "시뮬레이터로 UI 검증하기"
summary: "카메라와 권한 창처럼 재현이 어려운 화면을 DEBUG 데모 상태로 검증하는 방법"
type: study
area: Apple
audience: ai
status: active
created: 2026-08-25
updated: 2026-12-12
projects:
  - "Fadeo(즉석카메라)"
  - "탭탭"
---

# 시뮬레이터로 UI 검증하기

iOS 앱을 만들면서 **화면을 눈으로 확인하는 방법**에 대한 것. 시뮬레이터에는 구멍이 세 개 있고, 그 구멍을 우회하는 정답은 **앱 안에 DEBUG 데모 모드를 넣는 것**이다.

## 핵심 정리

### 구멍 셋 — 시뮬레이터로는 못 보는 것

| 막히는 것 | 이유 |
|---|---|
| **탭·스와이프·스크롤·흔들기** | `simctl`에 입력 명령이 **아예 없다.** `io ... screenshot`은 있어도 tap이 없다 |
| **카메라** | 하드웨어가 없다. `AVCaptureSession`에 입력이 안 붙고 프리뷰는 검다 |
| **권한 다이얼로그** | 넘길 방법이 없다. `simctl privacy grant camera`를 해도 **카메라 부재는 못 고친다** |

`simctl privacy grant`는 TCC 레코드만 손대므로 하드웨어가 필요한 권한(카메라)에는 무력하다. 사진 라이브러리·알림처럼 순수 권한은 통한다.

### 권한 다이얼로그는 고착된다 — `erase`만 듣는다 ★

한 번 뜬 권한 다이얼로그는 **`terminate` → `launch`로도, 앱을 다시 설치해도 사라지지 않는다.** 화면 위에 그대로 남아 아래 UI를 가린다.

- 듣는 것: `xcrun simctl erase <device>` (부팅 상태면 `shutdown` 먼저)
- **이게 오진의 원인이 된다.** 코드를 고치고 재실행했는데 옛 다이얼로그가 그대로 있으면, 고친 코드가 안 먹은 것으로 읽는다. 실제로 [SwiftUI](SwiftUI.md)에 "TabView가 안 보이는 탭도 미리 로드해 권한을 묻는다"는 **틀린 결론**을 남긴 적이 있다 — 로그를 찍어 보니 그 `.task`는 아예 실행되지 않았다.
- 규칙: **화면이 예상과 다르면 코드를 의심하기 전에 `erase`부터 한 번 한다.**

### 답 — 앱 안에 DEBUG 데모 모드를 넣는다 ★

바깥에서 시뮬레이터를 조종할 수 없으면 **안에서 앱이 스스로 움직이게** 한다.

```swift
enum DemoMode {
    #if DEBUG
    static let isOn = ProcessInfo.processInfo.environment["APP_DEMO"] == "1"
    static var autoShootDelay: TimeInterval? { ... }   // 탭 대신 스스로 촬영
    static var startsInAlbum: Bool { ... }             // 탭 전환 대신 그 화면에서 시작
    static var seedCount: Int? { ... }                 // 목록 화면을 채울 더미 데이터
    #else
    static let isOn = false
    #endif
}
```

환경변수는 `SIMCTL_CHILD_` 접두사로 넘긴다 — **`simctl launch`가 접두사를 떼고 앱 프로세스에 넘겨준다.**

```bash
SIMCTL_CHILD_APP_DEMO=1 SIMCTL_CHILD_APP_DEMO_SEED=6 \
  xcrun simctl launch "$DEVICE" com.example.app
```

이렇게 열리는 것:

1. **카메라 자리에 번들 사진을 흘린다** → 프리뷰·촬영 경로를 시뮬레이터에서 그대로 본다
2. **권한 요청을 건너뛴다** → 다이얼로그가 안 뜨니 화면이 안 가려진다
3. **자동으로 한 번 동작시킨다**(촬영·흔들기 등) → 애니메이션을 프레임 단위로 찍는다
4. **더미 데이터를 심는다** → 빈 목록 말고 실제 사용 중인 화면을 본다
5. **특정 화면에서 시작한다** → 탭할 수 없는 화면에 도달한다

부수 효과가 하나 더 있다. **스토어 스크린샷을 실제 앱에서 뽑을 수 있다.** 그 전에는 앱 렌더 경로를 스크립트로 재구현해 PNG를 만들고 있었는데, 재구현은 실제와 어긋날 수 있고 어긋나면 스토어 이미지가 거짓말이 된다.

### 애니메이션을 프레임으로 찍기

`simctl`에 녹화(`io recordVideo`)가 있지만 판정에는 **스트립이 낫다** — 한 화면에 놓고 비교할 수 있다.

```bash
S=$(python3 -c "import time;print(time.time())")
for t in 3.4 4.4 5.4 6.4; do
  python3 -c "import time;d=$S+$t-time.time()
if d>0: time.sleep(d)"
  xcrun simctl io "$D" screenshot out/$t.png
done
```

**절대 시각 기준으로 기다린다.** `sleep 1`을 반복하면 스크린샷 자체가 0.3~0.5초씩 먹어 뒤로 갈수록 어긋난다.

가로로 붙이는 건 `sips`(리사이즈) + 짧은 Swift/AppKit 스크립트로 충분하다. macOS에 ImageMagick도 PIL도 기본 설치돼 있지 않다.

### 화면을 지우고 다시 하는 표준 절차

```bash
xcrun simctl shutdown "$D"; xcrun simctl erase "$D"; xcrun simctl boot "$D"
xcrun simctl bootstatus "$D" -b >/dev/null
xcrun simctl install "$D" path/to/App.app
SIMCTL_CHILD_... xcrun simctl launch "$D" com.example.app
```

`bootstatus -b`가 있어야 부팅 완료를 기다린다. 이게 없으면 `install`이 간헐적으로 실패한다.

### 앱 안이 만든 파일을 꺼내 보기

내보내기·합성 결과처럼 **화면 밖으로 나가는 그림**은 스크린샷으로 확인이 안 된다. 데모 모드에서 Documents에 떨어뜨리고 컨테이너에서 꺼낸다.

```bash
C=$(xcrun simctl get_app_container "$D" com.example.app data)
cp "$C/Documents/export-check.png" /tmp/
```

## 기록

### 2026-08-25 — Fadeo 촬영·앨범 화면을 다시 짜면서

- 맥락: [Fadeo](../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%EC%A6%89%EC%84%9D%EC%B9%B4%EB%A9%94%EB%9D%BC/README.md)의 카메라 화면을 "카메라 본체"로 다시 만드는 작업. 레이아웃·배출 애니메이션·앨범을 눈으로 봐야 하는데 시뮬레이터에서 **첫 화면조차 권한 다이얼로그에 가려 안 보였다.**
- 배운 것: 위 「핵심 정리」 전부. 특히 ① `simctl`에 탭이 없다 ② 권한 다이얼로그는 `erase`만 듣고 그 고착이 **오진을 만든다** ③ 답은 바깥 조종이 아니라 **앱 안의 DEBUG 데모 모드**.
- 근거: `(로컬 경로)` 커밋 `de78e07`(`Sources/App/DemoMode.swift` 신설). 데모 모드 도입 전에는 배출 애니메이션·앨범·상세 화면을 한 번도 못 봤고, 도입 후 같은 세션에서 전부 확인하고 레이아웃 결함 네 개를 고쳤다.

### 2026-12-12 — 앱 활성화 갱신과 Safari 왕복을 화면 조작 없이 확인한 것 (탭탭)

- 맥락: 탭탭 002에서 「Safari에서 돌아오면 홈이 다시 읽는다」를 iOS 26.5 시뮬레이터로 확인했다. 화면을 누를 권한은 없었다.
- 배운 것:
  - Xcode 27.2에는 `Simulator.app`이 없고 시뮬레이터 화면은 Device Hub(`com.apple.dt.Devices`)에서 연다. 컴퓨터 조작 권한도 Device Hub로 요청한다.
  - `xcrun simctl openurl <기기> "x-safari-https://…"`는 확인 창 없이 Safari를 연다. Safari가 앞에 있을 때 앱 스킴(`nbs://`)을 열면 「'앱 이름'에서 열겠습니까?」 시스템 창이 뜨고, 이 창은 Safari를 종료해도 닫히지 않는다. 기기를 껐다 켜야 사라진다.
  - 활성화 갱신은 `simctl launch <기기> com.apple.Preferences`로 앱을 뒤로 보내고, App Group의 SQLite(`simctl get_app_container <기기> <번들> groups`)에 행을 넣은 뒤 `simctl launch`로 앱을 다시 앞으로 가져오면 볼 수 있다. 같은 프로세스인지는 로그의 시작 줄이 한 번뿐인지로 확인한다.
  - 손으로 넣는 행은 모델의 옵셔널이 아닌 속성을 모두 채워야 한다. 빠지면 앱은 조용히 빈 목록을 보이고, 로그에만 `CoreData: error: Row (pk = 2) for entity 'ArticleItem' is missing mandatory text data for property 'userMemo'`가 남는다. 이 오류 시각으로 활성화 때 fetch가 돌았다는 것도 알 수 있었다.
  - `Logger.debug`로 찍는 줄은 `log stream --level debug`여야 보인다. `log show`에는 남지 않는다.
  - Device Hub의 `app_*` 조작으로 화면을 누를 수 있다. 한국어 입력은 네모로 깨지므로 설정 앱 검색 대신 목록을 눌러 들어간다. 스크롤 관성이 커서 누르기 전에 새로 캡처한다. 시스템 확인 창의 버튼은 접근성 요소로 잡히지 않고 Return 키가 기본 버튼(열기)을 누른다. 더블클릭 한 번이 웹페이지의 `touchend` 두 번으로 들어가 탭탭 더블탭이 동작했다.
  - iOS 26.5 시뮬레이터에서 Safari 확장 켜기: 설정 > 앱 > Safari > 확장 프로그램 > 확장 이름 > 「확장 프로그램 허용」, 그 아래 「모든 웹사이트」를 「허용」. 이 화면에 확장 매니페스트 오류(예: 아이콘 파일 없음)가 빨간 줄로 나온다.
- 근거: 개발 레포 브랜치 `feat/설치한-날-첫-하이라이트`, 2026-12-12 iPhone 17 시뮬레이터 확인.

### 2026-12-12 — 앱을 지웠다 깔면 Safari 확장은 어떻게 되나 (탭탭)

- 맥락: 탭탭의 첫 하이라이트 카드가 다시 설치한 사람에게도 보이게 하면서 iOS 26.5 시뮬레이터에서 확인했다. 실기기는 확인하지 않았다.
- 배운 것:
  - 앱을 지웠다 깔아도 Safari 확장은 켜진 채였고, 확장의 `browser.storage.local`과 페이지 `localStorage`도 남았다. 확장 데이터가 앱이 아니라 Safari 컨테이너(`Library/WebKit/com.apple.mobilesafari/WebExtensions`)에 있기 때문이다. App Group은 앱과 함께 지워진다. 「설치마다 한 번」은 JS 저장소가 아니라 App Group에 기록한다.
  - 설치 직후 Safari를 처음 켠 페이지에서는 content script가 바로 보낸 `runtime.sendMessage`가 실패하고 0.3초 뒤의 메시지는 성공했다. 초기화 때 보내는 신호는 실패하면 다시 보낸다.
  - 확장 메시지가 거의 동시에 오면 App Group `UserDefaults` 배열의 읽고 쓰기가 겹칠 수 있다. 잠금을 둔다.
  - `UIPasteboard.general.string`은 다른 앱이 복사한 내용이 있으면 iOS가 허용 창을 띄운다. `detectedPatterns(for: [\.probableWebURL])`는 창 없이 링크인지 알려 준다.
  - `simctl spawn <기기> defaults write <번들 ID>`는 앱 컨테이너가 아닌 곳에 쓰이고 앱을 지워도 남는다. 앱 설정을 바꾸려면 컨테이너의 `Library/Preferences/<번들 ID>` 경로를 준다.

### 스크린샷을 찍기 전에 상태 표시줄을 고정한다

`simctl status_bar`로 시각·통신사·배터리를 덮어쓸 수 있다. 스토어 스크린샷에 실제 시각과 반쯤 닳은 배터리가 찍히는 걸 막는다.

```bash
xcrun simctl status_bar "$D" override   --time "9:41" --cellularMode active --cellularBars 4 --batteryState charged --batteryLevel 100
```

`xcrun simctl status_bar "$D" clear`로 되돌린다.

## 참고 자료

- `xcrun simctl help launch` — **`SIMCTL_CHILD_` 규약의 1차 출처.** *"If you want to set environment variables in the resulting environment, set them in the calling environment with a SIMCTL_CHILD_ prefix."* (2026-08-25 로컬 확인)
- `xcrun simctl help` — 하위 명령 전체 목록. **tap·swipe·shake가 없다는 것이 여기서 확정된다** (2026-08-25 로컬 확인). 대신 알아둘 만한 것: `status_bar`(상태 표시줄 덮어쓰기) · `push`(가짜 푸시 전송) · `addmedia`(사진 라이브러리에 넣기) · `get_app_container`(컨테이너 경로)
- [Running your app on simulated or physical devices](https://developer.apple.com/documentation/xcode/running-your-app-in-simulator-or-on-a-device) — Apple 공식 개요. **`SIMCTL_CHILD_` 언급은 이 페이지에 없다**(2026-08-25 WebFetch로 확인) — 그 규약은 `simctl help`에만 있다

### 2026-12-12: 사람 손과 같은 터치를 만들고 알림을 누르는 법 (탭탭)
- **두 손가락 확대**: `XCUIElement.pinch`는 두 손가락을 같은 순간에 뗀다. 사람 손은 30~200ms 어긋나고, Safari는 그때 `touchend`를 두 번 보낸다. 어긋나게 떼려면 비공개 클래스 `XCPointerEventPath`(`initForTouchAtPoint:offset:`, `moveToPoint:atOffset:`, `liftUpAtOffset:`)와 `XCSynthesizedEventRecord`로 손가락마다 떼는 시각을 준다. 시험 타깃의 `.m` 파일에서 `NSClassFromString`으로 쓴다.
- **손가락 두 번 탭**: 위 방법과 `doubleTap()` 모두 웹 페이지에는 터치가 한 번만 간다. Device Hub 창을 실제로 두 번 클릭하면 두 번 간다(간격 3~150ms).
- **다른 프로세스의 쓰기**: UI 시험 코드에서 App Group의 저장소 파일을 직접 열어 쓰면 확장이 쓴 것과 같은 상황이 된다. 경로는 `TEST_RUNNER_DB` 환경 변수로 넘긴다.
- **알림 누르기**: `simctl push`로 같은 `userInfo`를 담아 보내고, 배너 자리의 좌표를 누른다. 배너는 접근성 요소로 잡히지 않았다(iOS 27.2). 예약 목록은 기기 폴더의 `Library/UserNotifications/*/PendingNotifications.plist`에 있다.
- **iPad에서 주의**: 창 모드에서는 홈 버튼을 눌러도 `app.state`가 4(앞에 있음)로 남는다. 앞 시험이 바꾼 창 크기와 위치도 다음 시험까지 남는다.
- **기기 만들기**: iOS 27.2는 일반용과 특정 iPhone용 런타임이 따로 깔린다. `simctl create`에는 일반용(`iOS-27-2`)을 준다.

