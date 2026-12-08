---
title: "Google Play 개발자 계정"
summary: "첫 Android 앱을 출시할 때 개인과 조직 계정의 인증 및 비공개 테스트 조건을 확인한 기록"
type: study
area: AppStore
audience: ai
status: active
created: 2026-08-26
updated: 2026-12-09
projects:
  - "한능검"
---

# Google Play 개발자 계정

## 2026-11-20 한국 개발자 계정 정보 확인

한능검 Android Alpha의 서명 번들과 테스터를 등록해도 게시 개요의 심사 제출 버튼이 비활성화됐다. 사전 확인 대화상자는 대한민국 개발자에게 추가 계정 정보를 요구했다. 계정 세부정보에는 사업자등록번호, 전자상거래 라이선스 번호와 발급기관 입력란이 비어 있었다. 개인 계정이어도 인앱 구매를 배포하면 이 정보가 요구된다는 [Google Play 국가별 개발자 계정 요구사항](https://support.google.com/googleplay/android-developer/answer/6223646?hl=en-CA-3)을 확인했다. 이번 시험판은 구매 UI를 건너뛰지만 번들 매니페스트에는 Billing 권한이 남아 있다. 확인되지 않은 라이선스 번호를 임의로 넣지 않는다. [실제 출시 초안](../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%ED%95%9C%EB%8A%A5%EA%B2%80/App%20Store%20%EC%8B%AC%EC%82%AC%20%EC%9D%B4%EB%A0%A5.md#google-play-비공개-테스트-계정-확인-2026-11-20)

같은 날 기존 사업자등록번호만 Play Console 계정에 저장하자 자동 사전 확인이 통과해 비공개 테스트 변경사항 14개를 Google 검토에 제출할 수 있었다. 신고번호와 발급기관은 입력하지 않았다. 따라서 위 문단의 세 값이 모두 당장 시험판 제출에 필요하다는 추정은 틀렸다. 유료 앱 또는 인앱 구매의 실제 배포 전 요구사항은 별도로 처리해야 한다. [제출 결과](../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%ED%95%9C%EB%8A%A5%EA%B2%80/App%20Store%20%EC%8B%AC%EC%82%AC%20%EC%9D%B4%EB%A0%A5.md#google-play-비공개-테스트-심사-제출-2026-11-20)

**Android 첫 출시의 병목은 코드가 아니라 계정 유형이다.** 개인 계정으로 만들면 신규 앱마다 **테스터 12명 × 14일 연속 비공개 테스트**를 통과해야 출시할 수 있고, 조직(사업자) 계정이면 면제된다. 그런데 조직 계정에는 **D-U-N-S 번호가 필수이고 발급에 최대 30일**이 걸린다 — **코드를 짜기 전에 신청해둬야 하는 유일한 항목**이다.

## 핵심 정리

| | 개인 계정 | 조직(사업자) 계정 |
|---|---|---|
| 12명 × 14일 비공개 테스트 | **필수** (2023-11-13 이후 생성 계정) | **면제** |
| D-U-N-S 번호 | 불필요 | **필수** |
| 준비 기간 | 즉시 | **최대 30일** (D-U-N-S 발급) |
| 개인사업자로 가능한가 | — | **가능** (법인 아니어도 됨) |

- **12명 × 14일은 숫자 채우기가 아니다.** 테스터가 "최근 14일 이상 지속적으로 참여하겠다고 선택한 상태"여야 하며, 설치 후 방치가 아니라 연속 참여로 판정된다. 실제로는 사람을 모으는 것 자체가 병목이 된다.
- **D-U-N-S는 무료다.** 국내 발급기관은 **NICE D&B**이고, **90일 이내 발급된 영문 사업자등록증명**이 필요하다(홈택스에서 별도 발급). 개인·법인 사업자 모두 발급 가능하다.
- **순서가 중요하다** — D-U-N-S 신청 → 조직 계정 등록 → 앱 개발. 반대로 하면 앱을 다 만들고 30일을 기다리거나, 테스터 12명을 구하러 다녀야 한다.

> [!CAUTION]
> **개인사업자는 이 번호를 Apple에 쓸 수 없다 (2026-08-26 정정)**
>
> 처음엔 *"한 번 받아두면 애플·구글 양쪽에 쓴다"*라고 적었는데 **틀렸다.** Apple 공식 문서는 개인사업자를 Organization에서 명시적으로 배제한다.
> > *"If your legal status is a sole proprietorship/single person business, **enroll as an individual**."*
> Organization으로 받는 형태는 **Corporation · Limited Partnership · LLC**뿐이고, **sole proprietorship · DBA · 상호명 · 지점은 불가**다. 그리고 Individual 등록에는 D-U-N-S가 **애초에 필요 없다.**
> **즉 개인사업자에게 D-U-N-S는 Google Play 전용 투자다.** Apple 쪽에서 회수되지 않는다.
> → [Apple — D-U-N-S 번호](https://developer.apple.com/help/account/membership/D-U-N-S) (2026-08-26 확인)

## 사업자가 있어도 D-U-N-S를 안 받는 이유

받을 수 있는데도 안 받는 사람이 많다. 이유가 다섯 개고, **대부분 합리적이다.**

1. **개인 계정으로도 출시가 된다.** D-U-N-S 없이 앱 등록·출시가 가능하고, 12명 × 14일만 한 번 통과하면 된다. *"D-U-N-S가 없으면 구글 플레이 등록 자체가 불가능"*은 널리 퍼진 오해다.
2. **조직 계정은 웹사이트를 요구한다.** 계정 생성 필수 정보에 **조직 웹사이트**가 들어 있고, 실무상 **도메인이 연결된 홈페이지**만 인정된다 — 블로그·SNS 채널은 안 된다. 앱만 만드는 1인 개발자에게는 이게 D-U-N-S보다 큰 벽이다.
3. **최대 30일이 걸린다.** 출시를 앞두고 알게 되면 못 기다린다.
4. **이름이 세 군데에서 정확히 일치해야 한다.** ① 개발자 계정의 사업자명 ② 사업자등록증의 사업자명 ③ D-U-N-S에 등록된 사업자명. 영문 표기가 조금만 달라도 검증에서 막히고, 고치려면 D&B 쪽 수정을 또 기다린다.
5. **Apple에서는 회수가 안 된다** (개인사업자 한정). 위 경고 참고 — 애플은 개인사업자를 Individual로만 받고 거기엔 D-U-N-S가 필요 없다. "양쪽에 쓴다"는 기대가 깨지면 동기의 절반이 사라진다.

> [!TIP]
> **그래서 언제 받을 가치가 있나**
>
> **① 도메인 있는 웹사이트가 이미 있거나 생길 예정이고 ② 앱을 한 번이 아니라 계속 낼 계획이면** 받는 게 낫다. 12명 × 14일은 **신규 앱마다** 반복되는 비용인데, D-U-N-S는 한 번이다.
> 반대로 앱 하나만 내고 말 거라면 개인 계정으로 12명을 모으는 쪽이 빠르다.

> [!TIP]
> **iOS만 해본 사람이 놓치는 지점**
>
> App Store는 개인이든 조직이든 심사 절차가 같아서 **"계정 유형이 출시 가능 여부를 가른다"는 감각이 없다.** Google Play는 다르다. 계정을 만드는 시점의 선택이 이후 모든 앱의 출시 조건을 결정한다. **개인→조직 전환은 공식 절차가 있다**(아래 2026-09-01 정정). 조직→개인은 불가.

## 기록

### 2026-08-26 — 웹 + 양대 스토어 출시를 검토하다 D-U-N-S 30일을 발견했다 (같은 날 일부 정정)

- 맥락: [한능검](../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%ED%95%9C%EB%8A%A5%EA%B2%80/README.md) 학습 앱을 웹으로 만들고 iOS·Android 양쪽에 내는 구조를 검토하면서, Android 출시 요건을 처음 확인했다. 홍은 iOS·macOS 출시 경험만 있고 **Google Play는 처음**이다.
- 배운 것:
  - **개인 계정이면 신규 앱마다 12명 × 14일 비공개 테스트가 필수다.** 2023-11-13 이후 생성된 개인 계정에 적용되며 2026년 기준 그대로다. 이건 심사가 아니라 **출시 자격 요건**이라 잘 만든다고 면제되지 않는다.
  - **조직 계정은 면제되고, 개인사업자로도 조직 계정을 만들 수 있다.** 법인일 필요가 없다.
  - **대신 조직 계정에는 D-U-N-S 번호가 필수이고 발급에 최대 30일이 걸린다.** 이게 실질적인 리드타임이다 — 무료지만 시간이 든다.
  - **결론: 계정 준비가 개발보다 먼저다.** 스토어 출시 의사가 조금이라도 있으면 D-U-N-S를 먼저 신청해두고 코드를 짠다. 병렬로 굴리면 비용이 0이고, 순차로 하면 한 달을 잃는다.
- 근거: [Play Console — 새로운 개인 개발자 계정의 앱 테스트 요구사항](https://support.google.com/googleplay/android-developer/answer/14151465?hl=ko) · [Play Console — 개발자 계정 유형 선택](https://support.google.com/googleplay/android-developer/answer/13634885?hl=ko) (둘 다 2026-08-26 확인)

### 2026-09-01 — DUNS 없이 조직 계정은 못 만들지만, 개인으로 결제하고 나중에 조직으로 전환할 수 있다 (08-26 기록 정정)

- 맥락: HSW — 홍이 DUNS를 08-27 신청(미발급)한 상태에서 **9월 4일까지 Play Console 등록비를 결제해야** 하는 상황. "조직 계정을 DUNS 없이 먼저 결제만 할 수 있나?"가 질문이었다.
- 배운 것:
  - **조직 계정은 DUNS 없이 생성 자체가 안 된다.** 공식 원문: *"You will not be able to create a developer account for an organization without one."* 결제 프로필을 조직으로 만드는 단계에서 DUNS 입력이 필수다.
  - **하지만 개인 계정으로 만든 뒤 조직으로 전환하는 공식 절차가 있다** — 08-26의 *"나중에 바꾸는 것은 간단하지 않다"*는 틀렸다. 절차: 계정 소유자가 ① **조직 웹사이트를 먼저 등록·검증**(이게 안 되면 전환 옵션이 안 열린다: *"Before changing your account type, you need to provide and verify your official organization website."*) → ② 새 **조직용 결제 프로필** 생성(DUNS 입력, 법적 이름·주소는 D&B 프로필과 일치) → ③ 검증 후 Play Console **About you → Link your payments profile to your developer account**. 전환 후 새 앱 제출은 **72시간 대기** 권고.
  - **역방향(조직→개인)은 불가** — *"we do not support changing an account from organization to individual."* 그래서 마감이 있으면 개인으로 먼저 결제하는 쪽이 안전하다.
  - **기존 결제 프로필에서는 국가·계정 유형·DUNS를 수정할 수 없다.** 새 프로필을 만들어 링크하는 방식이다.
  - **전환 시 쓸 Google 계정은 처음부터 사업 전용으로.** 전환은 "account owner"만 할 수 있고, 소유자 변경은 별도 절차다.
  - 미확인: 전환 후 **기존 개인 계정 시절의 12명×14일 요건이 풀리는지**는 문서에 명시가 없다. 첫 앱 만들기 전에 전환을 끝내는 게 안전.
- 근거: [Update developer identity details managed by a Google payments profile](https://support.google.com/googleplay/android-developer/answer/16260648?hl=en) · [Keeping your developer account information up to date](https://support.google.com/googleplay/android-developer/answer/13634888?hl=en) · [Required information to create a Play Console developer account](https://support.google.com/googleplay/android-developer/answer/13628312?hl=en) — 모두 2026-09-01 확인

### 2026-09-02 — 발급됐다는 DUNS가 다른 회사의 레코드였다 (미해결)

- 맥락: HSW — 08-27 NICE D&B에 신청한 DUNS가 09-02 "D&B 애플 고객 지원" 메일로 **963252083 발급 완료**로 통보됐다(사건번호 34798515). 그런데 통보서에 적힌 회사 정보가 홍의 사업자등록증과 **구 단위로** 달랐다.
- 대조:

  | | 통보된 DUNS 레코드 | 홍의 사업자등록증 |
  |---|---|---|
  | 회사명 | HSW 주식회사 | (개인사업자 상호) |
  | 법적 구조 | **주식회사** | **개인사업자** |
  | 주소 | 서울 **마포구** ○○로○길 (도로명이 깨진 채로 옴) | 서울 **관악구** ○○로○길 |

- 배운 것:
  - **D&B는 신청 내용으로 새 레코드를 만드는 대신 기존 레코드에 매칭할 수 있다.** 구·도로명·번지·법적 구조가 전부 다르면 표기 오류가 아니라 **다른 엔티티**다. 발급 통보를 받으면 번호를 어디에도 입력하기 전에 **회사명·법적 구조·주소 3개를 사업자등록증과 대조**한다.
  - **통보서의 한글 주소는 역번역이라 도로명이 깨져서 온다.** 적혀 온 도로명이 실존하지 않길래 한 글자씩 되짚으니 다른 구의 실존 도로명이었다 — 한글→영문 로마자→한글로 돌면서 깨진 것이다. 즉 그 레코드는 **실재하는 남의 주소**를 가리킨다. 주소가 이상하면 먼저 역번역을 되돌려보고, 그래도 내 주소가 아니면 그때 다른 레코드로 판정한다.
  - **개인사업자인데 법적 구조가 Corporation으로 잡히면 Play 조직 계정에서 막힌다.** 위 "이름이 세 군데에서 정확히 일치해야 한다" 항목의 실사례다 — 이름뿐 아니라 **법적 구조도 일치 대상**이다.
  - **D&B 통보 메일에 회신하면 반송된다.** 발신이 `noreply@dnb.com`이라 답장이 `554 5.2.2 mailbox full`로 튕겼다 — 사유가 "메일함 꽉 참"인 게 오히려 증거다. 아무도 안 비우는 수신 전용 주소라 꽉 찰 때까지 방치된 것이고, 재시도해도 읽히지 않는다. 같은 패턴으로 **`applecs@dnb.com`도 2019-01-10 폐쇄됐는데 아직 D&B 메일 본문에 실려 나온다** — D&B 메일에 적힌 주소는 접수구가 아니다.
  - **정식 접수구는 웹 폼과 국내 발급기관 둘이다.** ① [D&B Apple 지원 포털](https://support.dnb.com/?CUST=APPLEDEV) ② NICE D&B(국내 발급기관, 한국어). 메일 제목의 `[ ref:...:ref ]`는 Salesforce Email-to-Case 토큰이라, 폼에 넣을 때 **사건번호와 이 토큰을 제목에 유지**하면 같은 케이스에 붙는다.
  - **국내 발급기관은 오매칭을 못 고친다 — 본사 에스컬레이션이다.** NICE D&B에 전화하니 "여기서는 해결이 안 되고 본사에서 해야 한다"는 답이었다(2026-09-02). 국내 기관은 **접수 대행**이고 레코드 매칭·병합 권한은 D&B 본사에 있다. 그래서 국내 경로에서 시간을 쓰지 말고 처음부터 [Apple 지원 포털](https://support.dnb.com/?CUST=APPLEDEV)로 간다.
  - **"정정(update)"이 아니라 "오매칭 → 신규 발급"으로 접수해야 한다.** D&B는 기존 레코드 정보 갱신과 신규 발급이 별개 프로세스다. update로 접수되면 **남의 레코드를 고치려는 요청**이 되어 거부되거나 더 꼬인다. 신규 발급 요청에는 사업 실체를 뒷받침하는 **서류 2종**이 요구된다(D&B 표준 안내).
  - **Apple 트랙 케이스 폼의 실제 경로** (2026-09-02 브라우저로 확인): [support.dnb.com/?CUST=APPLEDEV](https://support.dnb.com/?CUST=APPLEDEV) → `Submit Case` → User Group **`Developer Program`** → 요청 사유 **`Create New DUNS`** / `Update or Correct DUNS` 중 택1 → 국가(`Korea, South`) → **D-U-N-S Search**(Full Legal Business Name · Address · City · State/Region · Postal Code → `Lookup by Name / Address`). **오매칭이 일어나는 지점이 이 Search 단계다** — 검색 결과에 남의 레코드가 뜨는데 그걸 고르면 그 레코드로 붙는다. 내 사업체가 아니면 고르지 말고 신규 생성으로 빠져야 한다.
  - **`Submit Case`는 로그인 없이 되지만 `Case Status Report`는 D&B SSO가 필요하다.** 이메일만으로 연락처는 인식되는데(`we have located your contact information`) SSO 계정은 별개라 `OneLogin Status: User Not Found`가 뜬다. 포털의 `Create D&B Single Sign-On` 버튼으로 만들면 **초기화 링크가 `noreply@dnb.com`에서 온다** — 그 주소는 **발신 전용**이라 오기는 오고 답장만 안 되는 것이다.
- 대응 → **신규 발급 케이스 접수 완료 (2026-09-02, Case #34814947)**. `Create New DUNS`로 넣고 Additional Details에 오매칭 경위·기존 Case #34798515·"마포구 레코드를 건드리지 말 것"·"상호가 아니라 사업자등록번호로 매칭할 것"을 명시, 영문 사업자등록증명 첨부. 안내된 처리 기간은 **7~14 영업일 → 2026-09-14 ~ 09-23**(미국 노동절 09-07 제외 기준). 회신은 접수 이메일로 온다. **번호 963252083은 어디에도 입력하지 않는다.**
  - **포털은 `?CUST=APPLEDEV` 없이는 죽은 링크로 빠진다.** 새로고침만 해도 쿼리가 떨어져 *"The link you have used is no longer supported"* 안내로 넘어가고, 그 상태에서는 메뉴를 눌러도 안내문만 나온다. **진입은 항상 `https://support.dnb.com/?CUST=APPLEDEV`.**
  - **`Case Status Report`는 SSO를 만들어도 열리지 않는다 (2026-09-02 실측, 앞 항목 정정).** 계정을 만들고 로그인까지 해도 화면은 계속 `Requires Sign-In via D&B Single Sign-On`이다. 다섯 경로를 시도했고 전부 같았다: 페이지의 `D&B Single Sign-On` 링크(**로그인 링크가 아니라 dnb.com 홍보 페이지로 튄다**) · `?CUST=APPLEDEV` 재진입 · 새 탭 진입 · OneLogin에서 앱 시작 · `service.dnb.com` 직접 진입. **원인: OneLogin 계정에 붙은 앱이 `Digital Service Center` 하나뿐이고 Apple 트랙 케이스 조회는 거기 없다.** 그 Digital Service Center도 `for U.S. Support`라 한국 계약은 대상이 아니다. → **케이스 진행 확인은 회신 메일과 전화뿐이다. 포털에서 시간 쓰지 말 것.**
  - **SSO 계정은 포털에서 버튼 하나로 만들어진다** (2026-09-02 생성). 성공 판정은 페이지의 `OneLogin Status`가 `User Not Found: <메일>` → `Email: <메일>`로 바뀌는 것이고, 안내 문구도 "create a" → "login with"로 바뀐다. 비밀번호 초기화 링크는 `noreply@dnb.com`에서 온다. **D&B에 등록한 이메일은 주 계정이 아닌 개발용 주소였다** — 초기화 메일도 케이스 회신도 전부 그쪽으로 가므로, 어느 주소로 접수했는지를 먼저 확인해야 한다.
  - **D&B 폼은 한글을 `?`로 저장한다.** 접수 확인 메일에 되돌아온 본문에서 `HSW 주식회사`가 `HSW ????`로, 한글 라벨도 `? ?? ??`로 깨져 있었다. **영문만 읽어도 뜻이 통하게 써야 한다** — 이번엔 `주식회사` 바로 뒤에 `a Corporation`을 붙여둬서 손실이 없었다. 고유명사를 한글로만 쓰면 그 정보는 사라진다.
- **2026-09-28 — #34814947은 통지 없이 `Closed`, 재접수 Case #34880382.** 회신 기한(09-23)이 지나도 메일이 없어 확인하니 두 케이스(#34798515·#34814947) 모두 `Closed`였고 결과 메일은 개발용 주소에도 **한 통도 오지 않았다**. 같은 내용으로 `Create New DUNS` 재접수 — Additional Details에 두 이전 케이스 번호·963252083 오매칭·"사업자등록번호로 매칭" 명시, 영문 사업자등록증명 재첨부. 처리 7~14 영업일 → **2026-10-07 ~ 10-16**.
  - **`Case Status Report`는 이제 열린다 (09-02 "열리지 않는다" 정정).** 포털에서 이메일만 넣으면 `we have located your contact information`과 함께 목록이 나온다. **기본 Range가 `All Open`이라 닫힌 케이스는 `0 Cases currently open`으로 숨는다** — Range를 `Last 90 Days`로 바꿔야 보인다. 표에는 Status만 있고 **발급 번호·반려 사유는 없다.**
  - **D&B에는 받는 이메일 주소가 없다.** Apple 도움말의 "email D&B" 링크 셋 모두 `support.dnb.com/?CUST=APPLEDEV` 폼이다. 문의·후속 확인도 `Submit Case`로 새 케이스를 연다.
  - 케이스가 닫혔는데 메일이 없으면 [Apple D-U-N-S 조회](https://developer.apple.com/enroll/duns-lookup/)로 새 번호가 생겼는지부터 본다.
  - **접수 확인 메일은 Additional Details 본문만 돌려준다** — Legal Business Name·Business Registration Number·Legal Structure·주소 같은 구조화 필드는 안 보여준다. 그 값이 제대로 들어갔는지는 SSO 계정을 만들어 `Case Status Report`로 봐야 한다.
  - 폼이 요구한 값 중 사고 방지에 직결된 둘: `Business Structure / Legal Structure`(드롭다운이 아니라 **자유 입력** — `Sole Proprietorship` 타이핑)와 **`Business Registration Number`**(한국 사업자등록번호 전용 필드가 있다). 이 둘이 동명 법인과 갈라주는 장치다. `CEO Title`은 개인사업자면 `Owner`.
  - 첨부 금지 목록이 명시돼 있다 — 운전면허·여권·주민번호·**통장 사본(Banking Statements)**. 보강 서류는 임대차계약서나 사업자명이 찍힌 공과금 고지서 쪽이다.
- 여파 없음: iOS는 Individual 등록이라 DUNS가 필요 없고, Play는 개인 계정으로 9/4 결제를 이미 마쳤다 — 조직 전환만 밀린다.

### 2026-10-26 결과 메일 부재 기록 정정


### 2026-12-08 일회성 상품 등록과 출시 전 설정

한능검 프로덕션 액세스 검토를 기다리며 콘솔에서 한 일이다. 근거: Play Console 각 화면, Aside REPL, 2026-12-08. [출시 준비 기록](../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%ED%95%9C%EB%8A%A5%EA%B2%80/App%20Store%20%EC%8B%AC%EC%82%AC%20%EC%9D%B4%EB%A0%A5.md#google-play-프로덕션-준비-2026-12-08)

- **가격 일괄 적용은 단수가격 규칙을 건다.** 일회성 제품 2단계의 「가격 설정 > 가격 일괄 수정 > 모든 행 선택 > 계속」에 KRW 6600을 넣자 한국이 6,500원, 미국 4.99달러, 일본 880엔이 됐다. 국가 검색으로 대한민국만 남기고 행에 마우스를 올리면 「이 가격 수정, 현재 KRW 6,500」 버튼이 생긴다. 팝업 입력(`aria-label="KRW"`)에 6600을 넣고 저장하면 정확히 6,600원이 된다.
- **상품은 2단계 끝에서야 생긴다.** 1단계에서 「다음」을 눌러도 목록에 없고 제품 ID도 쓰이지 않는다. 「임시보관함에 저장」이나 「활성화」에서 만들어지며, 첫 구매 옵션에는 「이전 버전과의 호환성」 표시가 붙는다. 상태가 「임시」인 구매 옵션은 상품 화면의 「활성화」로 켠다.
- **결제 공개키 위치**: 앱 > Play를 통한 수익 창출 > 수익 창출 설정 > 라이선스. 비밀 값이 아니다.
- **초안과 저장이 다르다.** 스토어 등록정보 편집과 데이터 보안의 「임시보관함에 저장」은 게시 개요에 올라가지 않는 초안이다. 데이터 보안 미리보기의 「저장」은 「게시 개요에 저장되고 검토를 위해 Google에 전송될 준비가 됩니다」라고 안내한다. 승인 전 준비는 초안으로 두고 정식 버전과 함께 보낸다.
- **데이터 보안 질문 순서**: 수집 여부 「예」를 고르면 전송 중 암호화, 계정 생성 방법(「앱에서 사용자가 계정을 만들도록 허용하지 않음」), 외부 계정 로그인, 데이터 삭제 요청(선택사항) 질문이 열린다. 유형별 질문은 수집 또는 공유, 임시 처리, 필수 여부, 목적이다.
- **라이선스 테스터**는 계정 관리 > Play 앱 설정 > 라이선스 테스트에서 이메일 목록을 고른다. 목록을 만들 때 「이메일 목록을 만드시겠습니까?」 확인 창의 「만들기」, 저장할 때 「모든 앱에 영향」 확인 창의 「저장」을 눌러야 남는다. 이메일 입력칸은 쉼표 뒤 공백을 지운다.
- **15% 서비스 수수료 등록 경로**: 계정 관리 > 개발자 계정 > 연결된 개발자 계정 > 계정 그룹 만들기(이름 기본값은 개발자 이름) > 관리 > 계정 그룹 관리(법인 소유 다른 계정, 유사 브랜드 계정 두 질문) > 검토 및 등록 > 약관 확인 및 보기 > 수락 및 등록. 등록하지 않으면 첫 100만 달러에도 30%가 적용된다.

### 2026-12-09 프로덕션 액세스 승인과 첫 정식 버전 제출

근거: Play Console 대시보드, 프로덕션 트랙, 게시 개요, Gradle 데몬 기록, 2026-12-09. [제출 기록](../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%ED%95%9C%EB%8A%A5%EA%B2%80/App%20Store%20%EC%8B%AC%EC%82%AC%20%EC%9D%B4%EB%A0%A5.md#google-play-241-22-2026-12-09-정식-출시-제출)

- **승인은 하루 반 안에 났다.** 12월 7일 17:35에 신청했고 12월 8일 02:40에는 검토 중, 12월 9일 00:55에는 대시보드에 「축하합니다. 앱에 Google Play 프로덕션 액세스 권한이 부여되었습니다」가 떠 있었다. 콘솔 안내의 「보통 7일 이내」보다 빨랐다. 승인되면 공개 테스트도 열린다.
- **출시 국가는 트랙마다 따로다.** 프로덕션 > 국가/지역 탭 > 국가/지역 추가에서 검색칸으로 대한민국만 남겨 체크하고 저장한다. 비공개 테스트에 넣은 국가가 따라오지 않는다. 저장하면 게시 개요에 「1개 국가/지역 추가」가 쌓인다.
- **새 버전 흐름**: 프로덕션 > 새 버전 만들기 > App Bundle 업로드(입력 `accept=".aab"`) > 처리가 끝나면 출시명이 「22 (2.4.1)」로 채워진다 > 출시 노트 칸은 `<ko-KR>` 태그 틀이 들어 있어 태그 안에 쓴다 > 다음 > 오류, 경고 확인 > 저장. 경고는 「가독화 파일이 없습니다」 하나였고(R8 미사용) 제출을 막지 않는다. 업로드 키가 다르면 업로드 단계에서 거부되므로 업로드 성공이 곧 키 확인이다.
- **게시 개요에서 한 번에 보낸다.** 버전, 국가, 스토어 등록정보, 데이터 보안이 「검토를 위해 변경사항 N개 제출」로 묶이고, 확인 창 「검토를 위해 변경사항 전송」 뒤 「빠른 검사」(최대 14분)가 끝나면 자동으로 검토에 넘어간다. 관리형 게시가 꺼져 있으면 승인 즉시 공개된다.
- **서명 실패 원인은 별칭이었다.** `signReleaseBundle`이 `Failed to read key <입력한 별칭> from store ...: No key with alias '<입력한 별칭>' found in keystore`로 멈췄다. 몇 주 전에 만든 키의 별칭은 기억으로 넣으면 틀리기 쉽다. 서명 스크립트가 `keytool -J-Duser.language=en -list -storepass:env`로 `PrivateKeyEntry` 별칭을 찾게 하면 비밀번호 하나만 넣으면 된다.

## 참고 자료

- [Play Console — 개발자 계정 유형 선택](https://support.google.com/googleplay/android-developer/answer/13634885?hl=ko) — 2026-08-26 확인
- [Play Console — 새로운 개인 개발자 계정의 앱 테스트 요구사항](https://support.google.com/googleplay/android-developer/answer/14151465?hl=ko) — 2026-08-26 확인
- [Play Console — 개발자 계정 생성에 필요한 정보](https://support.google.com/googleplay/android-developer/answer/13628312?hl=ko) — 2026-08-26 확인
- [Apple — D-U-N-S 번호](https://developer.apple.com/help/account/membership/D-U-N-S) — 개인사업자의 Organization 등록 불가 근거, 2026-08-26 확인
- [NICE D&B — 던스번호 발급](https://global.nicednb.com/servOtsInfo.do) — 국내 유일 발급기관, 2026-08-26 확인
- [Play Console — Update developer identity details managed by a Google payments profile](https://support.google.com/googleplay/android-developer/answer/16260648?hl=en) — 개인→조직 전환 절차(웹사이트 검증 → 조직 결제 프로필 → 링크), 조직→개인 불가, 2026-09-01 확인
- [Play Console — Keeping your developer account information up to date](https://support.google.com/googleplay/android-developer/answer/13634888?hl=en) — 결제 프로필의 국가·계정 유형·DUNS는 수정 불가, 새 프로필 생성 후 링크, 2026-09-01 확인
