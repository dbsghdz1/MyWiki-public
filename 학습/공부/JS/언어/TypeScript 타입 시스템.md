---
type: study
area: JS
audience: me
status: active
created: 2026-08-18
updated: 2026-12-23
aliases: [타입 소거, type erasure, 컴파일 타임 런타임, 판별 유니온, discriminated union, Record, 리터럴 넓어짐]
projects:
  - "MyCryptoDiary"
  - "약국맵"
---

# TypeScript 타입 시스템

TypeScript의 타입은 **실행 전에 실수를 잡는 도구이지, 실행 중에 지켜주는 보호막이 아니다.** 컴파일하면 타입은 전부 지워지고 순수 JavaScript만 남는다. Swift는 타입이 런타임까지 살아남지만 TS는 그렇지 않다는 것이 모든 차이의 출발점이다.

## 핵심 정리

### 두 시점

| | 언제 | 누가 | 이 프로젝트에선 |
|---|---|---|---|
| **컴파일 타임** | 코드를 실행 가능한 형태로 바꿀 때 | `tsc` | `npx tsc --noEmit`, `npm run build` |
| **런타임** | 프로그램이 실제로 돌 때 | node / 브라우저 | `npm run dev`로 띄운 서버, 유저가 페이지 열 때 |

### 타입은 컴파일하면 사라진다 (type erasure)

```ts
// demo.ts — 내가 쓴 것
type Coin = { market: string; price: number };
function printCoin(coin: Coin): string { return `${coin.market}: ${coin.price}원`; }
const btc: Coin = { market: 'KRW-BTC', price: 89300000 };
```
```js
// demo.js — 실제로 node가 실행하는 것
function printCoin(coin) { return `${coin.market}: ${coin.price}원`; }
const btc = { market: 'KRW-BTC', price: 89300000 };
```

`type Coin` 블록이 통째로 없어지고 `: Coin`, `: string` 표기도 전부 지워진다. node와 브라우저는 JavaScript만 실행할 수 있고, TypeScript를 이해하는 건 `tsc`뿐이다. 즉 **타입은 나와 tsc 사이의 약속**이지 실행되는 코드의 일부가 아니다.

### 그래서 런타임엔 아무도 막지 않는다

```ts
const fromServer: unknown = { error: 'too many requests' };  // 서버가 준 JSON이라 치자
const coin = fromServer as Coin;   // "이건 Coin이야" 우기기 → tsc 에러 없음
coin.price       // undefined
coin.price * 2   // NaN   → 화면에 "NaN원"이 뜬다
```

- **TS의 `as`는 Swift의 `as?`가 아니라 `as!`에 가깝다.** 검사 없이 우기는 것이고, 틀려도 크래시조차 없이 조용히 `undefined`가 흘러간다. 그런 의미에선 더 위험하다.
- Swift는 타입 메타데이터가 런타임에 남아 `is`/`as?`/리플렉션이 되지만 TS엔 그런 게 없다.

### 결론 — 외부에서 들어오는 것은 손으로 검사한다

API 응답·유저 입력처럼 **경계를 넘어 들어오는 데이터**는 타입 표기를 아무리 잘해도 보장되지 않는다.

```ts
if (!res.ok) throw new Error(`Upbit ticker ${res.status}`);  // 손으로 검사
return res.json();   // Promise<any>. TS는 우리가 적은 반환 타입을 그냥 믿는다
```

`fetch`는 404·500을 받아도 **에러를 던지지 않는다**("서버가 답을 줬으니 성공"). 네트워크가 끊겼을 때만 throw 한다. 그래서 `res.ok`(상태 200~299) 검사가 반드시 필요하고, 없으면 429 에러 JSON이 `UpbitTicker[]`인 척 UI까지 흘러간다. (더 강하게 막으려면 zod 같은 런타임 검증 라이브러리로 스키마를 검사한다 — 지금 범위 밖.)

### `import type`

```ts
import type { UpbitTicker } from './types';
```

타입만 가져올 때 쓴다. "컴파일 때만 필요하다"고 명시하는 것이라 **빌드 결과에서 이 import 줄 자체가 지워진다**. 값(함수·상수)을 가져올 땐 그냥 `import`.

## 기록

### 2026-12-09: `JSON.parse`는 `any`라서 zod로 검사한다 (MyCryptoDiary #22)

- 홍이 먼저 의심했다: 업비트 메시지를 `JSON.parse`해서 `Ticker`로 쓰면 `{}`가 와도 통과하지 않나. 맞다. `JSON.parse`의 반환 타입은 `any`라 어디에 대입해도 컴파일러가 막지 않는다. 타입은 실행하면 지워지므로 실제 값은 검사하지 않는다
- 그래서 `parseTickerMessage(raw: string): Ticker | null`을 두고 안에서 zod로 모양을 검사했다. 모양이 맞으면 `Ticker`, 아니면 `null`이라 받는 쪽은 `null`만 거르면 된다. `as Ticker`로 덮는 것과 달리 검사가 실제로 돈다
- 근거: MyCryptoDiary `f02e3db`, `src/entities/market/model/parseTickerMessage.ts`, PR #76

### 2026-12-06: `as`는 검사가 아니라 약속이다 (MyCryptoDiary #40)

- `toCandleRange`의 `value in CANDLE_RANGES ? (value as CandleRange) : 'day'`에서 검사(`in`)가 틀렸는데 `as`가 「믿어」라고 덮어서 컴파일러가 아무 말도 못 했다
- `as`를 지우면 `Type 'string' is not assignable to type 'CandleRange'`가 난다. `Object.hasOwn`이 `true`를 줘도 TypeScript는 `value`를 좁히지 않는다. `typeof`, `!== undefined`처럼 TypeScript가 아는 검사만 저절로 좁혀진다
- 타입 술어 `function isX(v: string): v is CandleRange`는 「이 검사를 통과하면 믿어」다. 약속이 검사 함수 한 곳에 붙어서, 검사 없이 값을 넘기는 실수를 막는다. 다만 함수 몸통이 맞는지는 TypeScript도 확인하지 않는다. `Array.isArray`가 같은 방식이다
- **홍 결정**: 기간 값을 검사하는 곳이 하나뿐이라 이번에는 `as`를 남겼다. 두 번째로 쓰는 곳이 생기면 타입 술어로 뺀다
- 테스트 기댓값에 타입을 넣을 수는 없다. 실행할 때는 타입이 지워지고 `'day'` 글자만 남는다. `toBe('dya')`는 타입 에러가 안 나지만 테스트가 빨간불로 잡는다. 굳이 묶으려면 `'day' satisfies CandleRange`. 보통은 읽기 쉬운 값 그대로 둔다
- 근거: MyCryptoDiary `src/entities/market/model/candleRange.ts`, PR #41

### 2026-11-26: 매도 실패 이유를 타입으로 나누기 (MyCryptoDiary)

- **판별 유니온**: `{ ok: true } | { ok: false; reason: 'notHeld' | 'quantityTooSmall' }`. 공통 칸 `ok`로 갈리므로 `if (!order.ok)` 안에서는 `order.reason`이 있다고 TypeScript가 안다. Swift의 연관값 있는 `enum`과 같은 역할이다 (`75caa3c`).
- **리터럴은 넓어진다**: 반환 타입을 붙이지 않으면 `{ ok: false, fail: 'notHold' }`가 `{ ok: boolean; fail: string }`으로 추론된다. 오타가 잡히지 않는다. 객체를 **만드는 함수**에 타입을 붙여야 한다. 바깥 함수에만 붙이면 `db.transaction(async (tx) => ...)` 안의 화살표 함수는 모른다. 그래서 `async (tx): Promise<PlaceSellOrderResult> =>`로 붙였다.
- **에러 메시지 읽는 법**: `Type 'A' is not assignable to type 'B'`에서 A가 지금 있는 것, B가 있어야 하는 것이다. 처음에 A(잘못 넓어진 타입)를 정답으로 알고 변수에 붙였다.
- **`Record<K, V>`로 빠짐 검사**: 실패 이유에서 한국어 메시지로 가는 표를 `Record<SellFailReason, string>`로 선언하면 이유가 하나 늘 때 표에서 `TS2741`이 난다. `'marketClosed'`를 임시로 더해 확인했다 (`8f013f7`). 꺼낼 때는 `표[order.reason]`. 앞에 객체 없이 `[order.reason]`만 쓰면 배열을 만든다.
- **두 층의 결과 타입**: DB 함수는 코드가 읽을 `reason`, Server Action은 사람이 읽을 `message`를 돌려준다. 로그인과 입력 검사 실패는 DB 함수 이전 단계라 `reason` 목록에 넣지 않는다.

### 2026-09-09 — 외부 응답이 들어오는 「경계」에서 타입을 선언한다

- 맥락: [약국맵](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%EC%95%BD%EA%B5%AD%EB%A7%B5/README.md) [실습 3-A](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%EC%95%BD%EA%B5%AD%EB%A7%B5/%EC%8B%A4%EC%8A%B5%203-A%20%E2%80%94%20Fastify%20%ED%94%84%EB%A1%9D%EC%8B%9C%202026-09-09.md). 약국 목록을 `.map`으로 그리다가 빌드가 막혔다
- 배운 것:
  - `error TS7006: Parameter 'p' implicitly has an 'any' type` — **`r.json()`의 반환은 `any`**라서 그 값을 타고 내려온 배열의 `.map((p) => …)`도 `p`가 뭔지 모른다. `any`에는 정보가 없어서 문맥 타입을 못 준다
  - 해결은 **경계에 한 줄**: `const pharmacies: Pharmacy[] = query.data?.response?.body?.items?.item ?? []`. 이 줄 아래부터 자동완성이 살아나고 `p.dutyNmae` 같은 오타를 `tsc`가 잡는다
  - **이건 검사가 아니라 약속이다.** TypeScript는 실행 중에 응답을 확인하지 않으므로 API가 다른 걸 보내도 안 막아준다 — 진짜 검사는 zod 같은 런타임 검증이 필요하다. 이 파일의 *"외부 데이터는 손으로 검증"*과 같은 얘기
  - `?.`와 `?? []`가 **로딩 중(응답 전 `data`가 `undefined`)에 화면이 안 터지게** 하는 최소 장치
- **(같은 날 추가) Node의 타입 지우기는 `.ts`만 되고 `.tsx`는 거부된다.** Node 24 실측: `node x.ts` → 실행됨, `node x.tsx` → `ERR_UNKNOWN_FILE_EXTENSION`. **지우기(erasure)와 변환(transform)의 차이**다 — `: number`는 지우면 유효한 JS지만 `<li>약국</li>`은 지우면 아무것도 안 남아 `h("li", null, "약국")`으로 **바꿔야** 한다. 그리고 지우기는 **검사가 아니다**(틀린 타입도 실행된다) — 검사는 여전히 `tsc`의 일
- 근거: `pharmacy-map` `9cad2bd`, `src/App.tsx`

### 2026-08-18 — 업비트 client를 쓰다가

- 맥락: [MyCryptoDiary](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/MyCryptoDiary/README.md) D1, `shared/api/upbit/client.ts`에서 `Promise<UpbitTicker[]>`를 반환하며 "타입 지정이 런타임/컴파일에 무슨 차이가 있는지" 막힘 ([작업 기록](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/MyCryptoDiary/%EB%AA%A8%EC%9D%98%ED%88%AC%EC%9E%90%20%EC%A0%84%ED%99%98%20D1%202026-08-16.md))
- 배운 것: 위 핵심 정리 전체. 특히 `tsc`로 실제 컴파일해 `.ts` → `.js`를 나란히 놓고 타입이 사라지는 걸 눈으로 확인한 것이 결정적이었다.
- 파생: 외부 API 응답 타입을 **두 겹으로 두는 이유**도 여기서 나온다. 1겹 `UpbitTicker`는 업비트가 준 모양 그대로(snake_case) — 여기서 camelCase로 바꿔 적으면 `JSON.parse` 결과와 키가 안 맞아 값이 `undefined`가 된다. Swift `CodingKeys`가 해주던 매핑을 TS에선 **변환 함수를 손으로 써서** 2겹(camelCase, 우리 모델)으로 옮긴다. 타입 표기는 매핑을 해주지 않는다.
- 근거: 커밋 `c761e7a`, `src/shared/api/upbit/{types,client}.ts`

### 2026-12-10~22 — 짐작한 타입과 Props interface, interface와 type
- `PortfolioPage`의 `rows`는 `map`이 돌려주는 객체로 TypeScript가 짐작한 이름 없는 타입이다(WebStorm 힌트). 다른 파일의 컴포넌트는 그걸 볼 수 없어 `interface HoldingRow`로 받을 모양을 직접 적는다. 넘길 때 모양으로 비교하므로 `buyAmount` 같은 남는 칸은 상관없다.
- 홍이 `sumRealizedPnl(orders: orders)`라고 써서 타입 자리에 테이블 객체(값)가 들어갔다. 타입 자리에는 `WithRealizedPnl[]`.
- Drizzle 행 타입은 스키마에서 나온다: `numeric`은 문자열, `bigint({ mode: 'bigint' })`는 `bigint`, `.notNull()`이 없으면 `| null`, `pgEnum`은 `'BUY' | 'SELL'`.
- Orca(`stablyai/orca`)는 `.oxlintrc.json`의 `typescript/consistent-type-definitions: ["error", "type"]`로 `type`을 강제하고, `Pick`, `Omit`, `&`로 Props를 조합한다. `interface`의 장점은 `extends`가 교차보다 빠르고 읽기 쉬움, 선언 병합, 에러에 이름이 보임. 홍 결정: 이 프로젝트는 `interface` 유지(12-22).
- 근거: `src/_pages/portfolio/ui/HoldingTable.tsx` (PR #111), `src/entities/order/model/sumRealizedPnl.ts`

### 2026-12-23: 함수로 떼면 짐작하던 타입이 끊긴다 (MyCryptoDiary)
- 홍이 막힌 곳: `getHoldings`에 반환 타입이 안 적혀 있어 `toHoldingRows`의 `holdings` 매개변수 타입을 정할 수 없었다. 페이지 안에서는 TypeScript가 이어 줬지만 다른 파일의 함수로 떼면 들어오는 타입을 직접 적어야 한다. 넘길 변수의 타입을 WebStorm Type Info로 보고, 함수가 쓰는 칸(`market`, `quantity`, `avgBuyPrice`)만 적었다.
- 반환 타입을 `HoldingRow[]`로 적었는데 `HoldingRow`에 `buyAmount`가 없어서 `summarizePortfolio`에 넘길 때 TS2322가 났다. 값에는 `buyAmount`가 들어 있지만 밖에서는 적힌 타입만 보인다. 전에는 짐작한 타입이라 보였다.
- 타입만 검사하는 명령은 `npx tsc --noEmit`이고, 아무것도 안 나오면 통과다. ESLint와 Vitest는 이 검사를 대신하지 않는다.
- 근거: PR #114, 커밋 `9a87f5f`

## 참고 자료

- [TypeScript Handbook — Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html) — 타입 표기의 기본, `any`/`unknown` (2026-08-18 확인)
- [TypeScript Handbook — Type Assertions](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions) — `as`가 런타임 검사를 하지 않는다는 원문 (2026-08-18 확인)
- [MDN — fetch()](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch) — HTTP 에러 상태에서 reject 하지 않는다는 동작 (2026-08-18 확인)
