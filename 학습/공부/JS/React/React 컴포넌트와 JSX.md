---
type: study
area: JS
audience: me
status: active
created: 2026-09-08
updated: 2026-12-09
projects:
  - "약국맵"
  - "MyCryptoDiary"
---

# React 컴포넌트와 JSX

**JSX는 HTML이 아니라 JS다.** 태그처럼 생겼지만 빌드할 때 함수 호출로 바뀌고, `{ }` 안은 전부 JS 표현식이다. 여기서 오는 오해가 초보 버그의 대부분이다.

## 핵심 정리

### JSX는 함수 호출로 컴파일된다

```jsx
<button onClick={handleClick}>불러오기</button>
```
↓
```js
jsx("button", { onClick: handleClick, children: "불러오기" })
```

**속성이 JS 객체의 키가 된다.** 그래서 HTML 속성 이름 규칙이 아니라 JS 이름 규칙(카멜 표기)을 따른다.

| HTML | JSX | 왜 |
|---|---|---|
| `onclick` | `onClick` | 객체 키라서 카멜 표기 |
| `class` | `className` | `class`는 JS 예약어 |

### 소문자 = HTML 요소, 대문자 = 내 컴포넌트

React가 태그 이름의 **첫 글자 대소문자**로 갈린다. `<button>`은 브라우저에 넘기고, `<App />`은 내가 만든 함수를 찾는다. **컴포넌트 이름을 반드시 대문자로 시작해야 하는 이유**가 이것.

확인법: 개발자도구 **Elements** 탭에 남는 건 실제 DOM뿐이다. `<button>`은 보이지만 `<App>`은 없다 — 컴포넌트는 HTML을 만들어내는 함수일 뿐 결과물만 DOM에 남는다.

### `{ }` 안은 렌더링 시점에 계산된다

이게 `onClick` 함정의 정체다.

```jsx
onClick={console.log("안녕")}   // 렌더될 때 실행됨 → 결과 undefined가 저장 → 클릭해도 무반응
onClick={() => console.log("안녕")}  // 함수라는 "값"이 저장 → 클릭할 때 실행
```

`() =>`는 **지금 실행하지 말고 함수로 싸두라**는 포장지다. React 공식 문서도 같은 말을 한다 — *"Functions passed to event handlers must be passed, not called."*

**위험해지는 경우**: `onClick={setCount(count + 1)}` → 렌더 중 상태 변경 → 재렌더 → 또 실행 → **무한 루프**.

TS는 이걸 정확히 말해준다:
```
Type 'void' is not assignable to type 'MouseEventHandler<HTMLButtonElement>'
```
`is not assignable to` **앞 = 내가 준 것**, **뒤 = 필요한 것**. 이 두 단어만 읽어도 대부분 풀린다.

### `useState` — 이름은 내가 짓는다

```js
const [name, setName] = useState("초기값");
```

`useState`는 `[현재값, 바꾸는 함수]` **두 칸짜리 배열**을 돌려주고 구조 분해로 받는 것뿐이다. `setState`라는 이름은 React가 주는 게 아니다.

**화면을 직접 고치지 않는다**는 게 핵심. `element.textContent = ...` 없이 상태만 바꾸면 React가 컴포넌트 함수를 다시 호출해 화면을 다시 그린다. *"어떻게 고칠지"가 아니라 "지금 상태면 화면이 어떤 모양인지"만 적는 것* = 선언적.

### `return`이 JS 세상과 JSX 세상의 경계다

```jsx
function App() {
  const [name, setName] = useState("");   // ← JS 세상
  return (                                 // ← 경계
    <>
      ...                                  // ← JSX 세상. 여기 쓴 건 전부 "화면에 그릴 것"
    </>
  );
}
```

`return`을 `<>` 안에 넣으면 **`return`이라는 글자가 화면 텍스트가 되고**, 함수는 아무것도 반환하지 않는다. React는 `undefined`를 받으면 **에러 없이 조용히 아무것도 안 그린다.**

> **화면이 통째로 비면 콘솔보다 `return`을 먼저 본다.** 단서가 안 남는 종류의 버그다.

`<>...</>`(프래그먼트)는 아무것도 그리지 않고 여러 요소를 묶기만 하는 빈 태그.

### 문서는 어디서 보나

**비율로는 MDN이 9할이다.** React가 만들어내는 건 진짜 HTML 요소라, "이 요소가 뭐 하는 물건인가"는 전부 MDN이다. React 문서를 볼 일은 **적는 법**(`onClick`, `className`)과 훅뿐이다.

### `useEffect`·StrictMode → [useEffect와 StrictMode](useEffect%EC%99%80%20StrictMode.md)

`useEffect`는 화면을 그린 **뒤에** 할 일이고, `return`하는 함수는 「치울 일」이다. StrictMode는 개발 모드에서만 `setup → cleanup → setup`을 돌린다. (2026-09-23 분리)

## 기록

### 2026-12-09: 컴포넌트의 첫 인자는 props 객체 전체다 (MyCryptoDiary #22)

- `TickerSeed(initial: TickerMap)`로 썼다가 `({ initial }: TickerSeedProps)`로 고쳤다. React는 컴포넌트를 `TickerSeed({ initial: ... })`처럼 객체 하나를 넘겨 부르므로, `initial` 자리에 받는 것은 `{ initial }` 객체다
- 타입 검사가 못 잡았다. `TickerMap`이 `Record<string, Ticker>`라서 props 객체도 그 모양으로 통과한다. 틀린 줄이 에러가 아니라 이상한 동작으로 나타날 수 있다는 예다. 11-18의 「타입은 props 객체 전체에 붙는다」와 같은 원리다
- 근거: MyCryptoDiary `be85fc6`, `src/entities/market/ui/TickerSeed.tsx`, PR #78

### 2026-11-18: 빈 `src/`에서 첫 컴포넌트를 치며 막힌 자리
- 궁금했던 것: [MyCryptoDiary](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/MyCryptoDiary/README.md)의 화면 틀 `AppShell`을 아홉 단계로 직접 쳤다. 에러 문구가 아니라 「뭐가 틀린 거지」에서 멈춘 자리만 적는다
- 예측: `{ children }: ReactNode`라고 쓰고 「객체 `children`의 타입이 `ReactNode`라는 뜻인가」라고 생각했다. 틀렸다
- 알게 된 것:
  - 콜론 오른쪽 타입은 구조 분해한 변수 하나가 아니라 **props 객체 전체**에 붙는다. 그래서 `{ children }: { children: ReactNode }`처럼 오른쪽도 객체 모양이어야 한다
  - 컴포넌트는 JSX를 `return`해야 그려진다. 중괄호만 있는 빈 함수는 오류 없이 아무것도 그리지 않는다. `AppShell`과 `ShellLayout`에서 두 번 겪었다
  - `<AppShell>내용</AppShell>`처럼 여는 태그와 닫는 태그 사이에 넣은 것이 `children`으로 들어온다. 닫는 태그는 `</AppShell>`이고 `<AppShell />`은 내용 없이 혼자 닫는 태그다
  - 웹의 태그는 `div`와 `p`다. Lynx에서 쓰던 `view`와 `text`를 그대로 쳐서 막혔다. [Lynx 구조와 React와의 차이](../Lynx/Lynx%20%EA%B5%AC%EC%A1%B0%EC%99%80%20React%EC%99%80%EC%9D%98%20%EC%B0%A8%EC%9D%B4.md)
  - `div`만으로도 화면은 같지만 역할이 있는 박스는 `aside`, `nav`, `header`, `main`으로 쓴다. `main`은 한 화면에 하나라서, 틀 안에 `main`을 두면 그 틀을 감싸는 쪽의 `main`은 지워야 한다
  - 타입만 가져올 때는 `import type { ReactNode }`로 쓴다
- 근거: MyCryptoDiary `b6c0159`(children), `c4eeb75`(의미 있는 태그), `2bbd5d3`(타입 전용 import), `src/widgets/app-shell/ui/AppShell.tsx`

### 2026-09-09 — `createRoot` vs `hydrateRoot`, 그리고 JSX 없이 `createElement` 직접 쓰기

- 맥락: [약국맵](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%EC%95%BD%EA%B5%AD%EB%A7%B5/README.md) [실습 3-B·3-C](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%EC%95%BD%EA%B5%AD%EB%A7%B5/%EC%8B%A4%EC%8A%B5%203-B%C2%B73-C%20%E2%80%94%20SSR%EA%B3%BC%20%ED%95%98%EC%9D%B4%EB%93%9C%EB%A0%88%EC%9D%B4%EC%85%98%202026-09-09.md)
- **`createRoot`는 «이 자리는 내가 처음부터 그린다»**라서 서버가 보낸 HTML을 버린다. **`hydrateRoot`는 이미 그려진 DOM을 그대로 두고 이벤트·상태만 붙인다** — 「수분 공급」이라는 이름 그대로 마른 뼈대를 적시는 것
  - 관찰 가능한 차이: 데이터가 HTML에 이미 있는데도 `createRoot`면 `/api/pharmacies`를 **또** 부른다(Network 1줄) → `hydrateRoot`면 0줄
  - 이어받으려면 **클라이언트의 첫 렌더 결과가 서버 HTML과 같아야** 한다. 그래서 서버가 데이터를 `window.__PHARMACIES__`로 같이 심는다 — `<li>1번약국</li>`은 **글자**지 데이터가 아니라서 되꺼낼 수 없다
- **JSX 없이 쓰면 이렇게 생겼다**: `<li key={p.hpid}>{p.dutyName}</li>` = `h("li", { key: p.hpid }, p.dutyName)`. 서버 파일이 `.js`라 JSX를 못 써서 컴파일 결과를 손으로 썼다 — 09-08의 *"JSX는 함수 호출로 컴파일된다"*가 실물로 나온 자리
- 근거: `pharmacy-map` `9270889`, `src/main.tsx`·`server/main.js`

### 2026-09-09 — cleanup 자리에 fetch를 넣은 기록 → [useEffect와 StrictMode](useEffect%EC%99%80%20StrictMode.md)로 옮겼다 (2026-09-23)

### 2026-09-08 — 버튼 하나를 만들며 막힌 자리 전부 (실습 실습 세션 1)

- 맥락: [약국맵](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%EC%95%BD%EA%B5%AD%EB%A7%B5/README.md) [실습 세션 1](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%EC%95%BD%EA%B5%AD%EB%A7%B5/%EC%8B%A4%EC%8A%B5%201%20%E2%80%94%20fetch%EC%99%80%20useState%202026-09-08.md). Vite 템플릿에서 시작해 "버튼 누르면 약국 XML을 화면에" 까지
- 배운 것:
  - `onClick={console.log("안녕")}`을 쓰고 **버튼을 누르지 않았는데 콘솔에 찍혔다.** 예측은 "안 찍힌다"였다 — `{ }`가 렌더 시점에 계산된다는 걸 몸으로 본 자리
  - `return`을 `<>` 안에 넣어 화면이 통째로 비었다. **에러가 안 났다**는 게 이 버그의 성질
  - `useState`의 두 이름이 내가 짓는 것임을 몰라 `setState`를 호출했다
  - HTML/React 구분 질문이 반복해서 나왔다 → **소문자/대문자 규칙**과 **Elements 탭 확인법**으로 정리
- 근거: `pharmacy-map` 커밋 `3c81de8`, `src/App.tsx`

## 참고 자료

- [React — Responding to Events](https://react.dev/learn/responding-to-events) — `onClick={handleClick}` vs `handleClick()` 함정을 Pitfall로 명시 (2026-09-08 확인)
- [React — `useState`](https://react.dev/reference/react/useState) — 반환 배열 두 칸, set 함수가 재렌더를 유발, 같은 값이면 재렌더를 건너뜀 (2026-09-08 확인)
