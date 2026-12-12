---
title: "SwiftData 여러 컨텍스트와 다른 프로세스"
summary: "ModelContext를 여럿 쓰거나 확장이 같은 저장소에 쓸 때 앱이 꺼지고 값이 덮이는 이유와 처리"
type: study
area: Apple
audience: ai
status: active
created: 2026-12-12
updated: 2026-12-12
projects:
  - "탭탭"
---

# SwiftData 여러 컨텍스트와 다른 프로세스

## 핵심 정리

- **지운 모델의 속성을 읽으면 앱이 꺼진다.** 다른 `ModelContext`에서 지웠어도 같다. 화면 상태(TCA State, 배열)에 `@Model` 객체를 들고 있으면 다시 조회하기 전의 첫 렌더에서 죽는다. 화면을 바꿀 때는 들고 있던 객체를 먼저 비운다.
- **한 프로세스 안에서는 컨텍스트를 하나로 모은다.** SwiftUI의 `@Query`는 `mainContext`를 쓰므로 저장소 계층도 `container.mainContext`를 받게 하면 화면 사이에 값이 어긋나지 않는다.
- **`@Query`는 다른 프로세스의 변경을 일부만 새로 읽는다.** Safari 확장이 쓴 새 `HighlightItem`은 바로 보였지만, 이미 읽은 `HighlightItem`의 속성은 옛 값으로 남았다. 배열이나 JSON 속성을 통째로 다시 쓰면 확장이 쓴 값이 사라진다.
- **쓰기 직전에 새 컨텍스트로 저장된 값을 읽어 맞춘다.** `ModelContext(modelContext.container)`로 같은 id를 조회해 다른 속성만 옮긴 뒤 고친다. 사용자가 손대지 않은 입력란은 값이 다르다는 이유만으로 저장하지 않는다.
- 밖에서 바뀐 것은 `.NSPersistentStoreRemoteChange` 알림으로 안다. CloudKit 동기화 때 몰려 오므로 `throttle`을 건다.
- **시험**: 같은 파일 URL로 `ModelContainer`를 둘 만들면 다른 프로세스를 흉내 낼 수 있다. `cloudKitDatabase: .none`을 준다.

## 기록

### 2026-12-12: iPad에서 창을 좁히면 꺼지고 Safari 메모가 사라짐
- 맥락: 탭탭 1.3.0. 넓은 화면은 `mainContext`, 좁은 iPhone 화면은 `SwiftDataClient`의 `ModelContext(container)`를 썼다.
- 증상: 넓은 화면에서 카테고리, 글, 하이라이트를 지우고 폭 640pt 아래로 줄이면 `ArticleList.swift`의 `article.category?.categoryName`과 `SummaryView.swift`의 `groupedHighlights`에서 꺼졌다. 글 상세에서 메모를 더하면 저장소의 `["SAFARI-MEMO"]`가 `["SHELL-MEMO"]`로 덮였다.
- 수정(`e987807a`): iPad만 `SwiftDataClient(context: AppGroupContainer.shared.mainContext)`, `PadHomeView`가 화면 사이에 빈 화면을 한 번 두고 `.task`에서 `AppCoordinator.layoutChanged`를 보냄(쓰던 내용 저장, 경로와 홈 비우기), `SwiftDataLinkDetailPersistence.refresh(articleID:)`.
- 확인: 재현 시험을 고친 빌드에서 다시 돌려 꺼짐 0, 메모 둘 다 남음. 실제 CloudKit 동기화로는 확인하지 않았다.
