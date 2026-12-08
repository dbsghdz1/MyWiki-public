---
type: study
area: JS
audience: me
status: active
created: 2026-08-18
updated: 2026-12-09
aliases: [JS 문법, 객체 리터럴, 구조 분해, destructuring]
projects:
  - "MyCryptoDiary"
  - "약국맵"
---

# JavaScript 기초 문법

Swift를 쓰다 JS로 올 때 **이미 아는 것이 절반 이상**이다(제어문·함수·async/await·클래스). 실제로 걸리는 건 몇 개뿐이고, 그중 압도적으로 자주 쓰이는 둘이 **객체 리터럴**과 **구조 분해**다. 문법책을 앞에서부터 읽는 대신 "Swift에 없는 것"만 골라 익히고 프로젝트로 돌아온다.

## 핵심 정리

### 객체 리터럴 `{ }` — JS의 절반

`{ }`는 그 자리에서 객체를 만드는 문법이다. 클래스·struct 선언이 필요 없다.

```js
const obj = { error: 'markets is required', status: 400 };
obj.error       // 점 표기 — 이름이 유효한 식별자일 때
obj['error']    // 대괄호 표기 — 키에 공백·하이픈이 있거나 키가 런타임에 정해질 때
const key = 'error';
obj[key]        // 변수로 접근하려면 대괄호여야 한다
```

- Swift에 대응물이 없다. 가장 가까운 건 딕셔너리 `["error": "..."]`인데, **JS 객체는 딕셔너리이자 struct**다 — 둘이 하나로 통합돼 있다. 그래서 JSON과 모양이 똑같고 `JSON.stringify(obj)`가 그대로 `{"error":"..."}`가 된다.
- 속성은 **언제든 추가·삭제**할 수 있다. `obj.color = 'black'`, `delete obj.a`.
- **객체는 참조 타입.** 내용이 같아도 다른 객체면 `===`가 `false`다. 같은 참조일 때만 `true`.
  ```js
  ({ name: 'apple' }) === ({ name: 'apple' })   // false
  ```
- 함수에 옵션을 넘길 때 Swift처럼 파라미터를 여러 개 두는 대신 **객체 하나로 묶어 넘기는 게 JS 관례**다: `fetch(url, { next: { revalidate: 5 } })`.

### 구조 분해(destructuring) — 객체에서 필요한 것만 꺼내기

```js
const url = new URL(request.url);
const searchParams = url.searchParams;    // 이 두 줄이
const { searchParams } = new URL(request.url);   // 이 한 줄과 같다
```

"객체에서 그 이름의 속성을 꺼내 같은 이름의 변수로 만든다". 자주 쓰는 변형:

```js
const { a, b } = obj;                  // 여러 개
const { p: foo } = { p: 42 };          // 이름 바꿔 받기 → foo = 42
const { a = 10 } = {};                 // 기본값 (속성이 undefined일 때만 적용, null이면 적용 안 됨)
const { a, ...others } = { a:1, b:2 }; // 나머지 모으기 → others = { b: 2 }
function userId({ id }) { return id; } // 함수 파라미터에서 바로 분해
const [first, , third] = [1, 2, 3];    // 배열도 됨 (자리로 매칭, 건너뛰기 가능)
```

`import { getTickers } from '...'`의 중괄호도 같은 발상(모듈에서 이름 골라 꺼내기)이지만 문법상 별개다.

### truthy / falsy

`if (!markets)`가 성립하는 근거. **falsy는 6개뿐**이고 나머지는 전부 truthy다.

```
false · 0 · "" · null · undefined · NaN
```

`!`는 값을 boolean으로 바꿔 뒤집는다. `searchParams.get()`의 반환은 `string | null`이지 boolean이 아니다 — `!`가 변환하는 것이다. Swift의 `x == nil`보다 넓게 잡아서, 쿼리스트링이 `?markets=`처럼 값 없이 온 경우(빈 문자열)까지 한 번에 막아준다.

### 고차함수 → [고차함수와 배열 메서드](%EA%B3%A0%EC%B0%A8%ED%95%A8%EC%88%98%EC%99%80%20%EB%B0%B0%EC%97%B4%20%EB%A9%94%EC%84%9C%EB%93%9C.md)

함수를 받거나 돌려주는 함수다. 짧은 코드가 좋은 건 **부품이 적어서**이고, 체인이 길어지면 중간에 이름을 붙여 끊는다. (2026-09-23 150줄을 넘어 별도 노트로 분리)

### 그 밖에 Swift와 다른 것

| 개념 | 요점 |
|---|---|
| `===` vs `==` | **항상 `===`.** `==`는 타입을 멋대로 변환해 `0 == ''`가 `true`가 된다 |
| `new` | 클래스 인스턴스를 만들 땐 반드시 `new URL(...)`. Swift처럼 생략 불가. 반면 `NextResponse.json(...)`처럼 점 찍고 부르는 건 static 메서드라 `new`가 없다 |
| `extends` | **상속**이다. Swift `class A: B`에 해당. Swift의 `extension`(기존 타입에 메서드 덧붙이기)과는 전혀 다르고, JS엔 `extension`에 해당하는 문법이 없다 |
| `?.` `??` | Swift와 사실상 동일 |
| 배열 메서드 | `map` `filter` `find` `reduce` — Swift와 이름·개념이 거의 같다. `join(',')`은 Swift `joined(separator:)`, `split(',')`은 그 반대 |
| `this`·프로토타입 | React 함수형 컴포넌트만 쓰면 거의 안 만난다. **지금은 건너뛴다** |

`bigint` 나눗셈·`number`와의 경계는 [bigint와 정수 연산](bigint%EC%99%80%20%EC%A0%95%EC%88%98%20%EC%97%B0%EC%82%B0.md)으로 분리했다 (2026-09-16).

## 기록

### 2026-12-09: 정의와 부르기, return 객체의 메서드, 두 시점 (MyCryptoDiary #22)

- 정의와 부르기: `seed(initial) {`는 정의(괄호 뒤에 `{`)이고 `store.seed(값);`은 부르기다. 둘이 닮아 헷갈려서 구현 쪽 파라미터에도 타입을 적기로 했다 (`8484ba5`)
- `tickerStore.seed`가 어디서 오는지 검색으로 혼자 찾았다. `createTickerStore`가 돌려준 객체 안의 메서드다. 함수가 객체를 `return`하면 그 객체의 메서드를 밖에서 `store.seed`처럼 부른다 (`db56eca`)
- `handlers`: connection이 `handlers.onTicker`를 부르면 store 안의 함수 몸통이 실행된다. `console.log`로 확인했다. `[connection] onmessage` 바로 다음 줄에 `[store] onTicker`가 찍힌다. 함수를 값으로 넘겨 두면 받은 쪽이 나중에 부른다
- 아직 남은 어려움: `createX`는 한 번 돌고 return하고 끝나는 「준비할 때」, 그 뒤 `onmessage`, `flush`, `subscribe`가 따로 불리는 「사건이 생길 때」로 한 함수가 두 시점에 나뉘어 도는 것. 코드 위에서 아래로 읽으면 한 번에 도는 것처럼 보인다
- 근거: MyCryptoDiary `src/entities/market/api/tickerConnection.ts`, `src/entities/market/model/tickerStore.ts`, PR #77

### 2026-12-06 — `in`은 물려받은 키도 본다 (MyCryptoDiary #40)

- 증상: 주소에 `?range=toString`을 넣으면 거래소가 500으로 끝났다. `?range=aa`는 `day`로 바뀌어 멀쩡했다
- 객체에서 키를 찾을 때 JS는 내가 적은 키를 먼저 보고, 없으면 모든 객체가 공유하는 부모(프로토타입)에서 찾는다. `toString`, `constructor`는 부모에 있어서 `{}`에도 있다. `aa`는 어디에도 없어서 `undefined`다
- 그래서 `'toString' in CANDLE_RANGES`는 `true`다. 꺼내면 설정 객체 대신 함수가 나오고, 함수에는 `path`, `count`가 없어 둘 다 `undefined`가 된다. 업비트 주소가 `candles/undefined`가 되어 404, `getCandles`가 throw했다
- 「내가 적은 키인가」는 `Object.hasOwn(obj, key)`로 묻는다. 처음에 `Object.hasOwn({ value }, 'toString')`으로 써서 모든 값이 `false`가 됐다. 두 칸이 「어느 객체에서」, 「어떤 이름을」이라는 것을 보고 `Object.hasOwn(CANDLE_RANGES, value)`로 고쳤다
- 서버 컴포넌트에서 도는 코드에는 브라우저 DevTools의 `debugger`가 걸리지 않는다. `console.log`는 `npm run dev` 터미널에 나오고, 멈추려면 `next dev --inspect`와 `chrome://inspect`를 쓴다
- 근거: MyCryptoDiary `efca5ee`, 테스트 `8c1ce82`(`candleRange.test.ts`), PR #41

### 2026-12-04 — 빈 객체는 truthy, `const` 객체도 안은 바뀐다 (MyCryptoDiary #20)

- `if (!batch) return`으로 빈 보관함을 거르려 했지만 `{}`는 truthy라 `!{}`는 `false`다. 비었는지는 `Object.keys(batch).length === 0`으로 본다. Swift에서 빈 딕셔너리가 `nil`이 아니라 `isEmpty`로 보는 것과 같다.
- `const pending = {}`에 `pending[code] = next`는 된다. `const`는 이름이 다른 상자를 가리키지 못하게 할 뿐 상자 안은 막지 않는다. `pending = {}`로 바꿔 끼우려면 `let`. Swift Dictionary는 값 타입이라 넣으려면 `var`인 것과 반대라서 헷갈렸다.
- 근거: `49ff305`

### 2026-09-09 — `SyntaxError`는 원인보다 뒤에서 터진다

- 맥락: [약국맵](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%EC%95%BD%EA%B5%AD%EB%A7%B5/README.md) [실습 3-A](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/%EC%95%BD%EA%B5%AD%EB%A7%B5/%EC%8B%A4%EC%8A%B5%203-A%20%E2%80%94%20Fastify%20%ED%94%84%EB%A1%9D%EC%8B%9C%202026-09-09.md). `async () = {`처럼 화살표의 `>`를 빠뜨렸다
- 배운 것:
  - 에러는 **6번 줄(`return { ok: true };`)**을 가리켰지만 범인은 **5번 줄**이었다. 파서가 `() = {`를 "대입인가 보다" 하고 넘어갔다가 `return`을 만나서야 멈춘 것
  - **`SyntaxError`가 뜨면 가리킨 줄과 그 위 한두 줄을 같이 본다.** 런타임 에러(`TypeError` 등)는 반대로 가리킨 자리가 대체로 범인이다
  - 에러가 잡히는 층이 다르다: **읽다가**(`SyntaxError` — 실행조차 안 됨) / **실행 중**(`ERR_ASSERTION` 같은 값 위반) / **원격 서버가**(잘못된 값을 보냈을 때). 어느 층에서 났는지가 어디를 봐야 하는지를 정한다
- 근거: `pharmacy-map` `9cad2bd` 작업 중 재현

### 2026-09-04 — 소수 문자열을 정수로 (MyCryptoDiary D4 블록 5a)

맥락: `"0.001"` → `100000n` 변환 함수(`shared/lib/toScaleBigInt.ts`). `parseFloat`을 쓰면 안 되는 이유는 [수 표현](../../CS/%EC%BB%B4%ED%93%A8%ED%84%B0%EA%B5%AC%EC%A1%B0/%EC%BB%B4%ED%93%A8%ED%84%B0%EC%9D%98%20%EC%88%98%20%ED%91%9C%ED%98%84.md) 참조.

`for` + `flag` + `count`로 30줄을 쓴 뒤 `split`·`padEnd`로 **6줄**로 줄였다. 그 과정에서 얻은 것:

- **`split('.')`은 배열을 돌려준다.** `value.split('.')[0]`처럼 바로 `[0]`을 붙이면 그 자리에서 소수부가 버려지고, 이후 `[0]`·`[1]`은 **문자열의 글자**를 꺼내게 된다(`"1"[1]` → `undefined`). 배열 인덱싱과 문자열 인덱싱이 문법이 같아서 헷갈린다.
- **점이 없으면 `split` 결과에 1번 칸이 없다.** `?? ''`로 막는다.
- 인자로 받은 `scale`을 쓰지 않고 `8`을 하드코딩하면 **시그니처가 거짓말**을 한다. `tsc`는 잡지 못한다.

그리고 "짧은 코드 = 읽기 어려움"이 아니라는 것(위 절). 다만 **`split`/`padEnd`는 고차함수가 아니다** — 용어를 정정했다.

### 2026-08-18 — 업비트 route handler를 쓰다가

- 맥락: [MyCryptoDiary](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/MyCryptoDiary/README.md) D1 업비트 연동 ([작업 기록](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/MyCryptoDiary/%EB%AA%A8%EC%9D%98%ED%88%AC%EC%9E%90%20%EC%A0%84%ED%99%98%20D1%202026-08-16.md)). `app/api/upbit/ticker/route.ts`를 쓰면서 문법이 막혔다.
- 배운 것:
  - `const { searchParams } = new URL(request.url)` — **이미 쓰고 있었는데 구조 분해인 줄 몰랐다.** 뜻을 알고 나니 `import { }`와 옵션 객체 전달이 한 덩어리로 이해됨.
  - `NextResponse.json({ error: 'markets is required' }, { status: 400 })`의 `{ }`가 객체 리터럴. 인자 두 개가 각각 "본문"과 "옵션"이고, 옵션을 객체로 넘기는 게 JS 관례라는 것.
  - `searchParams.get()`은 boolean이 아니라 `string | null`. `if (!markets)`의 `!`가 truthy/falsy 변환을 하는 것이었다.
  - `.d.ts`를 열어 `export declare class NextResponse extends Response`를 읽고 `extends`를 Swift `extension`으로 오해 → 상속임을 정정.
- 실제로 막힌 원인(문법과 무관): 코드가 `searchParams.get('market')`인데 curl은 `?markets=`로 보내 이름이 어긋나 400이 났다. **쿼리 파라미터 이름은 코드와 호출부가 정확히 같아야 한다.**
- 근거: 커밋 `2551b96`, `app/api/upbit/ticker/route.ts`

## 참고 자료

- [MDN — Working with objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects) — 객체 리터럴, 점/대괄호 접근, 속성 추가·삭제, 참조 타입 (2026-08-18 확인)
- [MDN — Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) — 이름 바꾸기·기본값·중첩·rest·함수 파라미터 분해 (2026-08-18 확인)
- [MDN — JavaScript 모듈 가이드](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) — [모듈 시스템](JavaScript%20%EB%AA%A8%EB%93%88%20%EC%8B%9C%EC%8A%A4%ED%85%9C.md) 쪽과 이어짐 (2026-08-16 확인)
