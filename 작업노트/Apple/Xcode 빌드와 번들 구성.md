---
title: "Xcode 빌드와 번들 구성"
summary: "동기화 폴더에서 파일을 제외하고 릴리즈 앱 번들에 실제로 포함된 내용을 검증하는 방법"
type: study
area: Apple
audience: ai
status: active
created: 2026-08-20
updated: 2026-12-04
projects:
  - "Zappy"
  - "보험찾개냥"
  - "Fadeo(즉석카메라)"
  - "탭탭"
---

# Xcode 빌드와 번들 구성

무엇이 앱 번들에 들어가고 무엇이 빠지는가 — 그리고 **정말 빠졌는지 어떻게 증명하는가**.

## 핵심 정리

- Xcode 16의 **동기화 폴더**(`fileSystemSynchronizedGroups`)는 폴더 안의 파일을 전부 타깃에 넣는다. 개별 파일을 빼려면 `PBXFileSystemSynchronizedBuildFileExceptionSet`을 만들어 `membershipExceptions`에 파일명을 적고, 그 폴더 그룹의 `exceptions`에서 참조한다. 이름과 달리 **"예외 = 제외"** 다.
- 리소스를 번들에서 빼는 것과 코드를 죽이는 것은 별개다. 둘 다 해야 실제로 안 나간다.
- **Info.plist 는 빌드 설정 변수를 치환한다.** 값에 `$(FOO)` 를 쓰면 빌드 시 그 빌드 설정으로 바뀐다. 빌드 설정은 xcconfig 에서 오고, **`#include?` 는 파일이 없으면 조용히 건너뛴다** — 그래서 "값이 든 xcconfig 는 커밋하지 않고, 없어도 빌드는 된다"가 성립한다. 시크릿을 Info.plist 에 넣어야 할 때(URL 스킴 등)의 표준 해법이다.
- **릴리즈 빌드의 데드 코드 스트리핑을 검증 도구로 쓸 수 있다.** `static let flag = false`로 분기를 막으면 옵티마이저가 그 분기를 통째로 걷어내므로, 릴리즈 바이너리의 `strings`에서 그 분기에만 쓰이던 문자열이 사라진다. 살아 있어야 할 문자열 하나를 대조군으로 같이 확인하면 "검색이 실패한 것"과 "정말 없는 것"이 구분된다.
- **단, UTF-8 15바이트 이하 Swift 문자열 리터럴은 바이너리에 리터럴로 안 남는다** — Swift small string은 명령어 immediate로 인라인 인코딩된다. `strings`·바이트 검색의 대상과 대조군은 **16바이트 이상** 문자열로 골라야 한다. 실측(Zappy 1.12.0, 2026-08-28): 살아 있는 코드의 `"BatteryPercent"`(14B)는 0건, `"AppleSmartBattery"`(17B)는 1건. 짧은 대조군을 썼다면 "제거 확인"이 헛검증이 될 뻔했다.

## 기록

### 2026-12-04 — Xcode 27.2로 올린 뒤 시뮬레이터가 막힌다: CoreSimulator out of date와 첫 실행 구성 요소

- 증상: `xcrun simctl list`가 끝나지 않았고, 그 뒤에 `xcodebuild -runFirstLaunch`와 SecurityAgent(관리자 암호 창)가 떠 있었다. 그동안 xcodebuild는 `CoreSimulator is out of date. Current version (1051.55.0) is older than build version (1174.21.0)`과 `DVTCoreDeviceCore` 플러그인 로드 실패를 찍고 시뮬레이터 지원을 끈다. 기기용 `archive`와 `-showBuildSettings`는 그대로 된다.
- 홍이 암호를 넣자 `Install Succeeded`와 `CoreSimulator detected version change` 뒤로 시뮬레이터가 돌아왔다. 관리자 암호는 사람만 넣을 수 있으니, Xcode를 올린 날은 시뮬레이터 작업 전에 먼저 알린다.
- 근거: [한능검 2.4.0 기록](../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%ED%95%9C%EB%8A%A5%EA%B2%80/%ED%9A%8C%EB%8F%85%EA%B3%BC%2081%ED%9A%8C%202026-12-04.md), 세션의 `ps` 출력(`runFirstLaunch`, SecurityAgent)과 xcodebuild 경고, Claude 대화 2026-12-04.

### 2026-09-02 — tuist `extendingDefault`는 버전을 **"1.0" 리터럴로 박는다** ★★ (Fadeo 1.1)

`Project.swift`에서 `MARKETING_VERSION`을 1.1로 올리고 `tuist generate`까지 했는데, 업로드가 이걸로 죽었다.

```
[altool] ERROR: Invalid Pre-Release Train.
The train version '1.0' is closed for new build submissions (90186)
```

IPA를 열어 보니 `CFBundleShortVersionString = 1.0`. tuist의 `.extendingDefault(with:)` 기본 Info.plist가 **빌드 세팅을 참조하지 않고 "1.0"을 리터럴로 넣기 때문**이다. `MARKETING_VERSION`을 아무리 바꿔도 번들에는 안 들어간다.

```swift
infoPlist: .extendingDefault(with: [
    "CFBundleShortVersionString": "$(MARKETING_VERSION)",     // ← 직접 연결해야 한다
    "CFBundleVersion": "$(CURRENT_PROJECT_VERSION)",
    ...
])
```

**첫 릴리스에서는 절대 안 드러난다** — 1.0.0이면 기본값과 우연히 같다. 두 번째 버전을 올릴 때 처음 터진다.

확인법: `plutil -p Derived/InfoPlists/<타겟>-Info.plist | grep CFBundleShort` 또는
`unzip -p fastlane/build/<앱>.ipa "Payload/<앱>.app/Info.plist" | plutil -p -`.


### 2026-08-25 — 앱 아이콘은 1024·알파 없음이어야 하고, 그걸 코드로 만들 때 두 번 걸린다 (현상중)
- 맥락: [즉석카메라](../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%EC%A6%89%EC%84%9D%EC%B9%B4%EB%A9%94%EB%9D%BC/README.md) 아이콘을 Swift 렌더 스크립트로 생성.
- 배운 것:
  - **`NSImage.lockFocus()`는 화면 배율을 탄다.** 1024로 그려도 레티나에서 **2048**이 나오고 **알파 채널이 남는다.** 앱스토어는 알파 있는 아이콘을 거부한다.
  - **알파 없는 24비트 비트맵에는 CoreGraphics가 못 그린다.** `NSBitmapImageRep(..., samplesPerPixel: 3, hasAlpha: false)`를 만들어 `NSGraphicsContext`로 그리면 **SIGTRAP(exit 133)으로 죽는다.**
  - 정답: **`CGContext`를 `CGImageAlphaInfo.noneSkipLast`로 직접 만든다**(32비트지만 알파를 안 쓴다) → `NSGraphicsContext(cgContext:flipped:)`로 감싸 AppKit 드로잉 → `CGImageDestination`으로 PNG 저장. 크기·알파를 정확히 통제할 수 있다.
- 근거: `(로컬 경로)`, 커밋 `46880ae`.

### 2026-08-20 — 기능을 코드를 지우지 않고 출시에서 빼기

- 맥락: [Zappy](../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/Zappy/README.md) 1.7.0에서 데스크톱 펫을 빼고 제출해야 했다. 코드는 남기고 싶었다 — 캐릭터 설계만 다시 잡으면 되돌릴 것이라서.
- 배운 것:
  - **게이트는 가장 안쪽에도 하나 둔다.** 메뉴 항목을 안 만드는 것만으로는 부족했다. 개발 빌드에서 켜 뒀던 `UserDefaults` 값이 남아 있으면 출시판에서 창이 떠버린다. `isOn` 게터 자체를 `flag && defaults`로 바꿔서 저장된 설정과 무관하게 꺼지게 했다.
  - **동기화 폴더에서 파일 하나 빼기**는 pbxproj를 손으로 고쳐야 한다. Xcode 16 형식이라 `PBXFileSystemSynchronizedBuildFileExceptionSet { membershipExceptions = ("zappy-snowman.usdz"); target = <Zappy> }`를 새로 만들고, `AppShell` 동기화 루트 그룹에 `exceptions = (그 세트)`를 달았다. 원래 이 절엔 "위젯 타깃에서 앱 전용 소스를 뺀다"는 용례만 있었는데, **타깃이 하나뿐인 폴더에 걸면 = 아무 데도 안 들어간다**로 쓸 수 있다.
  - **검증은 산출물에서 한다.** 번들에 usdz가 없는지 `find`, 펫 메뉴가 안 만들어지는지 릴리즈 바이너리 `strings`. 후자가 이번의 수확 — `Desktop Pet`·`Keep on Top`은 사라졌고 `Restore Purchases`는 남아 있어서, grep이 헛돈 게 아니라 코드가 정말 빠졌다는 뜻이 됐다. 디버그 빌드로는 이게 안 된다(문자열이 `Zappy.debug.dylib`에 있고 최적화도 안 된다).
- 근거: 커밋 `e666e7d` (`Sources/CuteBattery/DesktopPet.swift`의 `featureEnabled`, `Zappy.xcodeproj/project.pbxproj`, `package-app.sh`). 번들 988KB(usdz 400KB 미포함).

### 2026-08-22 — 시크릿을 커밋하지 않고 Info.plist 에 넣기

- 맥락: 보험찾개냥에 카카오 로그인을 붙이면서. 카카오는 `kakao<네이티브 앱 키>://oauth` 를 URL 스킴으로 등록해야 로그인 창에서 앱으로 돌아오는데, **Info.plist 는 커밋되는 파일이라 키가 저장소에 들어간다.**
- 배운 것:
  - **세 조각이 맞물린다.** ① Info.plist 에 `kakao$(KAKAO_NATIVE_APP_KEY)` ② `ios/Flutter/Kakao.xcconfig` 에 `KAKAO_NATIVE_APP_KEY = <값>` (gitignore) ③ `Debug.xcconfig`·`Release.xcconfig` 에 `#include? "Kakao.xcconfig"`.
  - **`#include?` 의 `?` 가 핵심이다.** 물음표 없는 `#include` 는 파일이 없으면 빌드가 실패한다. 물음표를 붙이면 없을 때 건너뛰고, 변수는 빈 문자열로 치환된다 — **키를 못 받은 사람도 빌드는 되고 로그인만 안 된다.** CI 가 이 파일 없이 도는 것도 이 덕분이다.
  - **치환됐는지는 빌드 산출물에서 확인한다.** `PlistBuddy -c "Print :CFBundleURLTypes:0:CFBundleURLSchemes:0" Runner.app/Info.plist`. 안 되면 `kakao` 다섯 글자만 남는데, **그 상태로도 앱은 멀쩡히 뜨고 로그인만 안 돌아온다** — 그래서 눈으로 확인할 값이 필요하다.
  - 템플릿(`Kakao.xcconfig.example`)은 커밋한다. 이름만 남기고 값은 비운다.
- 근거: 보험찾개냥 PR #63 (`Client/ios/Runner/Info.plist`, `Client/ios/Flutter/*.xcconfig`, `Client/.gitignore`). 시뮬레이터 빌드 산출물에서 `kakao`+32자 hex 로 치환된 것을 확인.

### 2026-09-15 — ad-hoc 재서명으로 크래시를 재현하면 권한을 뺀 탓에 죽는다 (탭탭 macOS)

- 맥락: 탭탭 팀원 맥에서 build 8이 즉시 크래시. Distribution 서명 아카이브는 로컬 실행이 안 돼 `codesign --force --deep -s - --entitlements <sandbox+network만>`로 재서명해 띄웠다.
- 배운 것: **App Group·iCloud entitlement를 뺀 재서명본은 샌드박스가 그룹 컨테이너 접근을 막아 `Core/AppGroupContainer.swift:29: Fatal error: Failed to initialize ModelContainer`(SQLite 23, `Sandbox access to file-read-data denied`)로 반드시 죽는다** — 원래 크래시와 무관한 거짓 재현이다. **이전 빌드(build 6)를 같은 방식으로 돌리는 대조군**을 두면 같은 자리에서 죽어 바로 가려진다. 게다가 한 번 실행한 재서명본은 LaunchServices에 등록돼 TestFlight 「열기」를 가로챈다(→ [TestFlight 기록](../AppStore/TestFlight%20%EB%82%B4%EB%B6%80%20%EA%B7%B8%EB%A3%B9%EA%B3%BC%20%EC%88%98%EC%B6%9C%20%EA%B7%9C%EC%A0%95.md)) — 끝나면 지우고 `lsregister -u`.
- 근거: 재현 로그 두 벌(build 8·6 모두 `EXC_BREAKPOINT` · 프레임 `AppGroupContainer.shared` ← `MacApp.body.getter (TapTapMac.swift:49)`), build 6→8 `Info.plist` diff는 이름 2개·빌드 번호뿐.

### 2026-10-01 — `strings`·바이트 검색으로 짧은 Swift 리터럴은 못 찾는다 (Zappy 1.17 너구리 삭제 검증)

- 맥락: [Zappy](../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/Zappy/README.md) 1.17에서 너구리 테마를 지우고 릴리즈 산출물로 확인하려다 — `strings -a` 결과에 `모찌`(대조군)조차 0건, 바이트 검색(`open(bin,'rb').read().count('모찌'.encode())`)으로는 `모찌` 1건·`너구리` 0건·`W 충전기`(새 문자열) 0건.
- 원인: ① `strings`는 ASCII 연속 문자열만 뽑는다 — 한글 리터럴은 애초에 안 나온다. ② Swift는 **UTF-8 15바이트 이하 문자열을 immediate(small string)로 코드에 인라인**하므로 데이터 섹션에 리터럴이 없다 — "W 충전기"(11바이트)는 바이트 검색으로도 0건. "너구리" 0건이 삭제의 증거가 아니라 원래 안 보이는 것일 수 있다.
- 적용: 산출물 검증은 **16바이트 이상의 특징적인 리터럴**(긴 문장·식별자 `menuBarLabel` 같은 ASCII 심볼)로 하고, 대조군도 같은 조건으로 고른다. 짧은 한글은 소스 grep + 빌드 성공으로 대신한다. 1.7의 `strings | grep '^mouseEntered'`가 통했던 건 ASCII 셀렉터 이름이라서다.

### 2026-10-03 — `swift build`는 통과하는데 `xcodebuild`만 `cannot find type`으로 죽는다 (Zappy 1.18 작업분)
- 맥락: [Zappy](../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/Zappy/README.md) `L10n.swift`에 `static func chargeNote(_ note: ChargeNote)`를 넣고 `ChargeNote` enum은 `BatteryHealth.swift`에 뒀다. `swift build`는 성공, `xcodebuild -scheme Zappy`는 `L10n.swift:93:36: error: cannot find type 'ChargeNote' in scope`.
- 배운 것: **`L10n.swift`·`Themes.swift`·`Mono.swift`·`Shared.swift`는 위젯 타깃에도 들어간다.** SPM(`Package.swift`)은 앱 타깃 하나라 전부 보이지만 Xcode 위젯 타깃엔 `BatteryHealth.swift`가 없다. 이 파일들이 참조하는 타입은 같은 공유 파일 안에 정의해야 한다 → enum을 `L10n.swift`로 옮겼다. **공유 파일을 고쳤으면 `swift build`만으로 끝내지 말고 `xcodebuild`까지 돌린다.**
- 근거: [개발 기록 10-03](../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/Zappy/Zappy%20%EA%B0%9C%EB%B0%9C%20%EA%B8%B0%EB%A1%9D%202026-10-03.md) (작성 시점 미커밋).
