---
type: study
area: JS
audience: me
status: active
created: 2026-09-23
updated: 2026-12-01
aliases: [useEffect, StrictMode, cleanup]
projects:
  - "약국맵"
  - "MyCryptoDiary"
---

# useEffect와 StrictMode

`useEffect`는 화면을 그린 뒤에 할 일이고, `return`하는 함수는 「실행할 일」이 아니라 「치울 일」이다. 개발 모드의 StrictMode가 그걸 한 번 더 돌려 검사한다.

## 핵심 정리

### `useEffect` — 화면을 그린 **뒤에** 할 일

```js
useEffect(() => {
  // setup: 화면이 뜬 뒤 실행할 것
  return () => {
    // cleanup: 치울 것. setup을 되돌리는 코드만 온다
  };
}, [의존성]);
```

**의존성 배열 세 가지** (react.dev 레퍼런스의 표 그대로):

| 쓰는 법 | 언제 실행 |
|---|---|
| `useEffect(fn)` — 배열 없음 | **매 렌더마다** |
| `useEffect(fn, [])` — 빈 배열 | **처음 한 번만** |
| `useEffect(fn, [a, b])` | 처음 + `a`나 `b`가 바뀔 때 |

**`return`하는 함수는 "실행할 일"이 아니라 "치울 일"이다.** 컴포넌트가 사라질 때, 그리고 effect를 다시 실행하기 직전에 불린다. **cleanup만 있고 setup이 없는 코드는 냄새**이고, react.dev Troubleshooting에 `🔴 Avoid` 예시로 실려 있다.

### StrictMode — 개발 모드에서만 두 번 돈다

`<StrictMode>`(**React 기능이다. Vite가 아니다** — `main.tsx`에서 직접 감싼다)가 켜져 있으면 개발 모드에서 **`setup → cleanup → setup`**을 한 번 더 돌린다. cleanup이 setup을 제대로 되돌리는지 검사하는 스트레스 테스트다.

**배포판에서는 한 번.** 그래서 **개발에서 요청이 2줄, 운영에서는 1줄**이 된다. 두 번 도는 걸 막으려 하지 말고 cleanup을 제대로 쓰는 게 정답이다.

## 기록

### 2026-09-09 — cleanup 자리에 fetch를 넣어 「개발에서만 되는 버그」를 만들었다 (실습 2)

- 맥락: [약국맵](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%EC%95%BD%EA%B5%AD%EB%A7%B5/README.md) [실습 세션 2](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%EC%95%BD%EA%B5%AD%EB%A7%B5/%EC%8B%A4%EC%8A%B5%202%20%E2%80%94%20useEffect%EC%99%80%20useQuery%202026-09-09.md). 버튼 없이 자동 요청으로 바꾸며
- 배운 것:
  - `useEffect(() => { return () => { fetch(...) } }, [])` — **fetch가 cleanup에 들어갔는데 화면엔 데이터가 떴다.** StrictMode의 `setup → cleanup → setup` 덕에 cleanup이 한 번 불렸기 때문. **배포하면 화면이 영영 빈다**
  - `[]`를 빼면 2줄이 됐다. 3줄로 안 간 건 **두 번째 응답이 첫 번째와 똑같은 문자열**이라 React가 재렌더를 건너뛴 것뿐 — 응답에 시각이 섞였으면 무한 루프였다
  - `queryFn: fetch(url).then(...)`으로 또 같은 실수를 했다. **`onClick={fn()}`과 같은 모양** — "필요할 때 부르겠다"는 자리엔 언제나 함수를 넘긴다
- 근거: `pharmacy-map` 커밋 `238d87f`

- 이 노트는 2026-09-23 [React 컴포넌트와 JSX](React%20%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8%EC%99%80%20JSX.md)가 150줄을 넘어 useEffect·StrictMode 절과 09-09 기록을 떼어 만들었다.

### 2026-12-01 — 실시간 마켓 목록: 의존성 때문에 소켓이 계속 다시 연결됐다

- **의존성은 고르는 칸이 아니다.** Effect 안에서 읽는 props와 state를 빠짐없이 적는 칸이다. Effect가 너무 자주 돌면 배열을 고치는 게 아니라 Effect가 그 값을 안 읽게 고친다. [공식 문서 「Effect로 동기화하기」 2단계](https://ko.react.dev/learn/synchronizing-with-effects)를 같이 읽었다.
- **React는 `Object.is`로 비교한다.** 문자열과 숫자는 값을, 배열과 객체와 함수는 같은 상자인지(참조)를 본다. Swift로 치면 `struct`의 `==`와 `class`의 `===`.
- 처음엔 `codes: Object.keys(tickers)`, 의존성 `[tickers]`였다. 메시지마다 `{ ...prev }`로 새 상자를 만드니 키 302개가 같아도 「바뀌었다」가 되어, SNAPSHOT 하나 받고 끊기고 다시 연결했다. Network 탭 Socket 필터에서 `v1`이 계속 쌓이는 걸 봤다.
- `[markets]`로 바꾸자 코인을 클릭할 때만 재연결됐다. 서버 컴포넌트 `ExchangePage`가 주소가 바뀔 때마다 다시 실행돼 `markets`를 새 배열로 내려주기 때문이다. 이름을 쉼표로 이은 문자열로 바꿨는데도 재연결이 남았고, 원인은 거래대금 순 정렬이 몇 초마다 바뀌는 것이었다. `toSorted()`로 이름순을 고정한 문자열을 의존성으로 둬서 풀었다 (`e771a0c`).
- `onmessage`는 Effect가 돌 때 한 번 만들어지므로 그 안의 `tickers`는 첫 값에 묶인다(오래된 클로저). 그래서 `setTickers((prev) => ...)`로 React가 넣어 주는 최신 값을 쓴다.
- 확인 질문에서 흔들린 곳: `useEffect(fn, [])`가 「마운트 때 한 번」이라는 것, 내용이 같아도 새 상자면 다르다는 것. 뿌리는 「렌더링은 컴포넌트 함수를 위에서부터 다시 실행하는 것」이라는 그림이다(에이전트 해석).
