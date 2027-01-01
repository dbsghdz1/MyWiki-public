---
type: study
area: JS
audience: me
status: active
created: 2026-12-03
updated: 2027-01-02
aliases: [render, commit, memo, React.memo, Profiler, 리렌더, useDeferredValue, Rules of Hooks]
projects:
  - "MyCryptoDiary"
---

# React 렌더와 커밋

상태가 바뀌면 React는 trigger → render → commit 순서로 화면을 고친다. 렌더는 「컴포넌트 함수를 다시 불러 새 그림을 계산하는 것」이고, 커밋은 「그 계산 결과 중 달라진 곳만 DOM에 반영하는 것」이다. `memo`는 렌더 단계를 건너뛰게 하는 도구다.

## 핵심 정리

### 세 단계

| 단계 | 하는 일 | Xcode에 빗대면 |
|---|---|---|
| trigger | `setState`가 불려 「다시 그려 줘」 요청이 생긴다 | `setNeedsLayout` |
| render | 컴포넌트 함수를 다시 불러 JSX를 새로 계산하고 이전 것과 비교한다. DOM은 아직 안 건드린다 | `body`를 다시 계산 |
| commit | 비교해서 달라진 곳만 DOM에 반영한다 | 실제 뷰 갱신 |

그 뒤 브라우저가 화면을 칠하고(paint), `useEffect`가 돈다.

- 커밋이 더 큰 단위다. 커밋 하나 = 업데이트 한 번이고, 그 안에서 여러 컴포넌트가 렌더된다.
- 렌더됐다고 DOM이 바뀐 것은 아니다. 값이 같으면 렌더는 했어도 커밋에서 바꿀 게 없다. 「바꾸지 않아도 되는 걸 다시 계산했다」가 낭비의 정체다.

### `memo`

```tsx
const MarketRow = memo(function MarketRow({ item, ticker }: MarketRowProps) {
  ...
});
```

- 부모가 다시 렌더돼도 props가 전부 이전과 같으면(`Object.is`로 비교) 이 컴포넌트의 렌더를 건너뛴다.
- 그래서 상태를 바꿀 때 **안 바뀐 것은 같은 객체로 두는 것**이 짝이다. `{ ...prev, [code]: next }`는 바뀐 코인 하나만 새 객체이고 나머지는 이전 참조 그대로라 `memo`가 통한다.
- 렌더할 때마다 새로 만드는 함수나 객체를 props로 넘기면 매번 「다르다」로 판정돼 `memo`가 조용히 안 먹는다.
- 컴포넌트를 분리하기만 해서는 빨라지지 않는다. 부모가 렌더되면 자식도 전부 렌더된다.

### React DevTools Profiler 읽기

- 위 막대 하나가 커밋 하나다. 높이와 색은 그 커밋에 걸린 시간이다.
- Flamegraph에서 색이 있는 칸은 그 커밋에서 렌더된 컴포넌트, 회색 빗금은 렌더를 건너뛴 것이다.
- Ranked는 그 커밋에서 오래 걸린 순서다. 컴포넌트를 누르면 오른쪽 「Rendered at」에 그 컴포넌트가 렌더된 커밋 목록이 나온다.
- Xcode의 Instruments(Time Profiler)와 같은 자리다.

## 기록

### 2027-01-01: 버튼을 누르면 화면이 바뀌기까지 무슨 일이 일어날까

- 처음 이해: 부모와 자식의 props를 비교해서 달라지면 렌더하고, 렌더는 DOM을 비교하는 과정이다.
- 고친 것 1: 렌더를 일으키는 것은 state 변경이다. 자식은 props가 같아도 기본으로 같이 렌더되고, props 비교는 `memo`가 있을 때 한다.
- 고친 것 2: 비교하는 것은 DOM이 아니라 이전 JSX 결과와 새 JSX 결과다. DOM은 커밋에서 바뀐다.
- 전체 순서: 클릭 콜백이 태스크 큐를 거쳐 콜 스택에서 실행된다 → `setCount` → 렌더 → 커밋 → 콜 스택과 마이크로태스크가 비면 브라우저가 그린다. 브라우저 쪽은 [브라우저 렌더링과 DOM](../%EC%96%B8%EC%96%B4/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80%20%EB%A0%8C%EB%8D%94%EB%A7%81%EA%B3%BC%20DOM.md).
- 막힌 곳: 조건문 안의 `useState`를 건너뛰면 왜 다음 `useState`가 남의 값을 보나. React는 변수 이름을 모르고 불린 순서로 기억한다. 지난 렌더에서 넣은 값은 상자에 남아 있고, 초깃값은 첫 렌더에서만 쓴다. 그래서 한 줄을 건너뛰면 다음 호출이 앞 상자를 연다.
- 짝 맞추기: 목록은 key로, 훅은 호출 순서로 이전 렌더의 것과 짝을 맞춘다. index를 key로 쓰면 정렬 뒤 state가 그 자리에 남아 다른 항목에 붙는다.
- 출처: Claude 대화, 2027-01-01

### 2026-12-09: 시세를 React 밖 저장소로 옮기고 `useSyncExternalStore`로 구독했다 (#22)

- 개념: 컴포넌트마다 소켓을 열던 것을 React 밖 저장소 하나가 받고, 컴포넌트는 `useSyncExternalStore`로 읽는다. 구독자가 0에서 1이 되면 연결을 열고 1에서 0이 되면 닫는다. Context는 #60 테스트 때문에 고르지 않았다
- `onChange`: 구독하는 쪽이 만들어 넘기는 함수다. `useSyncExternalStore`에서는 React가 만든다. 저장소는 값이 바뀌면 `onChange()`만 부르고, 값은 넘기지 않는다. React가 알림을 받으면 `getSnapshot`을 불러 새 값을 꺼낸다. RxSwift의 `subscribe(onNext)`는 값을 받지만 이것은 알림만 받고 값은 따로 꺼낸다는 점이 다르다
- 측정 (30초, CPU 4배, 같은 녹화): 열린 WebSocket 2개 → 1개, 30초 커밋 186 → 152, 커밋 p50 1.2 → 1.3ms, p95 2.3 → 2.8ms, 합계 300 → 290ms, INP 24 → 24ms. 성능은 바꾸는 이유가 아니었다. 연결 수를 줄이고 구조를 바꾼 것이고 숫자는 거의 같았다
- 근거: MyCryptoDiary `b72f630`(목록 구독), `3c2fafb`(현재가 구독), `da741bd`, `measurements/before-22.json`, `after-22.json`, PR #75부터 #78

### 2026-12-04 — 검색 거르기를 `useDeferredValue`로 미뤘다 (#21)

- 개념: `useDeferredValue(query)`는 같은 내용을 한 박자 늦게 따라오는 값을 돌려준다. 키를 누르면 React는 먼저 **이전 값으로** 한 번 빠르게 렌더하고, 뒤에서 새 값으로 다시 렌더한다. 뒤 렌더 중에 키가 또 눌리면 그 렌더를 버리고 입력부터 처리한다. 정해 둔 시간을 기다리는 디바운스와 달리 고정 지연이 없다.
- 표로 이해한 것 (`b`를 치는 순간):

| 순간 | `query` | `deferredQuery` |
|---|---|---|
| 1차 렌더 (급함) | `'b'` | `''` 이전 값 |
| 뒤에서 2차 렌더 | `'b'` | `'b'` |

- `memo`가 짝인 이유: 1차 렌더에서 목록이 받는 값이 그대로여야 하고(`useDeferredValue`), 그대로면 실제로 건너뛰어야 한다(`memo`). 둘 중 하나만 있으면 입력이 안 빨라진다. 문서 예제는 목록 전체를 `memo`로 감싸고, 우리는 줄(`MarketRow`)만 감싸서 1차 렌더에서도 `filter`와 `map`은 돈다.
- `initialValue`는 로딩바 같은 화면 요소가 아니라 `value`와 같은 종류의 **값**이다. 첫 렌더엔 이전 값이 없어 미룰 수 없으니 대신 쓸 값을 직접 준다.
- 막힌 곳 1: 훅을 `useEffect`에 넘긴 함수 안에 두자 `react-hooks/rules-of-hooks` 오류가 났다. React는 훅을 이름이 아니라 **부른 순서**로 기억하므로 매 렌더 같은 순서로 불려야 하고, effect 콜백은 렌더가 끝난 뒤 따로 불린다. 확인법: 그 줄의 들여쓰기가 `const [query, setQuery]`와 같은지.
- 막힌 곳 2: 처음엔 입력 칸 `value`를 늦은 값으로 바꿨다. 글자가 늦게 찍혀 막으려던 걸 오히려 만든다. "키를 누르자마자 바뀌어야 하나" 표로 나누고 스스로 되돌렸다. 입력 칸은 `query`, `keyword`와 한글 이름 `filter`는 `deferredQuery`.
- 콘솔 읽기: 줄 끝 `VM1440:1`은 콘솔에 직접 친 코드라는 표시고, 뒤에 붙는 `undefined`는 `console.log`의 반환값이지 로그가 아니다. 브레이크포인트에 멈춰 있으면 React가 다음 렌더를 못 한다. 렌더마다 값을 보려면 `console.log`를 파일에 넣는다. `'use client'` 컴포넌트도 첫 렌더는 서버에서 돌아 그 로그는 터미널에 찍힌다.
- 측정 (전 2회, 후 3회, 녹화 메시지 재생, CPU 4배 느리게): INP 64, 56ms → 24ms 세 번, 16ms 넘은 키 26번 → 2~6번, 중앙값은 그대로 9ms 안팎. 타이핑 중 스크립트 시간은 15~25% 늘었다. 일을 줄인 게 아니라 **순서를 바꾼** 것이다. 「키에서 화면까지」는 입력 칸이 그려진 시점까지만 재므로 목록이 늦게 나오는지는 이 숫자로 알 수 없다.
- 근거: `27b008c`, `f42854e`, PR #29와 #30 (`measurements/batch-2.json`, `deferred-2.json`)

### 2026-12-04 — 메시지를 모아 0.5초마다 반영했다 (#20)

- 구조: 일꾼 둘이 보관함 하나를 같이 쓴다. `onmessage`는 `pending[code] = next`로 넣기만 하고(같은 코인은 덮어써서 마지막 값만 남는다), `setInterval`이 0.5초마다 `setTickers((prev) => ({ ...prev, ...batch }))` 한 번으로 반영한다. cleanup에서 소켓 닫기와 `clearInterval`을 짝으로 둔다.
- 막힌 곳 1: 처음엔 `setInterval`을 `onmessage` 안에 넣어 메시지마다 타이머가 늘어났고, 다음엔 `onmessage` 함수 자체를 `setInterval`에 넘겼다. "두 일꾼은 서로 부르지 않는다" 그림을 보고 떼어 냈다. Swift로 치면 `Timer`를 델리게이트 콜백이 아니라 `viewDidLoad`에서 한 번 거는 것.
- 막힌 곳 2: `{ ...prev, container }`는 `container`라는 칸 하나를 만든다. 객체 안의 키들을 합치려면 `...container`로 펼친다. `map`은 필요 없다.
- 함정: `setTickers`에 넘긴 함수는 React가 나중에(렌더할 때) 실행할 수 있다. 그 함수가 `pending`을 직접 읽으면 다음 줄 `pending = {}` 뒤의 빈 상자를 합칠 수 있다. 비우기 전에 `const batch = pending`으로 붙잡아 두고 그걸 넘긴다.
- 리뷰 반영: 0.5초 동안 메시지가 없으면 `Object.keys(batch).length === 0`으로 건너뛴다(`!batch`는 빈 객체가 truthy라 안 걸린다). 간격은 `TICKER_FLUSH_MS`, 묶음 타입은 `TickerMap`.
- 예측과 결과: 홍은 "0.5초면 초당 2번"이라고 예측했고 맞았다. 30초에 목록 커밋 60번, 커밋 시간 합계 831ms → 271ms, 글자 칠 때 스크립트 실행 합계 1,954ms → 957ms(`measurements/batch.json`). 전체 초당 커밋 6.1은 위쪽 현재가 칸(`MarketTicker`)의 자기 소켓 커밋 122번이 섞인 값이다. 한 커밋은 0.7ms → 1ms로 늘었다(한 번에 1줄 대신 11줄쯤).
- Profiler 개발 모드에서 「Rendered at」이 0.3s, 0.8s, 1.3s ... 4.8s로 찍혀 0.5초 간격을 눈으로 확인했다.
- 근거: `43d8522`, `49ff305`, PR #27과 #26

### 2026-12-03 — 마켓 목록 줄에 `memo`를 걸고 숫자로 확인했다 (#19)

- 홍은 「컴포넌트만 빼서는 성능 차이가 없을 것」이라고 예측했고, 숫자가 맞았다. 같은 녹화 메시지 30초, CPU 4배 느리게, 프로덕션 빌드 기준:

| 단계 | 커밋당 다시 그린 줄 | 커밋당 렌더된 컴포넌트 | 커밋 시간 p50 / p95 | 커밋 시간 합계 | 초당 커밋 |
|---|---|---|---|---|---|
| 시작 (`2028342`) | 303 | 305 | 12.9ms / 15ms | 8,886ms | 23.8 |
| 줄을 `MarketRow`로 분리만 (`8b2f27b`) | 303 | 608 | 14.1ms / 19.7ms | 9,335ms | 21.8 |
| `memo` 적용 (`fd38d93`) | 1 | 4 | 0.7ms / 1.4ms | 831ms | 38.3 |

- 분리만 했을 때는 렌더되는 컴포넌트가 두 배가 됐다(`Link` 위에 `MarketRow` 한 겹이 더 생겼다). 그래서 오히려 약간 느려졌다.
- `memo`는 공식 문서를 홍이 직접 읽고 「바뀐 게 없으면 렌더를 안 한다, 그래서 시세가 안 바뀐 코인은 안 그려진다」로 정리했다.
- Profiler를 홍이 직접 열어 봤다. 처음엔 `memo` 전 빌드를 봐야 하는데 탭을 새로고침하지 않아 이전 빌드 그대로였다. 다시 빌드한 뒤에는 Cmd+Shift+R로 강력 새로고침해야 새 코드가 뜬다.

### 2026-12-03 — `memo` 뒤 초당 커밋이 왜 늘었나

커밋 수는 측정 스크립트가 센다. 화면이 커밋할 때마다 React가 DevTools 연결 자리(`__REACT_DEVTOOLS_GLOBAL_HOOK__.onCommitFiberRoot`)를 한 번 부르는데, 스크립트가 그 자리에 가짜 DevTools를 끼워 불릴 때마다 하나씩 기록한다(`scripts/measure-probe.js`). 30초 동안 센 개수를 30으로 나눈 것이 초당 커밋이다. 두 측정 모두 같은 메시지 1,694개를 재생했다(`measurements/before.json`, `memo.json`의 `counts`). 커밋은 714번에서 1,149번이 됐다. 평균으로 커밋 하나에 메시지 2.4개에서 1.5개가 든 셈이다. 커밋 수는 메시지 수를 넘지 못한다. 아래 「왜 묶였나」는 에이전트 해석이고, 커밋마다 메시지가 몇 개 들었는지 하나하나 세지는 않았다.

- `memo` 전에는 커밋 하나에 13ms쯤 걸렸고(CPU 4배 느림), 그동안 도착한 메시지는 줄을 선다. 줄 선 메시지들의 `setTickers`가 다음 렌더 전에 몰려 처리되면 React가 한 번의 커밋으로 묶는다. 그래서 커밋 하나에 메시지가 평균 2.4개 들어가 초당 23.8번이었다.
- `memo` 뒤에는 커밋이 0.7ms라 줄이 거의 안 생긴다. 메시지가 오는 대로 하나씩 커밋돼 커밋 하나에 평균 1.5개, 초당 38.3번이 됐다. 커밋당 줄 1개가 880번이었던 분포도 「커밋 하나 = 메시지 하나」를 보여 준다.
- 즉 커밋 수가 는 것은 나빠진 게 아니라, 전에는 느려서 어쩔 수 없이 묶이던 게 풀린 것이다. 일의 총량을 보려면 커밋 시간 합계(8,886ms → 831ms)를 본다.
- 묶는 걸 의도해서 하는 것이 다음 단계 #20이다(메시지를 모아 일정 간격으로 한 번 반영).

## 참고 자료

- [Render and Commit, react.dev](https://react.dev/learn/render-and-commit)
- [memo, react.dev](https://react.dev/reference/react/memo)
- [useDeferredValue, react.dev](https://react.dev/reference/react/useDeferredValue)
- [Rules of Hooks, react.dev](https://react.dev/reference/rules/rules-of-hooks)
- [Profiler 소개, React 블로그](https://legacy.reactjs.org/blog/2018/09/10/introducing-the-react-profiler.html)

출처: Claude 대화, 2026-12-03, 2026-12-04
