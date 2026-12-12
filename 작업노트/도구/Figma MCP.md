---
title: "Figma MCP"
summary: "use_figma와 get_design_context로 노드, 화면 구조, 컴포넌트를 읽고 수정한 기록"
type: study
area: 도구
audience: ai
status: active
created: 2026-09-04
updated: 2026-12-12
projects:
  - "보험찾개냥"
  - "약국맵"
---

# Figma MCP

`use_figma`(Plugin API JS 실행)·`get_design_context`·`get_metadata`를 쓰며 알게 된 것.

## 핵심 정리

- **`use_figma` 스크립트는 전체가 한 트랜잭션이다.** 중간에 예외가 나면 그 앞의 mutation까지 전부 롤백된다 — "앞부분은 적용됐겠지"로 이어 쓰면 안 되고, 에러 뒤에는 캔버스를 읽어 확인한다. 실측: 프레임 이동·복제·appendChild 20여 개를 한 뒤 마지막 줄 `query()`가 던졌더니 아무것도 남지 않았다.
- **`node.query()` 셀렉터 값에 `/`가 들어가면 파서 에러**(`Invalid selector: unexpected character '/'`). `icon/chevron-right`처럼 슬래시 이름이 흔한 아이콘 컴포넌트는 `page.findAllWithCriteria({ types: ['INSTANCE'] })`로 인스턴스를 찾아 `mainComponent.id`를 쓴다.
- `get_metadata`는 프레임이 있는 페이지를 **자동으로 못 찾는다** — 페이지 목록(`nodeId` 없이)이 첫 페이지만 돌려주는 경우가 있었다. `use_figma`로 `figma.root.children`을 읽고 `getNodeByIdAsync(id)`의 부모를 따라 올라가면 확실하다.
- 오버레이(시트·다이얼로그) 화면은 **기존 오버레이 화면의 `LOCAL/Scrim`·시트 프레임을 `clone()`해 새 프레임에 `appendChild`**하는 게 가장 싸다 — 토큰 바인딩(scrim 변수·radius·fill)이 따라온다. auto-layout 부모에 넣은 뒤 `layoutPositioning = 'ABSOLUTE'` + `constraints`로 앵커.

- **컴포넌트 상태(hover/disabled)의 실제 색은 `get_variable_defs`로 안 나온다.** 그 도구는 프레임이 쓰는 토큰 목록만 주고 "어느 변형에 어느 토큰"인지는 빠진다. `get_screenshot`으로 PNG를 받아 각 스와치를 픽셀 샘플링하면 변형별 값이 바로 갈린다(탭탭 Btn 컴포넌트셋 실측: primary `#6251FB→#5345D5`, gray `n30→n40`, white `n10→n30`, 채워진 danger는 변화 없음). 스와치 좌표는 `get_metadata`의 심볼 x/y/width/height에서 계산하되 **프레임 원점을 빼야** 이미지 좌표가 된다.
- `get_screenshot`은 이미지 대신 **짧은 수명의 URL**을 준다 — `curl -L -o`로 받아 두고 로컬에서 샘플링하는 편이 컨텍스트도 아끼고 재확인도 쉽다.
- **플러그인 환경의 폰트 목록은 파일이 쓰는 폰트와 다르다.** 시안 전체가 Pretendard인데 `loadFontAsync({family:"Pretendard"})`가 `The font family "Pretendard" does not exist`로 죽었다(에러 본문이 대안 폰트를 같이 알려준다). Figma 렌더러/로컬에는 있어도 `use_figma` 샌드박스에는 없을 수 있다 — **새로 만드는 텍스트는 `listAvailableFontsAsync()`로 실재를 확인한 계열로 짜고**(한글은 `Noto Sans KR`: Black/Bold/DemiLight/Light/Medium/Regular/Thin, SemiBold 없음), 나중에 사람이 select-all로 원래 폰트로 바꾸게 둔다. **기존 노드를 `clone()`해도 `characters`를 고치려면 그 폰트를 로드해야 하므로 우회가 안 된다.**
- **대시 테두리 속성명은 `dashPattern`이다.** `strokeDashPattern`은 `no such property 'strokeDashPattern' on FRAME node`로 죽는다.
- **`layoutPositioning = 'ABSOLUTE'`는 부모가 auto-layout일 때만 된다** — 일반 프레임에 넣고 설정하면 `Can only set layoutPositioning = ABSOLUTE if the parent node has layoutMode !== NONE`. 일반 프레임 자식은 그냥 `x`/`y`를 쓴다.
- **`get_screenshot`은 프레임 크기가 아니라 그림자까지 포함한 크기를 준다.** 응답의 `original_width/height`가 프레임보다 큰 만큼이 좌우·상하 대칭 패딩이다(예: 374px 프레임 → 430px). 다른 배경에 합성할 때 **`(original - frame)/2`를 빼야** 좌표가 맞는다. `contentsOnly: true`로 떠도 패딩은 남는다.
- **`upload_assets`는 2단계다.** `count`·`nodeIds`로 업로드 URL을 받고 → 그 URL에 `curl -F "file=@...;filename=...;type=image/png"`로 POST하면 그 노드의 이미지 fill로 바로 꽂힌다(응답에 `placedOnNodeId`). 같은 노드에 다시 올리면 fill이 교체되므로 **배경 이미지를 갈아끼우는 데 쓸 수 있다** — 위에 얹은 레이어는 그대로 남는다.
- **`node.query()`의 속성값에 공백이 있으면 안 잡힌다.** `query('FRAME[name=3D slots]')`가 `null`을 돌려줘 `children.find(c => c.name === '...')`로 바꿔야 했다.

## Aside REPL로 Plugin API를 돌릴 때

2026-12-12에 Figma MCP 대신 Aside REPL로 Figma 웹 편집기를 열고 `page.evaluate` 안에서 Plugin API를 돌려 가로 1920×1080 문서 16쪽을 만들며 확인한 것이다. 같은 Plugin API라 위 핵심 정리도 그대로 적용된다.

- **한글 문단은 Figma가 글자 단위로 끊는다.** 고정 너비 텍스트에 한글을 넣으면 「했습니」와 「다.」 사이처럼 낱말 중간에서 줄이 바뀐다. 낱말 단위로 끊는 설정은 찾지 못했다. 그래서 숨긴 측정용 텍스트 노드(`textAutoResize = 'WIDTH_AND_HEIGHT'`)에 같은 글꼴과 크기로 후보 줄을 넣어 `width`를 재고, 넘치기 직전 낱말 경계에 `\n`을 넣은 문자열을 `characters`로 줬다. 굵은 구간이 있으면 측정 노드에도 `setRangeFontName`을 똑같이 걸어야 너비가 맞는다. 마지막 줄에 낱말 하나만 남으면 앞줄에서 한 낱말을 내려 준다.
- **손으로 넣은 줄바꿈은 너비를 미리 알아야 한다.** 카드를 `layoutSizingHorizontal = 'FILL'`로 두고 그 안의 글을 재면 만들 당시의 좁은 너비로 계산돼 줄이 일찍 끊겼다. 카드 너비를 숫자로 계산해 고정으로 주니 맞았다. 글을 고치면 줄바꿈도 다시 계산해야 하므로 이 사실을 사람에게 알린다.
- **`createImage` 직후 `exportAsync`를 부르면 이미지 자리가 흰색으로 찍힌다.** 다시 열어 보면 저장된 fill은 정상이고 내보낸 그림만 비어 있었다. `image.getSizeAsync()`를 모두 기다린 뒤 0.9초 쉬고 내보내니 정상으로 나왔다. 해석: 디코딩이 끝나기 전에 내보내기가 돈 것으로 보인다.
- **REPL 한 번은 120초까지다.** 프레임을 만들고 1280폭 JPG로 내보내는 일은 저장 대기 8초를 넣으면 한 번에 3~5쪽이 한계였다. 쪽마다 스크립트를 나누고, 공통 도우미 파일과 합쳐 실행하는 작은 실행기를 두면 한 쪽만 다시 만들기 쉽다.
- **다시 만들 때 프레임 id가 바뀐다.** 같은 이름의 옛 프레임을 지우고 새로 만드는 방식이라서다. 문서에는 쪽별 링크 대신 섹션 링크를 적는다.
- **마지막 확인은 파일을 다시 열어서 한다.** 새 스크립트로 프레임 수, 그라데이션 fill이 있는 노드 수, `hasMissingFont`, 프레임 밖으로 나간 텍스트(`absoluteBoundingBox` 비교), 쓰면 안 되는 기호를 한 번에 세고, 쪽마다 640폭으로 내보내 한 장에 모아 본다.
- 근거: 2026-12-12 Claude Code 세션의 실행 결과와 내보낸 그림.

## 기록

### 2026-09-04 — 07a-1 위임 동의 시트 신설·07b 동의 제거 (보험찾개냥 SSH-457)

- 07a 프레임 복제 → 852 고정(Body `FILL`), 04a의 `LOCAL/Scrim`·`LOCAL/Source Sheet` 복제 → 시트 내용을 제목·묶음 행·동의 3행·`App / Button`으로 교체. 텍스트는 `setTextStyleIdAsync` + `setBoundVariableForPaint`, 간격은 `setBoundVariable('paddingTop', …)`. 레포 `figma-design` 스킬의 토큰 감사 스크립트로 `unbound: 0` 확인.
- 첫 시도가 `query('INSTANCE[name=icon/chevron-right]')`에서 죽어 전체 롤백 — 읽기 스크립트로 확인 후 재실행.

### 2026-09-16 — 약국맵 v2 섹션을 Figma에 새로 만들며 (약국맵)

- 맥락: [약국맵](../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%EC%95%BD%EA%B5%AD%EB%A7%B5/README.md) 시안을 카카오맵 대응으로 보완. **기존 섹션을 고치지 않고 아래에 v2 섹션을 새로 만들어** 비교하고 버릴 수 있게 했다(`figma.createSection()` → `x/y` + `resizeWithoutConstraints`).
- 배운 것:
  - 위 「핵심 정리」의 6개 — 특히 **Pretendard 부재**와 **`dashPattern`**, **`get_screenshot`의 그림자 패딩**에서 시간을 썼다.
  - **판정판은 이미지로 굽지 말고 Figma 안에서 조립하는 게 낫다.** 배경만 `upload_assets`로 꽂고 패널·핀은 기존 노드를 `clone()`해 절대 좌표로 얹으면, 핀을 끌어 옮겨가며 볼 수 있고 배경 교체도 fill 재업로드 한 번이다. PIL로 합성한 첫 버전은 배경을 바꿀 때마다 전부 다시 구워야 했다.
  - **v1 좌표를 그대로 재사용하면 before/after가 정직해진다** — `get_metadata`가 주는 프레임 x/y/w/h를 그대로 써서 같은 자리에 v1 패널과 v2 핀을 각각 얹었다.
- 근거: Figma `MyCryptoDiary` 섹션 「약국맵 v2 — 카카오맵 대응 · 3D 아이콘」(`464:467`) / 실패 로그: `Pretendard does not exist`, `no such property 'strokeDashPattern'`, `Can only set layoutPositioning = ABSOLUTE …`

### 2026-10-17 — 공모전 출품 파일 40여 프레임을 만들며 (원 기록 2026-07-28)

- 맥락: 개인 Figma 공모전 출품작(BYRO UI 디자인 공모전, 7페이지에 40여 프레임)을 Figma MCP로 만들었다. 2026-07-31에 제출해 끝났고 프로젝트 문서는 없다. Claude 메모리 이관(원 기록 2026-07-28~31).
- 배운 것:
  - **다른 페이지의 children은 그 페이지를 불러온 뒤에야 정확하다.** `setCurrentPageAsync`로 들어가기 전에 세면 프레임이 있는데도 빈 페이지처럼 보인다. 페이지별 프레임 수를 셀 때 걸렸다.
  - **컨테이너를 새로 만들면 기본 흰 배경이 깔린다.** 투명이 필요하면 `fills = []`를 직접 준다.
  - **`resize()`를 부른 뒤에는 오토레이아웃의 `primaryAxisSizingMode = 'AUTO'`를 다시 줘야 했다.** 해석: `resize()`가 크기 모드를 고정으로 돌려놓는 것으로 보인다. 위 둘은 각각 두 번씩 겪었다.
- 근거: 출품 작업 파일의 2026-07-28 세션 기록(Claude 메모리).
