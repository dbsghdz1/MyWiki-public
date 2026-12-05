---
type: study
area: CS
audience: me
status: active
created: 2026-12-05
updated: 2026-12-06
summary: "소켓은 OS가 주는 통신 창구다. 연결은 OS가 맺고 프로그램은 꺼내 가서 바이트를 쓰고 읽으며, HTTP와 WebSocket은 그 위의 약속이다"
aliases: [소켓, socket, 웹소켓, WebSocket, nc, netcat, accept, listen, Recv-Q, Upgrade, 101 Switching Protocols, 폴링, polling]
projects:
  - "MyCryptoDiary"
---

# 소켓과 WebSocket

**소켓은 OS가 프로그램에게 주는 통신 창구다.** 연결을 맺고 바이트를 실어 나르는 건 OS가 하고, 프로그램은 창구에 쓰고 읽기만 한다. HTTP와 WebSocket은 그 바이트를 어떻게 읽을지 정한 약속이다.

## 핵심 정리

- **연결은 OS가 맺고, 꺼내 가는 건 프로그램이다.** `listen` 중인 소켓이 있으면 OS가 3-way로 연결을 맺어 대기 줄에 둔다. 프로그램이 `accept`로 꺼내 가야 그 연결 전용 소켓이 새로 생긴다. 기다리는 소켓은 그대로 남아 다음 손님을 기다린다.
- **기다리는 소켓이 없으면 OS가 거절한다** (`Connection refused`). 이때는 HTTP가 한 바이트도 못 가서 상태 코드도 없다.
- **연결 하나는 끝이 둘, 소켓도 둘이다.** `lsof`에 ESTABLISHED 두 줄이 화살표 방향만 반대로 나온다. 연결은 `내 IP:포트 ↔ 상대 IP:포트` 네 값으로 갈린다. 서버 포트(9999)는 고정이고 손님 포트(49628 등)는 OS가 그때그때 빌려준다.
- **읽지 않은 바이트는 OS 안에 쌓인다.** `netstat`의 `Recv-Q`가 그 양이고 단위는 바이트다(`안녕`과 엔터면 7). `lsof`는 프로그램이 든 소켓만, `netstat`은 주인 없는 소켓까지 보여 준다.
- **소켓은 글자를 모른다.** 바이트만 나르고 글자로 읽는 건 프로그램이다(`Buffer.toString()`, `Blob.text()`). TCP는 경계 없는 바이트 흐름이라 두 번 보낸 것이 한 번에 올 수 있다.
- **HTTP는 소켓 연결 위의 약속이다.** 연결이 먼저이고, 그다음 `GET / HTTP/1.1`과 헤더를 쓴다. 응답은 `HTTP/1.1 200 OK`, 헤더, 빈 줄, 본문 순서다. **상태 코드는 연결이 아니라 그 위 요청의 결과다.**
- **WebSocket도 HTTP로 시작해서 같은 소켓에서 약속만 바꾼다.** `GET`에 `Connection: Upgrade`, `Upgrade: websocket`을 달아 보내고, 서버가 `101 Switching Protocols`로 답하면 그때부터 양쪽 다 아무 때나 보낸다. 메시지마다 덩어리를 나누고 text 또는 binary 딱지를 붙인다.
- **폴링은 묻는 간격만큼 늦고 헤더를 매번 다시 보낸다.** WebSocket은 바뀌는 순간 서버가 보낸다. 대신 서버는 손님마다 소켓을 하나씩 들고 있어야 한다.

## 기록

### 2026-12-05: 소켓은 무엇이고, 브라우저는 그 위에서 어떻게 이야기하나

- 궁금했던 것: 소켓을 공부하고 싶어서 블로그 글을 하나 주고 오류를 걸러 개념부터 달라고 했다. 이어서 「소켓을 아예 모른다고 생각하고 실습과 함께」 다시 요청했다. 맥락은 [MyCryptoDiary](../../../../%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%EA%B0%9C%EC%9D%B8/MyCryptoDiary/README.md) 거래소가 업비트 WebSocket으로 시세를 받는 것이다.
- 파고든 길: 프로젝트 밖 연습 폴더의 `server.js`와 터미널 세 개(A 기다리는 쪽, B와 D 거는 쪽, C 관찰)로 실습 8개를 했다.

| 실습 | 한 것 | 본 것 |
|---|---|---|
| 1 | `nc -l 9999`와 `nc -v 127.0.0.1 9999` | 글자가 양쪽으로 간다. 기다리는 쪽을 끄고 걸면 `Connection refused` |
| 2 | `lsof -nP -iTCP:9999` | 기다리기만 하면 LISTEN 1줄, 이어지면 3줄. 기다리는 nc가 3번(LISTEN)과 4번(새 연결) 소켓을 둘 다 든다 |
| 2 덤 | 기다리는 nc 하나에 손님 둘(B, D) | D도 `succeeded!`인데 글자가 안 뜬다. `netstat`의 Recv-Q가 10(`테스트`와 엔터), `abc`를 더 치자 14 |
| 3 | Node `net.createServer`로 만든 server.js | B와 D를 둘 다 받고 Recv-Q는 0. 데이터는 `<Buffer ec 95 88 eb 85 95 0a>` |
| 4 | `bytes.toString()` | 바이트가 `안녕`이 된다 |
| 5 | 브라우저로 `http://localhost:9999` | 서버 화면에 `GET / HTTP/1.1`과 헤더, 브라우저는 응답을 기다리며 계속 로딩 |
| 6 | `socket.write`로 `200 OK`, `Content-Length: 6`, 본문 `안녕` | 브라우저에 `안녕`. 처음엔 `ECONNRESET`으로 서버 전체가 꺼져 `socket.on('error')`를 달았다 |
| 7 | 콘솔에서 `new WebSocket('ws://localhost:9999')` | 서버에 `GET`과 `Upgrade: websocket`, `Sec-WebSocket-Key`. 서버가 200을 보내서 실패 |
| 8 | 거래소 화면 DevTools Network의 WS | `101 Switching Protocols`, 위로 구독 메시지 한 번, 아래로 시세가 계속(binary) |

- 예측과 결과:
  - 「소켓은 1:1이라 D가 안 뜬다」 → 틀렸다. 연결 하나가 1:1인 건 맞지만 기다리는 소켓 하나에서 연결은 여럿 나온다. D가 안 뜬 건 `nc -l`이 손님을 한 명만 꺼내 가는 프로그램이라서다. 같은 자리에 server.js를 두자 둘 다 떴다.
  - 「server.js 화면에 `안녕`이 찍힌다」 → `<Buffer ...>`가 찍혔다. 글자로 읽는 건 프로그램 몫이다.
  - 「WebSocket으로 걸면 9999번 손님이라고 찍힌다」 → 49628이 찍혔다. 9999는 서버 자기 번호다.
  - 맞힌 것: Recv-Q는 바이트로 쌓인다, WebSocket도 HTTP 모양으로 시작한다, 업비트 시세는 바이너리로 오고 우리가 바꿔 쓴다.
- 알게 된 것:
  - OS와 프로그램의 일 나누기:

```
          OS                                프로그램 (nc, server.js, 브라우저)
연결      3-way로 맺기, 4-way로 끊기          listen, connect 부탁
보내기    상대 OS까지 실어 나르기             write
받기      도착한 바이트를 Recv-Q에 두기        read로 꺼내서 쓰기
```

  - 브라우저(크롬이라는 프로그램)도 OS에게 소켓을 받아 쓴다. 소켓을 직접 못 여는 건 웹 페이지 안의 JS라서, 페이지 JS에는 `WebSocket`이 따로 있다.
  - 주소창 엔터부터 화면까지: DNS → TCP 연결(443) → TLS → `GET` → `200 OK`와 `Content-Type` → 브라우저가 UTF-8로 읽어 표시. API 주소를 쳤을 때 JSON이 보이는 것도 같은 길이고, 본문과 `Content-Type`만 다르다.
  - 업비트는 JSON 글자를 binary 딱지로 보낸다(Blob 996바이트, `.text()`로 풀면 `{"type":"ticker",...}`). `MarketTicker.tsx`의 `JSON.parse(await event.data.text())`가 실습 4의 `toString()`과 같은 일이다. 왜 binary인지는 업비트가 밝히지 않아 짐작만 했다(text 딱지는 받는 쪽이 UTF-8 검사를 해야 한다).
  - 비트코인 하나만 구독해도 5초에 메시지가 45개 왔다. 1초 폴링이면 9번 바뀌는 동안 1번만 본다.
  - Node 소켓에 `error`를 받는 함수가 없으면 손님 하나의 RST(`ECONNRESET`)로 서버 전체가 꺼진다. curl은 연결을 정중하게 닫아서 이 문제를 못 잡았다.
- 블로그 글에서 고친 것: 흐름(socket, bind, listen, accept, connect, read, write, close)은 맞고 네 군데가 원전과 다르다.
  - 「accept()가 3-way 핸드셰이크를 한다」 → 3-way는 커널이 하고, accept는 다 맺어진 연결을 꺼내 새 소켓을 준다. 실습 2의 D가 증거다(꺼내 가지 않았는데 `succeeded!`).
  - 「listen()으로 동시에 처리할 연결 수를 정한다」 → backlog는 맺어졌지만 아직 꺼내 가지 않은 연결의 대기 줄 길이다.
  - 「패킷 단위로 전송된다」 → TCP 소켓은 경계 없는 바이트 흐름이라 write 한 번이 read 한 번과 맞지 않는다.
  - 「핸드셰이크로 안정적인 연결이 만들어진다」 → 핸드셰이크는 번호를 맞추는 인사이고, 안정성은 번호와 ACK, 재전송이 만든다.
- 끝나고 확인 질문 5개에서 드러난 약한 곳:
  1. **연결과 그 위의 결과를 섞는다 (세 번 나왔다).** 「200이면 연결된 것」, 서버를 껐는데 「404」, 「101이면 연결이 된다」. 상태 코드는 연결이 끝난 뒤 그 위 요청의 결과다. 연결이 실패하면 상태 코드 없이 「연결 거부」 화면이 뜬다.
  2. **바이트와 글자.** 「스트링이냐 UTF냐」를 둘 중 하나로 봤다. UTF-8 규칙으로 바이트를 읽은 결과가 문자열이다. 「바이너리는 알아볼 수 없는 데이터」도 아니었다. 내용은 JSON 글자였고 딱지만 binary였다.
  3. 어느 쪽 번호인가: 서버 9999와 손님 49628을 섞었다.
  4. 폴링이 늦는 주된 이유를 데이터 크기로 봤다. 더 큰 이유는 묻는 간격이다.
  - 처음엔 헤맸지만 잡힌 것: OS와 프로그램의 일 나누기. 질문 3에서 Recv-Q와 읽기를 정확히 설명했다.
- 스스로 다시 물어볼 질문: 「연결 거부 화면과 404 화면은 각각 어디까지 간 걸까?」, 「`안녕`은 왜 6바이트일까?」, 「연결 하나를 가르는 값 네 개는?」
- 근거: 이 세션 실측(`lsof`, `netstat`, `curl -v`, Node `WebSocket`으로 업비트 구독), MyCryptoDiary `src/widgets/market-ticker/ui/MarketTicker.tsx`(25줄 `new WebSocket`, 28줄 `socket.send`, 36줄 `onmessage`, 49줄 `close`), `src/widgets/market-list/ui/MarketList.tsx` 40줄
- 이어지는 노트: [포트와 localhost](%ED%8F%AC%ED%8A%B8%EC%99%80%20localhost.md), [TCP 연결의 상태](TCP%20%EC%97%B0%EA%B2%B0%EC%9D%98%20%EC%83%81%ED%83%9C.md), [서버 상태와 TanStack Query](../../JS/React/%EC%84%9C%EB%B2%84%20%EC%83%81%ED%83%9C%EC%99%80%20TanStack%20Query.md)(같은 날 WebSocket 주인이 둘인 것, #22), [비동기와 Promise](../../JS/%EC%96%B8%EC%96%B4/%EB%B9%84%EB%8F%99%EA%B8%B0%EC%99%80%20Promise.md)(`Blob.text()`도 Promise). TLS 관찰은 [HTTP와 TCP/IP의 역할](HTTP%EC%99%80%20TCP-IP%EC%9D%98%20%EC%97%AD%ED%95%A0.md)의 같은 날 기록에 있다.
- 출처: Claude 대화, 2026-12-05

## 더 알아보면 좋은 것

- **인코딩**: 유니코드 번호와 UTF-8 바이트. 옛날부터 잘 안 잡히던 것이라 다음 CS 공부 때 본다. 이날 본 값: `안` = U+C548(50504) = `ec 95 88`, 같은 바이트를 windows-1252로 읽으면 `ì•ˆë…•`.
- **TCP와 UDP를 어디에 왜 쓰나**: 웹, API, WebSocket, DB는 TCP이고 DNS, 영상 통화, 게임, HTTP/3는 UDP다. 이날 본 것: 아무도 없는 포트에 UDP로 보내면 `succeeded!`, TCP는 `Connection refused`.
- **TLS 깊게**: 인증서 사슬과 열쇠를 만드는 방법.
- **쿠키와 토큰**: 토큰은 내용물, 쿠키는 봉투다. Clerk는 수명 60초짜리 JWT를 `__session` 쿠키에 담는다. 쿠키가 실려 가도 통과 여부는 서버가 토큰의 만료 시각을 보고 정한다 → [토큰 인증과 키 관리](../%EB%B3%B4%EC%95%88/%ED%86%A0%ED%81%B0%20%EC%9D%B8%EC%A6%9D%EA%B3%BC%20%ED%82%A4%20%EA%B4%80%EB%A6%AC.md), [세션 기반 인증](../%EB%B3%B4%EC%95%88/%EC%84%B8%EC%85%98%20%EA%B8%B0%EB%B0%98%20%EC%9D%B8%EC%A6%9D.md)

## 참고 자료

- [adjh54: 소켓 통신 이해하기](https://adjh54.tistory.com/516): 출발점이 된 블로그 글. 함수 흐름은 맞고 위 「블로그 글에서 고친 것」 네 군데가 원전과 다르다 (2026-12-06 확인)
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/): socket, bind, listen, accept, connect를 C 코드로 하나씩 보여 주는 고전. 이날 nc와 Node로 본 순서의 원전 (2026-12-06 확인)
- [Node.js net 문서](https://nodejs.org/api/net.html): `net.createServer`와 `'connection'`, `'data'`, `'error'` 이벤트. server.js가 쓴 API (2026-12-06 확인)
- [RFC 6455 The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455): §1.3 여는 인사(Upgrade, 101, Sec-WebSocket-Accept), §5.2 프레임 머리와 opcode(text 1, binary 2) (2026-12-06 확인)
- [MDN: Writing WebSocket servers](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_servers): 서버가 101과 Sec-WebSocket-Accept를 어떻게 만드는지. 실습 7에서 못 한 단계 (2026-12-06 확인)
