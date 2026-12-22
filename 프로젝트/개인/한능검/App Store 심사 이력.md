---
type: project
status: active
created: 2026-08-28
updated: 2026-12-14
---

# App Store 심사 이력 — 한능검 정복

| | |
|---|---|
| 앱 이름 | **한능검 정복** (홍이 ASC에서 생성) |
| App ID | `6806144570` |
| Bundle ID | `com.hong.hangeom` |
| 팀 | `WN2B884S76` |

## 2.6.0 (24, Android 25): 2026-12-14 제출, 심사 대기

- 내용: 채점 뒤 단서에서 정답 선지로 가는 화살표(`ClueArrow.tsx`), 왕 아이콘과 시작 화면(첨성대가 다른 앱과 겹쳐 교체), 화면 전환 깜빡임 수정, 회차 진행 링의 % 표시, App Store 부제와 키워드 교체, Android 인앱 리뷰 요청.
- **무료 범위 축소 (홍 2026-12-14)**: 최신 회차 50문항 전부 무료이던 해설과 요약 노트를 1~3번만 무료로 줄였다. 목록 맨 위 회차만 풀어도 요약 노트 154개 가운데 47개가 열리고 연표의 주제 요약은 잠금 없이 보였다. 기출 풀이, 정답, 강의는 그대로 무료다.
- **사용자 지표 (홍 2026-12-14)**: Amplitude 프로젝트 「한능검 정복」에 설치별 임의 ID로 이벤트를 보낸다. 답과 점수는 보내지 않고 설정에서 끌 수 있다. 출시 빌드(`VITE_ANALYTICS=1`)에서만 켜진다.
- 개인정보: 방침을 Notion에서 GitHub Pages(`hangeom-docs/privacy.html`)로 옮겼다. App Privacy가 9월부터 「수집 안 함」이어서 2.4의 익명 집계도 빠져 있었다. 기기 ID, 구입 내역, 제품 상호 작용(분석, 신원 연결 안 됨, 추적 안 함)으로 고쳐 게시했고 Play 데이터 보안도 맞췄다.
- 지뢰: 이름 없는 CSS `animation` 단축값은 Vite 압축기가 `none`으로 줄여 View Transitions가 조용히 꺼진다. 규칙마다 이름까지 적는다. App Privacy는 데이터 유형 설정을 끝까지 마치지 않고 탭을 닫으면 선택이 남지 않는다.
- 남은 것: 승인 확인, 공개 뒤 Amplitude 수신과 구매 퍼널 확인, Android 실기기 화면 확인. 앱 설치 중심 웹사이트는 12월 14일 배포했고 웹 결제를 닫았다(`SELL_ON_WEB=false`, 기존 구매자는 주문번호로 연다). 사이트맵은 다시 제출해 13개 주소를 읽었다. 색인 요청은 그날 구글 계정 할당량 초과로 하나도 접수되지 않아 다음 날 다시 한다. 홈도 「크롤링됨, 현재 색인 안 됨」이다.

## 2.2.0 (build 10) — 2026-09-04 14:18 제출 → 중복 스크린샷 16장 정리 → **14:20 재제출 (WAITING_FOR_REVIEW)** — AI 예상 모의고사 5회 + 리뷰 요청

- 내용: 제80회 AI 예상 모의고사 5회분(250문항, `predict-80-N.json`, 앱 에디션·심화 전용) + 스토어 리뷰 요청 브리지(`hangeomReview`, 60점+ 완주 2회째, 버전당 1회). What's New ko/en-US. 상세: [AI 예상 모의고사](AI%20%EC%98%88%EC%83%81%20%EB%AA%A8%EC%9D%98%EA%B3%A0%EC%82%AC%202026-09-04.md).
- 검증: Maestro 회귀 30장(예상 모의고사 구간 추가) 통과. 2.1.0에서 배운 대로 버전 네 곳(pbxproj·Fastfile 3곳·`APP_VERSION`) 동시 갱신, `resubmit` 기본 빌드 10.
- 밟은 지뢰: ① `src/review.ts`를 만들자 기존 `Review.tsx`(오답노트)와 **대소문자만 다른 파일명**이라 Vite 빌드가 실패(macOS 대소문자 무시 FS) → `storeReview.ts`로 개명. ② Maestro `visible: "예상 1회"`가 실패 — 행 라벨은 제목+부제가 이어 붙으므로 `"예상 1회.*"` 정규식이어야 한다(기존 `무작위 50문항.*`과 같은 규칙). ③ 스크린샷 이중 업로드 재발(4세트 전부 10장) → cancel → dedupe → resubmit(표준 절차).

## 2.1.0 (build 9) — 2026-09-04 02:17 제출 → **당일 통과·출시 (READY_FOR_SALE, 홍 확인)** — 위젯·iCloud 백업·학습 알림 + ASO 메타데이터 교체

2.0.2 승인(09-04 새벽) 직후. 원래 "2.0.3 메타데이터만"이었으나 소스에 09-03 15:13~15:29 작업(위젯·iCloud KV·알림)이 이미 들어 있고 되돌릴 스냅샷이 없어 **홍 결정(09-04)으로 2.1.0에 함께 실었다.**

| 항목 (ko) | 2.0.2 | **2.1.0** |
|---|---|---|
| 이름 | 한능검 정복 | **한능검 정복 - 한국사 기출** |
| 부제 | 심화·기본 최신 기출 전 문항 · 해설·노트 | **한국사능력검정시험 심화·기본 전 문항 해설** |
| 키워드 | 한능검,한국사능력검정시험,한국사,기출문제,심화,기본,3급,4급,공무원,공시,수능한국사,오답노트,요약노트,기출,역사 | **기출문제,3급,4급,9급,공무원,공시,수능한국사,오답노트,요약노트,역사,국사,문제집,모의고사,해설,cbt,시험** |

- 기능: 홈 위젯(D-day·오늘 푼 문항, `HangeomWidget` 타깃 `com.hong.hangeom.widget`, 앱 그룹 `group.com.hong.hangeom`) · iCloud 키-값 백업(`cloud.ts`↔`SceneDelegate CloudSink`, 키 단위 병합·`updatedAt` 큰 쪽 우선, 로컬 우선) · 학습 알림(설정 토글, 매일 20:00). What's New ko/en-US 작성.
- 검증: `maestro/record.sh 2.1.0` 27장 통과(`maestro/shots/20260904-0153-2.1.0`). 첫 시도는 `/tmp/hangeom-derived` SPM 캐시 파손(exit 74) → `SourcePackages` 삭제 후 통과.
- 버전 네 곳: pbxproj `2.1.0/9`(App 타깃 2곳, 위젯은 이미 2.1.0/9) · Fastfile `app_version` 3곳 · `resubmit`의 `HANGEOM_BUILD` 기본값 9 · `src/Settings.tsx` `APP_VERSION`.
- **밟은 지뢰**: ① 첫 `release`가 서명에서 실패 — App Group 포털 미등록 + iCloud capability 없음. iCloud는 API(`bundleIdCapabilities` ICLOUD 201), App Group은 `aside repl`로 포털 등록·앱/위젯 연결 → 재실행 통과(플레이북 반영). ② 스크린샷 이중 업로드(4세트 전부, 11장) → `cancel-review` → `dedupe-screenshots` → `resubmit`. ③ `resubmit` 기본 `HANGEOM_BUILD`가 4라 1차 재제출 실패 → `HANGEOM_BUILD=9`로 02:17 제출 성공, 기본값 9로 수정.
- 남은 것: 승인 후 며칠 뒤 `itunes.apple.com/search?term=한국사&country=kr&entity=software`에서 6806144570 순위 재측정(09-04 기준 50위 밖). 위젯·iCloud 복원은 실기기에서 확인 필요(시뮬레이터 Maestro는 웹뷰 플로우만 검증).

## 2.0.2 (build 8) — 2026-09-03 15:07 최종 재제출 (WAITING_FOR_REVIEW)

홍 실기기 확인 "가로가 별로" → 원인은 세로 고정. **iPadOS 26에선 `UIRequiresFullScreen`이 폐기**돼 세로 전용 앱이 가로에서 떠 있는 창으로 나온다 — 플래그 제거 + iPad 전 방향 허용(리사이즈 가능 창, 단일 컬럼이라 성립). iPhone은 세로 유지. iPad 회귀 118단계 재통과, build 8. 이중 업로드 6번째(9장) → 취소→정리→재제출. 최종: build 8 · 4세트 × 6장.

## (build 7) — 15:54 제출 → 가로 지원 위해 자진 취소 — 영어 페이지 + iPad

홍 지시 연타: 유료 전환 직접 완료(₩6,600) → "iPad용도 개발해". build 6 심사를 취소하고 iPad를 실어 build 7으로.
- **iPad 지원**: `TARGETED_DEVICE_FAMILY "1,2"` + **세로 고정 + UIRequiresFullScreen**(문제집 UX·멀티태스킹 요건 회피). 레이아웃은 기존 720px 중앙 컬럼이 그대로 성립.
- **iPad에서 잡은 실버그**: 터치 핸들러가 720px `.wrap`에 있어 **좌우 거터에서 시작한 스와이프가 죽었다** → `.wrap.q`를 전체 폭으로 펴고 내용은 패딩 중앙 정렬. 열린 강의 iframe은 여전히 터치 사각지대(구조상 수용) — 플로우는 캡슐 탭(맨 위로) 후 상단에서 스와이프.
- **iPad 시뮬 함정**: iPad Pro 시뮬레이터가 가로로 부팅돼 세로 앱과 좌표축이 어긋남 — Simulator 창 열고 ⌘← 회전 후 주행. iPad 회귀 118단계 통과.
- 스토어 컷: `storeshots.py`를 크기 무관으로(세로 기준 폰트 스케일), iPad 2064×2752 세트(i01~i06)를 ko·en 각각 — deliver가 해상도로 APP_IPAD_PRO_3GEN_129에 매핑.
- 이중 업로드 5번째(10장 제거) → 재제출. 최종: build 7 · ko 6+6 · en-US 6+6.

## (build 6) — 2026-09-03 제출 → iPad 포함 위해 자진 취소

홍 지시: 가격은 직접(₩6,600, ASC 웹), 주 언어 영어 + 스크린샷에 유튜브. 내용:
- **en-US 로케일 신설** — 이름 "한능검 정복 – Korean History", 영문 설명·키워드·릴리스 노트, 영문 헤드라인 스크린샷 6컷(`storeshots.py` compose(SHOTS_EN)).
- **스크린샷에 강의 플레이어** — 래퍼에 중립 포스터(탭 전 유튜브 미로드)를 넣어 강사 초상 없이 플레이어 UI를 노출(s3). 초상권·5.2 리스크 회피 + 문항 로딩 개선 부수효과.
- 절차 지뢰: 출시된 버전은 편집 불가 → `POST /v1/appStoreVersions`로 2.0.2 레코드 선생성 → 편집 가능 appInfo가 생김 → `add-locale`(appInfo id! appInfoLocalization id 아님) → release(build 6) → cancel→dedupe(ko 1장)→resubmit. **`set-primary en-US`는 "모든 버전에 en-US 스크린샷 필요" 409** — 이미 출시된 과거 버전엔 넣을 수 없으므로 2.0.2 출시 후 재시도.
- asc.swift에 generic `patch` 추가.

## 2.0.1 (build 5) — 2026-09-02 18:25 제출 → **당일 통과·출시** (READY_FOR_SALE)

2.0.0 통과 확인 직후 당일 후속. 내용: 앱 내 강의 재생(https 래퍼 — 임베드 오류 153 해결), 채점 시 자료 단서 강조(태그 매칭), 화면 전환·엣지 뒤로가기(iOS 곡선), 신호색 톤 다운, disabled 터치 사각지대 수정, 스토어 스크린샷 6컷 재촬영(최종 색감).
**deliver 스크린샷 이중 업로드 4번째 재현** → cancel → dedupe(4장) → `HANGEOM_BUILD=5 resubmit`. 이 왕복이 고정 비용이 됐다 — 다음 릴리스 땐 release 후 자동으로 screenshots 검증→dedupe→resubmit까지 스크립트로 묶을 것.
확정: 2.0.1 WAITING_FOR_REVIEW · build 5 · ko 6장.

## 2.0.0 (build 4) — 2026-09-02 제출 → 당일 통과·출시 (READY_FOR_SALE)

홍 지시 "이제 제출해". 거의 전부 새로 만든 릴리스: 총 1,849문항(심화 1,149·기본 700), 전 문항 해설, 사진 선지 107문항 복원(자유이용 사진 395장 + 출처 표기), 주제별 풀기·모의고사·연표·약한 주제, 온보딩·설정, 노션형+리퀴드 재설계. 스크린샷 6컷 재생성(`tools/storeshots.py`, s6=사진 문항).

- 04:32 `fastlane ios release` — 아카이브 5분, 업로드, 메타·스크린샷, 04:37 제출
- **또 스크린샷 이중 업로드**(01~04 두 장씩, 10장) — 플레이북 그대로: `cancel-review` → `dedupe-screenshots`(4장 제거) → `HANGEOM_BUILD=4 fastlane ios resubmit` → 04:39 재제출. deliver 업로드 경합은 세 번째 재현이라 이제 **제출 직후 `asc screenshots` 검증이 고정 절차**다.
- 확정 상태: 2.0.0 WAITING_FOR_REVIEW · build 4(2026-09-02 04:35 KST 업로드분) attached · ko 스크린샷 6.

## 1.1 (build 3) — 2026-09-01 제출 → **READY_FOR_SALE** (2026-09-01 확인)

> 2026-09-01 밤 ASC API로 지원 URL을 읽다가 확인 — 제출 당일 통과. 1.0(08-30 제출)에 이어 두 번째 무리젝.

1.0이 **READY_FOR_SALE**로 통과한 직후 제출. 기본 모드(640문항)·오답노트·요약 노트(60 topic)·좌우 스와이프·홈 개편(D-day·현황·이어풀기)을 한 번에 실었다.

| 항목 | 내용 |
|---|---|
| 부제 | `심화·기본 기출 1,742문항 · 요약 노트` (24/30자) |
| 키워드 | 기본·4급·요약노트 추가 (63/100자) |
| 스크린샷 | **새 UI 5장** — Pro Max 시뮬레이터에서 Maestro(`maestro/store.yaml`)로 원본을 찍고 `tools/storeshots.py`가 다크 프레임+헤드라인 합성. 강의 카드는 접힌 상태로만(초상권) |
| 심사 메모 | 요약 노트가 자체 재서술 저작물임을 추가 |
| 파이프라인 | `fastlane ios release` 한 번에 아카이브→업로드→메타→제출 성공 |

### 밟은 지뢰 — 이중 업로드 후 정리 경로

deliver가 또 스크린샷을 **두 번 올려 10장**이 됐다(플레이북 경고 그대로). 제출 후엔 삭제가 잠기므로 `asc cancel-review` → 정리 → 재제출로 갔는데, **취소하면 버전 상태가 PREPARE_FOR_SUBMISSION이 아니라 `DEVELOPER_REJECTED`가 된다.** `asc screenshots`·`dedupe-screenshots`가 PREPARE만 편집 가능으로 보고 있어 **"removed: 0"으로 조용히 무동작**했다. 도구의 상태 가드에 DEVELOPER_REJECTED를 추가해 재컴파일 → 5장 제거 → 새 `resubmit` lane(스크린샷·메타·바이너리 skip, 제출만)으로 재제출. 스킬 플레이북에 반영.

## 1.0 (build 2) — 2026-08-30 아이폰 전용 전환

**아이패드 스크린샷 요구를 피하려고 iPad 지원을 뺐다** (홍 결정 2026-08-30). `TARGETED_DEVICE_FAMILY = "1,2"` → `1` (Debug·Release 2곳), 빌드 넘버 1→2. IPA의 `UIDeviceFamily [1]`·`CFBundleVersion 2`를 업로드 전에 확인했다. 아이폰 전용이어도 아이패드에선 호환 모드로 실행된다. build 2 업로드 → VALID → 버전 1.0에 연결 완료. 남은 것은 build 1 때와 동일(아래 셋).

## 1.0 (build 1) — 2026-08-28 준비 중

### 진행 상태

| 단계 | 상태 |
|---|---|
| 아카이브·IPA | ✅ `fastlane/build/App.ipa` (1.3MB) |
| 바이너리 업로드 | ✅ build 1 · **VALID** → **build 2로 교체 (2026-08-30)** |
| 버전 연결 | ✅ `asc attach-build` |
| 메타데이터(ko) | ✅ 이름·부제·설명·키워드·심사메모 |
| 스크린샷 | ✅ 5장 (1320×2868) — **중복 제거 후 5장 확정** |
| **지원/개인정보 URL** | ⏳ 홍이 Notion으로 작성 예정 |
| **가격 ₩4,400** | ⏳ ASC 웹 |
| **App Privacy** | ⏳ ASC 웹 (전부 "수집 안 함") |
| 심사 제출 | ⏳ 위 셋 완료 후 `fastlane ios submit` |

### 이름이 바뀌었다

제안은 `한국사 정복 - 한능검 기출`이었는데 홍이 ASC에서 **`한능검 정복`**으로 생성했다. 메타데이터를 거기 맞추고, 빠진 "한국사" 검색어는 **부제(`한국사 심화 기출 1,102문항`)와 키워드**로 채웠다.

### 밟은 지뢰 넷 (전부 스킬 플레이북에 반영)

1. **`build_app`이 `invalid byte sequence in UTF-8`로 죽었다** — 진짜 원인은 **Xcode 26부터 export method가 `app-store` → `app-store-connect`로 바뀐 것**. gym이 옛 값을 보내 실패했고, 그 에러를 처리하던 코드가 **한글 경로 때문에 UTF-8 예외**로 죽어 원인이 가려졌다. `export_options: { method: "app-store-connect" }`로 해결.
2. **설명의 괘선(`─`)을 ASC가 거부** — *"Description can't contain the following character(s): ─"*. ASCII 하이픈으로 교체. (`■`는 통과)
3. **스크린샷이 이중 업로드됐다** — 로그에 `Successfully uploaded all screenshots`가 2번 찍혔고 실제로 **10장**이 올라갔다. 플레이북이 경고한 그대로라 **제출 전 API로 장수를 검증**해 5장으로 정리했다.
4. **`submit_for_review: false`면 deliver가 빌드를 연결하지 않는다** — `build_number`를 줘도 붙지 않는다. `asc attach-build`로 직접 연결.

### 도구 개선

`asc`에 명령 넷을 추가했다 — `builds` · `attach-build` · `screenshots` · `dedupe-screenshots`. 3번 지뢰(이중 업로드)를 API로 잡으려면 목록·삭제가 필요한데 기존 도구엔 없었다.

## 2.3.0 (12) — 2026-09-09 제출 · **유료 → 무료 + 잠금해제 IAP**

홍 결정으로 09-17 트립와이어를 앞당겨 실행했다. 무료/유료 경계와 근거는 [README](README.md)의 「가격」 절에 있다.

- IAP `com.hong.hangeom.full`(비소모성 ₩6,600, ASC id `6810125328`)을 API로 만들었다. **`MISSING_METADATA`에서 안 움직이던 마지막 조각은 지역(`inAppPurchaseAvailabilities`)이었다** — 상세는 [인앱 구매 등록 API](../../../%EC%9E%91%EC%97%85%EB%85%B8%ED%8A%B8/AppStore/%EC%9D%B8%EC%95%B1%20%EA%B5%AC%EB%A7%A4%20%EB%93%B1%EB%A1%9D%20API.md).
- 심사 스크린샷은 Maestro가 찍은 잠금해제 시트(`maestro/unlock.yaml`).
- **fastlane으로는 버전만 제출된다.** IAP를 같이 넣으려고 심사 제출을 직접 만들었다: `reviewSubmissions` → `reviewSubmissionItems` 둘(`appStoreVersion` + **`inAppPurchaseVersion`**) → `submitted: true`. 이때 fastlane이 대신 해주던 **수출 규정**(`builds.usesNonExemptEncryption=false`)을 직접 넣어야 한다.
- **출시 방식을 `MANUAL`로 바꿨다.** 승인 즉시 출시되면 앱이 아직 유료인 채로 잠금 버전이 나가고, 그때 산 사람은 **앱 값을 내고도 IAP를 또 사야 한다**(빌드 12는 기존 구매자 판정에서 빠진다). 가격 무료 전환과 출시를 같은 자리에서 해야 한다.

### 승인 뒤 할 일 (순서 중요)

1. 앱 가격을 무료로 변경 — 기준 지역 USA가 0원이라 유럽 42개 지역이 무료로 팔리던 불일치도 이때 함께 사라진다.
2. 2.3.0 출시(수동).
3. TestFlight로 구매·복원 1회 검증 — **샌드박스에서는 `AppTransaction.originalAppVersion`이 항상 "1.0"이라 전원이 기존 구매자로 잡혀 구매 흐름 자체가 안 보인다.**

## 2.3.0 — 2026-09-11 출시 (승인 09-09~10, 수동 출시)

승인 뒤 이틀간 `PENDING_DEVELOPER_RELEASE`로 잡아 뒀다. 제출할 때 `releaseType`을 `MANUAL`로 바꿔 둔 것이고, 이유는 **가격 전환과 출시가 어긋나면 어느 쪽이든 사람이 손해를 보기 때문**이다.

- 잠금 든 2.3.0이 먼저 나가고 앱이 아직 유료면 → 그때 산 사람은 앱 값을 내고도 build 12라 기존 구매자 판정에서 빠져 **IAP를 또 사야 한다**
- 가격만 먼저 무료로 바뀌고 2.3.0이 안 나가면 → **잠금 없는 2.2.0이 공짜로 풀린다**

출시 시점에 가격을 확인해 보니 **이미 전 지역 0원**이었다(KOR·USA·JPN·GBR 전부 0; 수동 가격 지역이 133개에서 USA 하나만 남고 나머지는 거기서 자동 산출). 즉 두 번째 상황이 이틀간 진행 중이었고 — 그 사이 받은 사람은 `originalAppVersion ≤ 11`이라 **영구 전체 해제 대상으로 잡힌다** — 더 늦출 이유가 없어 홍 승인 후 즉시 출시했다.

출시는 `POST /v1/appStoreVersionReleaseRequests`에 버전 관계 하나만 넣으면 된다. 몇 초 뒤 `READY_FOR_SALE`, IAP는 `APPROVED` 유지.

**남은 검증**: 실기기 구매·복원 1회. 샌드박스에서는 `originalAppVersion`이 "1.0"이라 전원 기존 구매자로 잡혀 구매 흐름이 안 보인다.

## 2.3.1 (13) — 2026-10-06 제출 · 결제 반영 수정 + 결제 유도

홍 요청(10-05) "한능검 오류 있으면 찾아서 고치고, 최근에 결제가 났으니 결제를 더 유도하게". 서브에이전트가 결제·저장 흐름을 읽기 전용으로 감사했고, 그중 결제 관련 결함을 이번에 고쳤다. 앱 폴더(`(로컬 경로)`)는 git이 아니라 커밋 해시가 없다.

**고친 결함**
- **결제했는데 앱을 껐다 켤 때까지 잠겨 있었다.** `Transaction.updates` 리스너가 없어서 승인 대기(Ask to Buy), 중단됐다 끝난 결제, 다른 기기·가족 공유 구매가 실행 중에 반영되지 않았다. 시트의 「승인되면 자동으로 열립니다」도 거짓이었다. → `StoreSink.listen()`이 거래를 `finish()`하고 웹에 `hangeom-store` 이벤트를 쏘며, 웹은 앱 복귀(`visibilitychange`) 때도 다시 묻는다(`store.ts` `watchEntitlement`).
- 결제 직후 `currentEntitlements`가 늦으면 「구매를 완료하지 못했습니다」가 떴다 → `purchase()`가 검증된 거래를 돌려주면 그 자리에서 열린 것으로 답한다.
- 설정의 구매 복원이 결과를 말하지 않았고, `AppStore.sync()` 실패(로그인 취소·오프라인)도 「구매 기록 없음」으로 보였다 → `restore-failed` 구분 + 설정에도 문구.
- **기존 유료 구매자 자동 해제가 샌드박스에서도 켜져 있었다** — 심사도 샌드박스라 심사관에게 잠금·IAP가 안 보이는 구조였다(2.1 반려 위험). → `appTransaction.environment == .production`일 때만 판정.
- 모의고사 시작이 실패하면 탭이 무반응, 빈 문항이면 화면이 죽었다 → 시작 실패 시 한 줄 안내.
- 응답 핸들러를 메인 스레드에서 부르도록 정리.

**결제 유도 (UI 원칙 안에서 — 색·장식 추가 없음)**
- 잠긴 해설 행에 **해설 첫 두 줄 미리보기**. 오답을 골랐으면 행 제목이 「고른 n번이 왜 아닌지 보기」.
- 잠금해제 시트: 사는 것 셋(해설·요약 노트·제80회 AI 예상 5회)을 행으로, 예상 모의고사에 **D-day**. 「구독 아님 · Apple 계정에 남아 재설치·기기 변경에도 열림」 — 이 시장 1★의 절반이 결제 미반영이라 사기 전 불안을 직접 말한다. 가격은 StoreKit 응답이 늦게 와도 시트에서 갱신.
- 모의고사 AI 예상 행에 「잠금해제 ›」와 D-day, 홈의 모의고사 행 부제에 「제80회 AI 예상 5회」(홈은 그전까지 유료 기능을 한 번도 언급하지 않았다).

**검증**: `tsc` 통과, 시뮬레이터 Maestro `unlock.yaml`(26단계, 오답 시 바뀌는 행 제목을 정규식으로 받게 수정)·`flow.yaml` 통과, 미리보기 두 줄 자르기는 스크린샷으로 확인(첫 빌드는 padding 때문에 셋째 줄이 비쳐 margin으로 고침). 실결제 즉시 반영은 실기기에서만 확인 가능.

**제출**: `fastlane ios release`를 홍이 실행(자동 모드에서 제출이 막힘). Fastfile `app_version` 2.3.1, **`skip_screenshots: true`** — 새 버전은 이전 스크린샷을 이어받는다. 제출 후 `asc state` → `WAITING_FOR_REVIEW`, build 13 VALID, 로케일·기기별 6장씩(중복 없음). 심사 메모에 IAP 위치와 2.3.1 변경을 추가했다.

**남은 것**
- iCloud 백업이 키 단위 덮어쓰기라 기기 두 대에서 풀이 기록이 유실될 수 있다(`cloud.ts` 병합 필요, 외부 변경 알림도 안 받음).
- iPad 필기(`Ink.tsx`)가 같은 localStorage(~5MB)를 써서 꽉 차면 풀이 저장이 조용히 실패한다.

## 2.3.2 (14) — 2026-10-07 제출 · 스토어 스크린샷 교체

홍 요청(10-07) "판매 이미지 업데이트해줘, 새로운 기능이 생겼던데 적용해줘". 스토어 스크린샷이 2.0.2(09-03) 화면 그대로라 그 뒤 생긴 모의고사·AI 예상 모의고사(2.2.0)가 한 장도 없었다. 같은 날 `asc state`로 **2.3.1 READY_FOR_SALE**을 확인했다. 출시된 버전의 스크린샷은 편집할 수 없어 2.3.2를 새로 냈다.

- **컷 변경**: 05 「기본 시험도 전 회차」(01과 거의 같은 홈)를 **「실전 모의고사 · AI 예상 5회」**(모의고사 화면, 예상 1~5회는 「잠금해제 ›」로 보임)로 바꿨다. 01 서브라인은 「국사편찬위원회 기출 전 회차 무료 · 시험 D-day」로 2.3 무료 전환을 반영했다. 나머지는 문구를 두고 현재 UI로 다시 찍었다. en-US도 같은 구성이다.
- **도구**: `maestro/store.yaml`에 `s5-mock` 단계를 넣었다. iPhone 17 Pro Max(`maestro/shots/20261007-1317-store-2.3.1`)와 iPad Pro 13″(`…-1319-store-2.3.1-ipad`)에서 촬영했고, `tools/storeshots.py`로 합성했다. 이전 합성본은 `store/_old-20260903/`에 있다.
- **같이 고친 것**: 설정 화면 `APP_VERSION`이 2.3.1 출시 뒤에도 `'2.3.0'`이었다 → `'2.3.2'`. `resubmit`의 `HANGEOM_BUILD` 기본값도 10에 머물러 있어 14로 올렸다.
- **Fastfile**: `deliver_all`을 `skip_screenshots: false` + `overwrite_screenshots: true`로 바꿨다. 이어받은 이전 컷이 지워진 뒤 새 컷이 올라간다. **스크린샷을 바꾸지 않는 다음 릴리스에서는 `true`로 되돌린다.**
- **제출**: 홍이 `fastlane ios release`를 직접 실행했다. 자동 모드는 제출용 스크립트 작성까지 막았다. 13:49 제출 → `WAITING_FOR_REVIEW`, build 14 VALID. `asc screenshots`로 ko·en-US × iPhone·iPad **네 세트 모두 6장, 이중 업로드 없음**을 확인했다. 로그의 `Successfully uploaded all screenshots`도 한 번만 찍혔다.
- **되돌림 조건**: 05 화면은 「제80회 AI 예상 · D-10」을 보여 준다. 10-17 시험이 끝나면 회차가 지난 문구가 된다. 81회 예상 세트를 내는 릴리스에서 다시 찍는다.

## 2.3.4 (16): 2026-11-12 16:23 심사 제출

홍이 구매창 무료 해설 미리보기 변경의 앱스토어 제출을 요청했다. 기존 fastlane API 인증으로 아카이브, 서명, 업로드와 심사 제출을 완료했다. `asc state`로 `WAITING_FOR_REVIEW`, 연결된 빌드 16 `VALID`를 재확인했다. 버전 ID는 `3ff39ddf-d11a-434f-bc06-c205552a0a53`, 빌드 ID는 `43b99d48-80eb-4c16-a1a9-174be52f3893`다. 근거: Codex 대화와 fastlane, ASC 실행 결과, 2026-11-12. [현재 카드](README.md#현재-카드)

- 변경: 구매 화면에서 수준별 최신 기출의 실제 무료 해설을 펼쳐 보고 접을 수 있게 했다. 계속 공부하기로 구매 없이 닫을 수 있다. 한국어와 영어 출시 정보, 현재 기능에 맞는 설명문을 반영했다. `src/Settings.tsx`, iOS 앱과 위젯, Fastfile의 버전을 2.3.4로 맞췄다. 구현 기록
- 검증: 앱 에디션 빌드와 Capacitor 동기화, Release 아카이브와 서명, IPA 안의 앱과 위젯 2.3.4(16) 일치를 확인했다. IPA에 무료 해설 미리보기 코드와 심화 80회, 기본 79회 데이터가 포함돼 있다. 네이티브 UI 자동 점검은 앞선 시스템 알림 때문에 완료하지 못했고, 동일 React 구매창의 별도 렌더링에서 심화와 기본의 펼치기, 접기, 닫기와 모바일 너비를 확인했다. 실결제와 복원은 실행하지 않았다. 검증 범위
- 스크린샷: 이번에는 기존 이미지를 유지하도록 `skip_screenshots: true`로 되돌렸다. ASC의 한국어와 영어, iPhone과 iPad 네 세트가 각각 6장이고 파일명 중복이 없음을 확인했다. 새 업로드 경합으로 인한 이중 등록은 없었다. 근거: `asc screenshots`, 2026-11-12. [2.3.2 (14) — 2026-10-07 제출 · 스토어 스크린샷 교체](#232-14--2026-10-07-제출--스토어-스크린샷-교체)
- 출시: 승인 후 자동 출시하도록 제출했다. 심사 대기는 출시 완료가 아니다. 현재 판매 버전은 2.3.3이다. 근거: Fastfile의 `automatic_release: true`, `asc state`, 2026-11-12. [현재 카드](README.md#현재-카드)


## 2.3.5 (17): 2026-11-16 배포 준비, 계정 조치 대기

홍이 80회 자료 오류 수정판 배포와 Android 출시 준비를 요청했다. 지문 문단과 조사 표기를 정리하고 1, 7, 16, 24번 자료 사진, 20번 상대별곡 텍스트 자료를 보완했다. 80회 50문항의 공식 정답과 배점 합계 100을 재검증했다. 원본과 앱 데이터, 사진 출처 검사와 웹 빌드가 통과했다. 근거: 로컬 `tools/check_content.py`, `data/80.json`과 공식 문제지 대조, Codex 대화 2026-11-16. [기존 수록 기록](80%ED%9A%8C%20%EA%B8%B0%EC%B6%9C%EA%B3%BC%2081%ED%9A%8C%20%EC%98%88%EC%83%81%EB%AC%B8%EC%A0%9C%202026-10-29.md)

- iOS: 앱과 위젯을 2.3.5(17)로 맞추고 fastlane 아카이브와 IPA 서명에 성공했다. IPA의 버전과 80회 자료 이미지 6개 포함을 확인했다. ASC 조회가 `403 FORBIDDEN.REQUIRED_AGREEMENTS_MISSING_OR_EXPIRED`를 반환하여 업로드와 심사 제출은 하지 못했다. 웹은 로그인 화면으로 이동했다. 홍이 비즈니스의 필수 계약을 확인한 뒤 최신 원격 버전과 빌드 번호부터 다시 조회해야 한다. 근거: ASC API 응답, fastlane 아카이브와 IPA 검사, 2026-11-16.
- Android: 패키지 `com.hong.hangeom`, 버전 2.3.5(17), 최소 API 24와 대상 API 36을 설정했다. Google Play Billing 9.1.0 브리지에 상품 조회, 비소모성 구매, 대기 구분, RSA 서명 검증, 승인과 구매 복원을 연결했다. JDK 21과 Android SDK를 프로젝트 전용 경로에 준비했다. AAB와 디버그 APK가 빌드됐지만 출시 서명과 상품 공개키가 없어 업로드 후보는 아니다. 실제 결제와 복원은 내부 테스트에서 검증해야 한다. 근거: `android/app/build.gradle`, `HangeomStorePlugin.java`, `tools/android-release.sh`, `store/google-play/README.md`, 2026-11-16.
- Play Console: 기존 개발자 계정에 한능검은 없고 앱 만들기를 누르면 새 앱 생성 권한이 없다는 안내가 표시된다. 계정 소유자의 권한 부여가 필요하다. 앱 생성, 업로드 키와 Play App Signing, 상품 등록과 공개키 설정, 스토어 이미지와 필수 신고, 내부 테스트는 남았다. 근거: Aside로 확인한 Play Console 홈과 권한 오류 대화상자, 2026-11-16.

- 후속 확인: Jev의 계정 선택 신뢰도가 0.68로 낮아 홍 본인의 추가 두 계정을 Codex가 직접 확인했다. 개발용 계정의 hon9 개발자 계정은 Google 신원 확인 중이고 전화번호 인증 전이라 앱 만들기가 비활성화돼 있다. 별도 개인 계정은 개발자 가입 전 상태다. 우선 hon9의 인증 완료 후 등록을 이어간다. 신원 확인 문서나 비밀번호는 열지 않았다. 근거: Aside Google 계정 스킬과 Play Console 홈, 2026-11-16.
- UI 검증: 기본 Maestro 흐름은 시뮬레이터의 Apple 계정 확인창 때문에 처음 실패했다. 해당 창을 닫는 임시 전처리 후 핵심 풀이, 채점, 강의, 모의고사 잠금과 사진 선지 흐름이 종료 코드 0으로 통과했다. 실제 Play 결제 검증을 대신하지 않는다. 근거: `maestro/flow.yaml` 실행, 2026-11-16.


### Google Play 에뮬레이터 준비 2026-11-16

홍 요청으로 기존 `pixel_ssh`를 보존하고 Google Play 포함 Android 36 ARM64 이미지 revision 7과 Pixel 7 프로필로 `pixel_play`를 생성하고 실행했다. 기존 이미지의 `com.android.vending`은 `LicenseChecker.apk`였지만 새 이미지는 `Phonesky.apk`다. 새 기기 `emulator-5556`에서 Play Console 설치 링크를 열어 Play 스토어의 `Sign in` 화면을 확인했다. 근거: SDK Manager 설치 성공, AVD Manager 생성 성공, adb 패키지 경로와 UI hierarchy 직접 확인, Codex 대화 2026-11-16. [현재 카드](README.md#현재-카드)

- 완료: Google Play 포함 에뮬레이터 생성과 부팅, 실제 Play 스토어 실행 확인.
- 남음: 홍의 Google 로그인 후 Play Console 설치. 계정 신원과 전화번호 인증, 실제 Android 기기 접근 인증은 완료하지 않았다. 에뮬레이터의 인증 통과 여부도 미확인이다.
- 다음 배정: 로그인 뒤 설치부터 이어가며 에뮬레이터 준비를 다시 배정하지 않는다. 기존 챌린지 시간과 출시 마감은 변경하지 않는다.


## 2.3.5 (18): 2026-11-16 제출, 심사 대기

위 2.3.5(17) 준비본 대신 80회를 다시 검수한 빌드 18을 제출했다. 18:07 업로드, 18:10 빌드 `VALID`와 심사 제출, 18:11 조회에서 2.3.5는 `WAITING_FOR_REVIEW`, 빌드 18 연결, 승인 후 자동 출시다. 심사 대기는 출시 완료가 아니며 판매 중 버전은 2.3.4다. 근거: `fastlane ios upload_ipa`와 `fastlane ios submit` 로그, ASC API `appStoreVersions` 응답, Claude 대화 2026-11-16. [현재 카드](README.md#현재-카드)

- 내용: 공식 문제지 12쪽과 다시 대조해 13번 선지 ② 이름을 「농경문 청동기」로 정정했다(이전 값 「청동제 마구 장식」은 오식별). 14, 30, 32, 36, 37, 42, 43, 47번 자료의 문단을 복원했다. 80회만 비어 있던 태그 50문항을 새로 쓰고 해설 50문항을 79회 형식으로 다시 썼다. 45번 주제를 「경제 개발과 산업화」로 바꿔 강의 연결이 48문항이 됐다. 근거: 로컬 `data/80.json`, `store/출시_준비_2.3.5.md` 「80회 재검수」 절, 2026-11-16. [기존 수록 기록](80%ED%9A%8C%20%EA%B8%B0%EC%B6%9C%EA%B3%BC%2081%ED%9A%8C%20%EC%98%88%EC%83%81%EB%AC%B8%EC%A0%9C%202026-10-29.md)
- 사진: 자유 라이선스 자료 사진 6장을 추가했다(9, 14, 21, 28, 31, 35번, Wikimedia Commons의 PD, CC0, 공공누리 1유형). 80회 자료 사진은 12문항이다. 3번 ② 발해 영광탑, 13번 ② 농경문 청동기 선지 사진과 10, 26, 27, 29, 39, 41, 44, 50번 자료 사진은 쓸 수 있는 것을 찾지 못해 넣지 않았다. 근거: 로컬 `photos/credits.json`, Commons API 라이선스 재확인, 2026-11-16. [사진 복원 규칙](%EC%82%AC%EC%A7%84%20%EC%84%A0%EC%A7%80%20%EB%B3%B5%EC%9B%90%202026-09-02.md)
- 검증: 정답, 해설, 태그, 주제를 뺀 화면 글만 받은 별도 세션이 50문항을 모두 맞혔다(100점, 공식 답지와 코드로 채점). 이 풀이는 사진 6장 추가 전에 했고 그 뒤 글은 바뀌지 않았다. `tools/check_content.py`(사진 422개)와 웹 빌드가 통과했고, IPA와 AAB 안의 80회 수정본과 새 사진을 확인했다. 새 빌드를 시뮬레이터에서 띄워 보지는 않았다. 근거: 로컬 검사 출력과 IPA 내용 검사, 2026-11-16.
- 계약 오류 해소: 홍이 18:03 무렵 계약에 동의한 직후 몇 분 동안 같은 ASC API 요청이 200과 `403 FORBIDDEN.REQUIRED_AGREEMENTS_MISSING_OR_EXPIRED`를 오갔다. 첫 `upload_ipa`는 파일을 보내기 전에 403으로 실패했고 1분 안의 재시도에서 통과했다. 동의 직후의 403은 반영 지연이므로 다시 동의를 요청하지 말고 재시도한다. 근거: ASC API 응답과 fastlane 로그, 2026-11-16.
- 도구: 이날 `asc state`와 `asc builds`는 출력 없이 종료 코드 0으로 끝났다. 원인은 확인하지 않았고 `asc get`으로 `/v1/apps/<id>/appStoreVersions`와 `/v1/builds`를 직접 조회했다. 근거: 명령 실행 결과, 2026-11-16.
- Android: versionCode 18의 검증용 미서명 AAB만 다시 만들었다. 출시 서명과 Play 계정 조치는 위 2.3.5(17) 절 그대로 남아 있다. 근거: `tools/android-release.sh unsigned` 실행, 2026-11-16.

## Google Play 앱 등록 2026-11-19

Play Console의 새 앱 양식에 기존 입력명 「한능검 기출」과 기본 언어 한국어를 유지하고 유형은 앱, 가격은 무료로 골랐다. Android 빌드의 패키지명 `com.hong.hangeom`을 입력하자 콘솔에 「사용 가능한 패키지 이름」이 표시됐다. 무료 다운로드와 일회성 인앱 구매 모델은 프로젝트의 `store/google-play/README.md`, 패키지명은 `web/android/app/build.gradle`에서 대조했다. [현재 카드](README.md#현재-카드)

앱 생성 전의 입력 상태다. 앱을 만들려면 개발자 정책 준수, Play 앱 서명 약관, 미국 수출법에 관한 선언 세 가지를 확인해야 한다. 근거는 11월 19일 Play Console의 「앱 만들기」 화면이다.

## Google Play 비공개 테스트 준비 2026-11-19

앱이 생성된 Play Console 대시보드를 확인했다. 비공개 테스트 기본 Alpha 트랙에는 아직 버전이 없고, 프로덕션 액세스 기준의 참여 테스터는 0명이었다. [앱 대시보드](https://play.google.com/console/u/1/developers/8659976242606546267/app/4972810417107330608/app-dashboard)

도플리의 2026-07-01 갱신 가이드에서 테스터 CSV를 내려받아 44행의 서로 다른 이메일 주소가 있는지 검증했다. Play Console에 「도플리 테스터 20260701」 목록을 만들어 44명 모두 등록하고 Alpha 트랙의 테스터로 선택해 저장했다. 국가에는 대한민국을 추가했다. 콘솔의 트랙 설정은 4단계 중 2단계 완료로 표시된다. 테스터의 이메일 주소는 이 기록에 옮기지 않았다. [테스터 가이드](https://kyulabs.notion.site/1beb1a95c66380f8a879ca1e13089215?pvs=4) [Alpha 트랙](https://play.google.com/console/u/1/developers/8659976242606546267/app/4972810417107330608/tracks/4699997280995403726)

로컬의 `app-release.aab`는 미서명 검증용 빌드다. 테스트 버전 게시에는 업로드 키와 Play 공개키를 설정한 서명 빌드가 남았다. 테스터 참여 링크는 앱 게시 뒤 활성화된다. 근거는 프로젝트 `store/google-play/README.md`, `tools/android-release.sh`, Play Console 테스터 화면이다.

11월 19일 홍이 `keytool`로 한능검 업로드 키를 생성했고, 파일 존재만 확인했다. 키 내용과 비밀번호는 읽지 않았다. Play Console에서 구매용 공개키를 찾다가 앱 수익 창출에 판매자 결제 프로필 설정이 필요함을 확인했다. 결제 프로필 화면에는 기존 개인 프로필 연결과 신규 생성 선택지가 표시되며 선택은 아직 하지 않았다. 서명 빌드와 구매 검증, 비공개 테스트 버전 게시는 남아 있다. [Play Console 결제 프로필](https://play.google.com/console/u/1/developers/8659976242606546267/paymentssettings)

홍이 기존 개인 결제 프로필 연결을 승인하고 공개 판매자 정보 세 값을 제공했다. 이를 입력해 제출한 뒤 콘솔에서 결제 프로필과 지급 설정 화면이 열리는 것을 확인했다. 앱 비공개 테스트 대시보드에는 여전히 참여 테스터 0명, 테스트 버전 게시 전 상태가 표시된다. 구매용 공개키와 서명 AAB, 테스트 버전 게시가 다음 단계다. 제공받은 판매자 정보의 개인 식별값은 이 공개 기록에 옮기지 않는다. [Play Console 결제 프로필](https://play.google.com/console/u/1/developers/8659976242606546267/paymentssettings) [앱 대시보드](https://play.google.com/console/u/1/developers/8659976242606546267/app/4972810417107330608/app-dashboard)

홍이 로컬 터미널에서 업로드 키 비밀번호를 직접 입력해 첫 서명 AAB를 만들었다. 파일 크기 약 33MB와 `jarsigner -verify`의 `jar verified.`를 확인했다. 이 AAB는 Play 구매 공개키 대신 준비용 값을 넣은 versionCode 18(2.3.5)이므로 결제 검증이나 외부 테스터 배포에 쓰지 않는다. Play Console은 AAB를 유효한 App Bundle로 처리했고 Alpha와 내부 테스트 초안에 연결했다. 내부 테스트 검토 화면에는 테스터 미지정과 가독화 파일 부재 경고가 있으며, 내부 테스트 즉시 게시 확인 단계에서 멈췄다. Play Console의 해당 트랙 화면과 로컬 `tools/android-release.sh`로 확인했다. [현재 상태](README.md#현재-카드)

앱 게시 준비에서는 개인정보처리방침, 광고 없음, 정부 앱 아님, 금융 기능 없음, 건강 기능 없음, 판매자 상태, 교육 카테고리와 지원 연락처를 저장해 대시보드가 7/12 완료로 표시됐다. 광고 ID 미사용도 통합 매니페스트에서 `AD_ID` 권한이 없는 것을 확인하고 저장했다. 스토어 설명 문구는 기존 `store/google-play/ko-KR/` 초안으로 임시 저장했다. 로그인 세부정보는 유료 콘텐츠 전체를 검토자가 열 수 있는 경로가 없어 미완료로 남겼다. 콘텐츠 등급, 타겟층, 데이터 보안, 아이콘과 그래픽 및 스크린샷, 일회성 상품 등록, 공개키 반영 후 새 번들 빌드가 남았다. Play Console 대시보드와 로컬 설정 파일로 확인했다. [현재 상태](README.md#현재-카드)

같은 날 versionCode 18(2.3.5)을 내부 테스트에 게시했다. 콘솔에는 내부 테스터에게 제공됨으로 표시되지만 지정된 내부 테스터는 0명이다. 콘텐츠 등급 설문 결과는 한국 기준 3세 이상으로 저장했다. 스토어 아이콘, 기능 그래픽과 휴대전화 화면 3장을 올리고 AI 생성 애셋이 없다고 표시했다. 대시보드는 9/12 완료다. 데이터 보안은 새 테스트 빌드의 동작을 기준으로 수집과 공유 없음 초안을 저장했으며, 타겟층 완료 전이라 최종 제출은 하지 않았다. 근거는 Play Console 내부 테스트, 콘텐츠 등급, 스토어 등록정보와 데이터 보안 화면이다.

크몽 테스터가 결제 없이 모든 부분에 접근할 수 있도록 Android 비공개 테스트 전용 2.3.6(19)을 준비했다. `VITE_ANDROID_TEST_UNLOCK=1`일 때 학습 콘텐츠를 열고 Play 결제 연결을 건너뛰며 강의는 외부 YouTube 링크로 연다. 일반 출시 빌드에는 이 플래그가 없다. 웹 빌드, 콘텐츠 검사와 출시 스크립트 문법 검사는 통과했다. 19번 AAB는 홍의 로컬 키 비밀번호 입력을 기다리는 중이다. 이 번들이 서명되면 Alpha의 18번 준비용 번들을 교체하고 앱 접근과 타겟층, 데이터 보안을 마친 뒤 비공개 테스트를 게시해야 한다. 설치 링크는 아직 생성 또는 검증되지 않았고 크몽에도 보내지 않았다. 근거는 프로젝트 `web/src/store.ts`, `web/src/edition.ts`, `tools/android-release.sh`와 로컬 빌드 결과다.

## Google Play 비공개 테스트 계정 확인 2026-11-20

홍이 로컬 터미널에서 키 비밀번호를 직접 입력해 비공개 테스트용 2.3.6(19) AAB를 서명했다. 빌드는 성공했고 Play Console이 versionCode 19, 최소 API 24, 대상 API 36의 번들을 Alpha 출시 초안에 받아들였다. 모든 학습 콘텐츠를 열어 둔 시험판으로 출시 노트를 작성했다. 가독화 매핑 파일 부재 경고는 표시됐지만 번들 업로드를 막지 않았다. 근거: 로컬 빌드 결과와 Play Console Alpha 트랙 화면, 2026-11-20. [현재 카드](README.md#현재-카드)

앱 접근 제한 없음, 13세 이상 타겟층, 데이터 수집과 공유 없음, 시험판 무료 콘텐츠에 맞춘 스토어 설명을 저장했다. 기존 내부 테스트 18번은 시험판의 데이터 보안 선언과 혼동되지 않도록 일시중지했다. 게시 개요에는 Alpha 19번과 테스터 목록 등을 포함한 변경사항 14개가 대기 중이다. 심사 제출 버튼은 비활성화 상태다. 사전 확인의 유일한 문제는 대한민국 개발자 계정 정보 업데이트이며, 계정 세부정보의 사업자등록번호, 전자상거래 라이선스 번호와 발급기관 칸이 비어 있다. 두 라이선스 값은 확인되지 않아 입력하지 않았다. [Google Play 개발자 계정 정보 안내](https://support.google.com/googleplay/android-developer/answer/6223646?hl=en-CA-3)와 Play Console 게시 개요 및 계정 세부정보에서 확인했다.

크몽 판매자에게 번들과 테스터 목록 등록, 계정 확인 단계 때문에 심사 제출과 설치 링크 활성화가 남았다는 진행 상황을 전했다. 실제 설치 링크는 보내지 않았고 작업 완료 처리도 하지 않았다. 근거: 2026-11-20 크몽 대화와 Play Console 출시 초안. [현재 상태](README.md#현재-카드)

## Google Play 비공개 테스트 심사 제출 2026-11-20

한국 개발자 계정에 기존 사업자등록번호를 저장했다. 신고번호와 신고기관은 확인되지 않아 비워 두었다. Play Console의 사전 확인이 다시 끝나자 이전의 계정 정보 문제가 사라지고 변경사항 제출 버튼이 활성화됐다. 비공개 테스트 전용 2.3.6(19), 도플리 테스터 목록과 앱 정보 변경사항 14개를 Google 검토에 제출했으며, 게시 개요가 「검토 중인 변경사항」으로 바뀐 것을 확인했다. 이는 테스트 게시나 테스터 설치 가능 상태와 다르다. [한국 개발자 계정 요구사항](https://support.google.com/googleplay/android-developer/answer/6223646?hl=en-CA-3)과 Play Console 게시 개요, 2026-11-20. [현재 상태](README.md#현재-카드)

크몽 판매자에게 심사 제출과 검토 중 상태를 알렸다. 설치 링크가 실제로 활성화되면 전달하기로 했으며 아직 링크를 보내거나 주문을 완료 처리하지 않았다. 유료 앱이나 인앱 구매를 배포할 때 필요한 한국 개발자 정보는 별도로 확인해야 한다. 근거: 2026-11-20 크몽 대화와 위 Google 안내. [다음 단계](README.md#현재-카드)

## 2.3.6 (19): 2026-11-25 제출, 심사 대기

홍의 「배포하고 1.2.3.4.5 를하자」 가운데 앱 반영 요청이다. 제출 전 조회에서 2.3.5(18)는 판매 중(`READY_FOR_SALE`)이었다. 19:10 KST에 심사 제출했고, 조회로 2.3.6 `WAITING_FOR_REVIEW`, 빌드 19 연결(`VALID`), 승인 후 자동 출시, 한국어와 영어 출시 노트를 확인했다. 근거: ASC API `appStoreVersions`, `reviewSubmissions` 응답, Claude 대화 2026-11-25. [작업 기록](%EC%98%88%EC%83%81%20%EB%AA%A8%EC%9D%98%EA%B3%A0%EC%82%AC%20v2%EC%99%80%20PDF%202026-11-25.md)

- 내용: 81회 심화 예상 5회 v2, 80회 기본 예상 5회 v2, 요약 노트 과전법 오류 수정. 앱 소스는 빌드 18 이후 리뷰 요청 시점을 기록하는 한 줄(`noteGoodMoment`, Android 시험판에도 들어간 코드)만 바뀐 것을 빌드 18 IPA의 번들과 문자열 비교로 확인했다.
- 버전: 앱과 위젯 2.3.6(19), `src/Settings.tsx`와 Fastfile 2.3.6, 빌드 19.
- 검증: IPA 안의 버전과 데이터 파일(81회 2회, 기본 3회, 노트)이 `web/public/data`와 같은지 해시로 대조했다. 스크린샷은 건드리지 않았다(`skip_screenshots`).
- 진행: 에이전트의 `fastlane ios release`는 auto 모드 분류기가 「Destructive or Unwanted Actions」로 막았다. 로컬 `fastlane ios archive`만 에이전트가 하고, 업로드와 제출은 홍이 `!`로 실행했다.
- 지뢰: `upload_ipa` 바로 뒤에 이어 돌린 `submit`은 빌드가 ASC 목록에 아직 없어 빌드 연결과 제출 없이 끝났다(18:59 업로드, 빌드 19가 `VALID`로 보인 것은 19:02). 출력이 잘려 에러 문구는 보지 못했다. `VALID`가 된 뒤 `submit`만 다시 돌려 제출됐다. 11-16에는 같은 순서가 3분 만에 통과했으므로 애플 처리 시간에 따라 갈린다. 다음부터는 `asc get "/v1/builds?filter[app]=<id>&filter[version]=<빌드>"`로 `VALID`를 확인한 뒤 `submit`을 돌린다.
- Android: versionCode 20(2.3.6) 비공개 테스트 빌드를 준비했다. 서명은 홍이 `tools/android-sign-test.sh`로 한다.

## 2.4.0 (20): 2026-12-04 제출, 심사 대기

홍이 차별점 업데이트를 요청했고 「지금 제출」과 개인정보처리방침 개정안 게시를 승인했다. 오후에 아카이브와 업로드를 마쳤고(빌드 20 `VALID`), 홍이 App Privacy와 Notion 방침을 고쳤다고 알린 뒤 20:08 KST에 심사 제출했다. 조회로 2.4.0 `WAITING_FOR_REVIEW`, 빌드 20 연결(`VALID`), 승인 뒤 자동 출시를 확인했다. 근거: ASC API `builds`와 `appStoreVersions` 조회, fastlane 로그, Claude 대화 2026-12-04. [작업 기록](%ED%9A%8C%EB%8F%85%EA%B3%BC%2081%ED%9A%8C%202026-12-04.md)

- 내용: 회독(결과 화면의 n회독 시작과 회독 기록, 오답노트 또 틀린 문제), 제81회 심화 50문항, 무료 해설 회차 81회, 익명 사용 집계 첫 출시(`pass_start` 추가).
- 버전: 앱과 위젯 2.4.0(20), `src/Settings.tsx`와 Fastfile 2.4.0, 빌드 20. Android 2.4.0(22)은 미서명 AAB 검증까지 했다.
- 스크린샷: 7장으로 바꿨다(02가 회독 컷). 이번만 `deliver_all`을 `skip_screenshots: false`와 `overwrite_screenshots: true`로 두었다. 제출 때 옛 6장(세트 4개)을 지우고 새 7장을 올렸고 「Successfully uploaded all screenshots」는 한 번만 찍혔다. 제출 직후 `asc screenshots`로 한국어와 영어의 iPhone, iPad 네 세트가 모두 7장(01~07, i01~i07)이고 중복이 없음을 확인한 뒤 `skip_screenshots: true`로 되돌렸다. 스크린샷을 바꾸는 릴리스에서만 다시 켠다.
- 지뢰: `fastlane ios upload_ipa`가 실패로 끝났는데 altool 출력은 `UPLOAD SUCCEEDED with no errors`였다. Xcode 27.2 altool이 `Failed to create URL for 'CDUploaderStateInfoResumeFilePath'` ERROR 줄을 남기고, fastlane 2.237이 그 줄을 실패로 본다. 2분 뒤 빌드가 `VALID`였다. 다시 올리지 않는다. [fastlane 로컬 실행 환경](../../../%EC%9E%91%EC%97%85%EB%85%B8%ED%8A%B8/%EB%8F%84%EA%B5%AC/fastlane%20%EB%A1%9C%EC%BB%AC%20%EC%8B%A4%ED%96%89%20%ED%99%98%EA%B2%BD.md)
- 개인정보: App Privacy(사용 데이터 > 제품 상호작용, 구매 > 구매 내역, 목적 분석, 사용자와 연결 안 됨, 추적 안 함)와 Notion 개인정보처리방침(개정안 `store/개인정보처리방침_2.4.0_개정안.md`)은 Aside 브라우저에 로그인이 없어 홍이 직접 했다. App Privacy는 공개 API로 확인할 수 없다. Notion은 제출 직후에도 등록 주소의 공개 내용이 8월 30일 판이었다(Notion 공개 API `loadPageChunk`, 가장 늦은 블록 수정 08-30 00:31 KST). 홍 지시(「일단 제출해」)로 그대로 제출했고 다시 확인한다. [남은 것](%ED%9A%8C%EB%8F%85%EA%B3%BC%2081%ED%9A%8C%202026-12-04.md#남은-것)
- 제출: `web/scripts/release-2.4.0.sh`(이미 올린 빌드는 건너뛰고 `VALID`를 확인한 뒤 `fastlane ios submit`, 끝나면 상태와 세트별 스크린샷 장수 출력). 2.3.6 때와 달리 auto 모드 분류기에 막히지 않아 에이전트가 직접 돌렸다. 업로드 건너뜀부터 제출까지 약 1분 30초.

## 2.4.1 (21): 2026-12-08 제출, 심사 대기

홍이 실사용 피드백을 전하고 「배포해」로 제출을 승인했다. 13:26 KST에 심사 제출했고 조회로 2.4.1 `WAITING_FOR_REVIEW`, 빌드 21 연결(`VALID`), 승인 뒤 자동 출시를 확인했다. 이때 2.4.0은 `READY_FOR_SALE`이었다. 근거: ASC API `appStoreVersions`와 `builds` 조회, fastlane 로그, Claude 대화 2026-12-08.

- 내용: 풀이와 모의고사 화면의 문항 바로 가기(위치 `n/N`을 누르면 번호판), 홈 D-day 복귀와 내 시험 고르기(`hangeom:my-exam`, 위젯과 알림도 따라감, 기본은 83, 84회만), 2027년 82~86회 일정, 홈 제목과 설정 캡슐 분리, 문항 전환의 3D 기울임 제거, 모의고사 합격 기준 표시와 예상 모의고사 한 줄 통합(안 푼 세트부터, 결과에서 다시 풀기와 새 문제), 「AI 예상 모의고사」를 「예상 모의고사」로 개명.
- 결정: 잠금 범위(해설, 요약 노트, 예상 모의고사)는 그대로 둔다(홍). 문항별 정답률은 데이터가 없어 넣지 않는다(국편 미공개, 집계에 문항 번호를 보내지 않는 규칙).
- 2027년 일정은 비공식 두 곳(braindetox, foxcg)이 일치해 넣었다. 국편 시험 일정 페이지에는 아직 2026년만 있었다.
- 버전: 2.4.1(21), `src/Settings.tsx`와 Fastfile 2.4.1, 기본 빌드 번호 21. 스크린샷은 바꾸지 않았다(세트마다 기존 장수 유지).
- 지뢰: 2.4.0과 같은 altool `CDUploaderStateInfoResumeFilePath` ERROR로 `release`가 실패 판정됐다. 다시 올리지 않고 빌드 21 `VALID`(약 2분)를 확인한 뒤 `fastlane ios submit`만 돌려 제출했다. 이제 `release`는 이 지점에서 항상 멈춘다고 보고 업로드 뒤 `VALID` 확인과 `submit`을 기본 순서로 삼는다.
- `web/`은 git 저장소가 아니라 변경 전 코드는 세션 임시 폴더에만 백업했다.

## Google Play 프로덕션 준비 2026-12-08

Play Console에서 본 상태다. Alpha 트랙에는 시험판 2.3.7(21)이 11월 28일 게시돼 2.3.6(19)을 대체했고, 테스터는 도플리 44명, 국가는 대한민국이다. 12월 7일(월) 17:35 KST에 프로덕션 액세스를 신청해 검토 중이다. 콘솔 안내로는 보통 7일 이내이고 결과는 계정 소유자 메일로 온다. 프로덕션 트랙은 비활성이다. 21번 게시와 이 신청은 위키에 기록이 없던 일이라 콘솔 화면으로만 확인했다. [앱 대시보드](https://play.google.com/console/u/1/developers/8659976242606546267/app/4972810417107330608/app-dashboard)

홍의 「너가 해줘」에 따라 승인 전에 할 수 있는 준비를 마쳤다. 근거: Play Console의 일회성 제품, 수익 창출 설정, 스토어 등록정보, 데이터 보안, 라이선스 테스트, 연결된 개발자 계정 화면과 Claude 대화, 2026-12-08. 지뢰는 [작업노트](../../../%EC%9E%91%EC%97%85%EB%85%B8%ED%8A%B8/AppStore/Google%20Play%20%EA%B0%9C%EB%B0%9C%EC%9E%90%20%EA%B3%84%EC%A0%95.md#2026-12-08-일회성-상품-등록과-출시-전-설정).

- 일회성 상품 `com.hong.hangeom.full`을 만들고 활성화했다. 이름 「해설, 요약 노트, 예상 모의고사 잠금해제」, 구매 옵션 `unlock`(구입, 이전 버전과 호환), 174개 지역, 한국 6,600원, 미국 4.99달러. 앱의 `HangeomStorePlugin`은 구매 옵션 목록의 첫 항목을 쓰므로 이 구성과 맞는다.
- Play 결제 공개키를 프로젝트 `store/google-play/play-billing-public-key.txt`에 저장했고(2048비트 RSA로 해석 확인), 정식 서명 스크립트 `tools/android-sign-release.sh`를 만들었다. `android-release.sh signed`를 부르며 키 비밀번호는 홍이 입력한다.
- 스토어 등록정보는 iOS 2.4.0 설명을 기준으로 Android 문장(기기를 바꾸면 기록이 옮겨지지 않음, Google Play 계정으로 구매 복원)을 넣은 정식 문구를 초안으로만 저장했다. 게시 중인 것은 시험판 설명이다.
- 데이터 보안은 앱 활동 > 앱 상호작용, 금융 정보 > 구매 내역(수집, 공유 안 함, 필수, 애널리틱스, 전송 중 암호화, 계정 없음)으로 초안만 저장했다. iOS App Privacy와 같은 범위다. 게시 중인 신고는 「수집 없음」이며 시험판은 집계가 꺼져 있어 맞다.
- 라이선스 테스터로 홍의 Google 계정 두 개를 담은 「홍 결제 시험」 목록을 지정했다.
- 15% 서비스 수수료: 계정 그룹 hon9를 hon9 하나로 만들고(DevMean은 팀 계정이라 넣지 않음, 홍 결정) 약관을 수락해 등록했다.
- 남은 것: Notion 개인정보처리방침이 여전히 8월 30일 판이다(수집 없음, 유료 다운로드). Aside 브라우저에 그 Notion 작업공간 로그인이 없고 Notion 연결도 페이지에 접근하지 못해 홍이 개정안으로 바꾼다. 그다음 홍의 정식 서명, 내부 테스트 결제 확인, 승인 뒤 초안 확정과 프로덕션 제출(직전 홍 확인) 순서다. 지금 코드에는 12월 8일 새벽의 앱 피드백 반영분(문항 바로 가기, D-Day 선택, 모의고사 화면)이 들어 있어 Android 첫 정식 빌드에 함께 들어간다.

## Google Play 2.4.1 (22): 2026-12-09 정식 출시 제출

12월 9일 00:55 확인 때 프로덕션 액세스가 승인돼 있었다(12월 7일 17:35 신청, 하루 반 이내). 홍의 「정식 버전으로 올려줘」, 「대한민국만으로 해줘」, 「한능검 정복으로 해줘」에 따라 01:19 KST쯤 게시 개요의 변경 6개를 검토에 보냈고, 빠른 검사(최대 14분)를 통과해 01:35에 「변경사항을 검토 중입니다」였다. 관리형 게시가 꺼져 있어 승인되면 바로 공개된다. 근거: Play Console 대시보드, 프로덕션 트랙, 게시 개요, Gradle 데몬 기록, Claude 대화 2026-12-09. [출시 흐름과 지뢰](../../../%EC%9E%91%EC%97%85%EB%85%B8%ED%8A%B8/AppStore/Google%20Play%20%EA%B0%9C%EB%B0%9C%EC%9E%90%20%EA%B3%84%EC%A0%95.md#2026-12-09-프로덕션-액세스-승인과-첫-정식-버전-제출)

- 보낸 것: 프로덕션 22 (2.4.1) 전체 출시, 국가 대한민국, 앱 이름 「한능검 기출」에서 「한능검 정복」으로, 간단한 설명과 전체 설명(정식 판매 문구), 데이터 보안(앱 상호작용, 구매 내역 수집). 출시 노트는 프로젝트 `store/google-play/ko-KR/release_notes_2.4.1.txt`.
- 버전: iOS가 12월 8일 2.4.1(21)로 올라가 Android도 `versionName "2.4.1"`, `versionCode 22`로 맞췄다. 같은 코드다. 서명 전에 `tools/android-release.sh unsigned`로 전체 빌드를 먼저 통과시켰고, 서명본에서 `jar verified.`, 매니페스트 2.4.1, dex 안의 Play 공개키를 확인했다. Play가 업로드를 받아 업로드 키도 맞았다. 미리보기 경고는 가독화 파일 없음 하나였다.
- 지뢰: 12월 8일 03:27 첫 서명 시도는 기억으로 넣은 키 별칭이 틀려 `signReleaseBundle`에서 `No key with alias ... found in keystore`로 실패했다. 서명 스크립트가 저장소 비밀번호로 `keytool -list`를 돌려 별칭을 스스로 찾게 고친 뒤 홍이 다시 돌려 01:13에 서명본이 나왔다.
- 업로드: Aside는 세션 폴더 밖 파일을 올리지 못해, REPL을 백그라운드로 띄우고 새 세션 폴더에 AAB를 복사하는 방식으로 올렸다(업로드와 처리 37초). [방법](../../../%EC%9E%91%EC%97%85%EB%85%B8%ED%8A%B8/%EB%8F%84%EA%B5%AC/Aside%20%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80%20%ED%8F%BC%20%EC%9E%90%EB%8F%99%20%EC%9E%85%EB%A0%A5.md#2026-12-09-34mb-aab-업로드와-팝업-로그인)
- 건너뛴 것: 내부 테스트 결제 확인은 홍이 바로 출시를 원해 공개 뒤로 미뤘다. 공개되면 「홍 결제 시험」 계정으로 구매와 복원을 확인한다(라이선스 테스터는 정식 버전에서도 시험 결제).
- 위험: Notion 개인정보처리방침이 제출 때도 8월 30일 판이었다. 데이터 보안 신고와 어긋나 반려될 수 있어 홍이 심사 중에 바꾼다. Aside로 Notion에 Google 로그인을 시도했지만 계정 선택 뒤 로그인이 끝나지 않았다.

## 2.4.2 (iOS 22, Android 23): 2026-12-12 강의 시작 시점

홍의 「강의 바로 보기가 처음부터 시작한다, 딱 보면 좋은 시점으로 바꿔줘」와 「이제 업데이트해, 안드로이드랑 앱스토어 둘 다」에 따라 두 스토어에 같은 날 냈다. iOS는 18:10 KST에 `WAITING_FOR_REVIEW`(빌드 22 연결, 스크린샷 언어별 14장 그대로, 승인 뒤 자동 출시), Android는 18:25쯤 게시 개요의 변경 1개(프로덕션 23 (2.4.2) 전체 출시)를 검토에 보냈다. 근거: `asc state`, Play Console 게시 개요의 「검토를 위해 변경사항 1개를 전송했습니다」, Claude 대화 2026-12-12.

- 바뀐 것: 강의 162편의 자동 자막을 읽어 영상과 주제의 짝 296개마다 설명이 시작되는 초를 찾아 `data/mapping.json`의 `start`에 넣었다(심화 84, 기본 106 주제). 앱은 재생 래퍼에 `t`를 넘기고 래퍼(`docs-site/player.html`)가 유튜브 `start`로 전달한다. 홍이 iPhone 실기기에서 재생을 확인했다.
- 남은 숙제: 영상이 그 주제를 다루지 않는 연결이 21건 나왔다(예: 「4·19 혁명」 영상이 1958년에서 끝남). 시점이 아니라 강의 연결을 바꿔야 한다. 이 항목들은 지금처럼 처음부터 재생된다.
- 지뢰 1: 실기기 확인용 빌드를 `VITE_EDITION=app` 없이 만들어 유튜브 오류 153이 났다. 웹 에디션은 직접 임베드라 capacitor 스킴에서 막힌다. 기기 빌드는 fastlane의 `web_build`와 같은 명령으로 만든다.
- 지뢰 2: `fastlane ios release`가 altool의 `CDUploaderStateInfoResumeFilePath` 로그 때문에 또 실패로 끝났다(2.4.0과 같음). 실제 업로드는 성공이라 빌드가 VALID가 되기를 기다렸다가 `fastlane ios submit`으로 이었다.
- 지뢰 3: Play Console에서 `setInputFiles`로 올린 뒤 「임시보관함에 저장」 전에 Aside 탭이 닫혀 번들이 임시 버전에서 빠졌다. 라이브러리에는 남아 있어 「라이브러리에서 추가」로 23을 붙였다. 업로드, 출시 노트, 저장을 한 스크립트에서 끝내야 한다.
- 지뢰 4: `tools/android-sign-release.sh`는 Claude Code의 `!`로 돌리면 비밀번호를 묻지 못하고 끝난다. 홍이 별도 터미널에서 실행한다.

## 2.5.0 (iOS 23, Android 24): 2026-12-13 리디자인과 스플래시

홍의 「시안도 적용해야지, 앱에 적용해」, 스플래시 「G로가자」, 스크린샷 「새로 찍어」, 제출 확인 「응 그렇게 해줘」에 따랐다. 홈, 문항, 결과, 온보딩을 Revolut 참고 시안 구조로 바꾸고, 첨성대와 별 스플래시(네이티브 정지 이미지와 같은 그림의 웹 오버레이)를 넣었다.

- iOS: 02:27 KST에 2.4.2 심사를 `asc cancel-review`로 취소(`DEVELOPER_REJECTED`)하고 같은 버전 레코드를 2.5.0으로 바꿔 냈다. 02:36 `WAITING_FOR_REVIEW`, 빌드 23 연결, 승인 뒤 자동 출시. 근거: `asc state`, `web/fastlane/submit-2.5.0.log`의 「Successfully submitted the app for review!」.
- 스크린샷: 네 세트(iPhone, iPad, 한국어, 영어)를 7장씩 새 화면으로 교체했다. `asc screenshots`로 세트마다 7장, 중복 없음을 확인했다. 이번에는 이중 업로드가 나지 않았다.
- 2.4.2는 iOS에서 출시되지 않았다. 강의 시작 시점 변경은 2.5.0에 같이 들어 있다.
- 업로드 lane은 이번에도 altool의 `CDUploaderStateInfoResumeFilePath` 오탐으로 실패 처리됐다. 3분 뒤 빌드 23이 `VALID`가 되어 `fastlane ios submit`으로 이어 냈다.
- Android: 홍이 `tools/android-sign-release.sh`로 서명한 번들 24 (2.5.0)을 Aside REPL로 올리고, 휴대전화 스크린샷 3장을 새 7장(1080x1920)으로 바꿔 03:10쯤 게시 개요의 변경 2개(프로덕션 24 (2.5.0) 전체 출시, 휴대전화 스크린샷 변경)를 검토에 보냈다. 근거: 게시 개요의 「검토 중인 변경사항」. 2.4.2(23)는 12월 12일 18:50에 이미 게시돼 있었다. 콘솔 조작 방법은 `store/google-play/README.md`에 적었다.
- 지뢰: Android 다크 스플래시 폴더를 `drawable-night-land-hdpi`로 만들면 `Invalid resource directory name`으로 리소스 병합이 실패한다. 한정자 순서는 방향 다음에 night다(`drawable-land-night-hdpi`). `web/scripts/splash.sh`에 반영했다.
- 검증: 시뮬레이터에서 Maestro `flow.yaml` 138단계, `pass.yaml`, `unlock.yaml` 통과. Android 기기와 실제 iPhone에서는 실행해 보지 않았다.
