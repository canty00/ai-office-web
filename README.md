# ai-office-web

재남님 전용 **AI 비서실**(피클 · 메타 뮤즈 · 재남님 3인 웹 회의실)의 정적 프런트엔드.
파일 세 개(`index.html`, `config.js`, `README.md`)뿐이며 GitHub Pages(Public 저장소)에 그대로 올려 쓴다.

- 비밀값은 전혀 없다. `config.js`에는 Render에 배포한 릴레이 주소(`RELAY_URL`)만 적는다.
- 세션 토큰은 `sessionStorage`에만 보관한다(탭을 닫으면 사라짐).
- 390px 모바일 기준으로 만들었고, 라이트/다크 모드(`prefers-color-scheme`)에 맞춰 바뀐다.
- 카톡 스타일: 나(오른쪽 노랑 `#FEE500`) / 피클 AI(왼쪽 민트) / 메타 뮤즈(왼쪽 연보라).

## 설정

`config.js`:

```js
window.AI_OFFICE_CONFIG = { RELAY_URL: "https://ai-office-relay.onrender.com" };
```

- 끝에 `/`는 넣지 않는다.
- 비어 있으면 로그인 화면에 "config.js의 RELAY_URL이 비어 있어요" 안내가 뜬다.

## GitHub Pages 배포

1. 공개 저장소 `ai-office-web`에 `index.html`, `config.js`, `README.md`를 올린다.
2. 저장소 **Settings → Pages → Build and deployment**: Source `Deploy from a branch`, Branch `main` / `/ (root)` 저장.
3. 잠시 뒤 `https://<github-아이디>.github.io/ai-office-web/` 로 열린다. (저장소 이름을 `<github-아이디>.github.io`로 만들면 `https://<아이디>.github.io/`가 된다.)
4. 릴레이(Render)의 `ALLOWED_ORIGINS`에 **출처(origin)** 를 넣는다. 프로젝트 페이지도 출처에는 저장소 이름이 없다:
   `https://<github-아이디>.github.io`

## 화면 구성

- **로그인 화면**: 비밀번호 입력 → `POST /api/auth/login` → 받은 세션 토큰을 `sessionStorage`에 저장. 잘못된 비밀번호(401)는 "비밀번호가 올바르지 않아요."로 표시. 사용 중에 피드 요청이 401이면 토큰을 지우고 로그인 화면으로 돌아간다("세션이 만료됐어요…").
- **상단 상태 표시줄**: 대기 중인 몫에 따라 `다음 답변을 기다려요` / `피클AI에게 전달 중` / `메타 뮤즈에게 전달 중` / `피클AI · 메타 뮤즈에게 전달 중`, 오른쪽에 마지막 확인 시각. 연결이 끊기면 빨간 점과 "연결이 끊겼어요 · 다시 시도 중".
- **말풍선**: 내 메시지(오른쪽 노랑), 피클 AI(왼쪽 민트), 메타 뮤즈(왼쪽 연보라). 답변 전에는 점 세 개가 움직이는 "답변 작성 중" 말풍선이 보인다.
- **자동 회의**: 회의 주제는 내 말풍선으로, 각 턴은 `회의 2/4` 배지가 붙은 AI 말풍선으로 표시된다. `[자동 회의 n/N] 주제` 머리말과 `(직전 의견)` 인용은 말풍선 안의 접고 펼치는 `<details>`("주제: … · 직전 의견 보기")에 접혀 있다.
- **입력창**: 대상 선택(뮤즈에게 / 피클에게 / 자동 회의). '자동 회의'를 고르면 `4턴 / 6턴 / 8턴` 알약이 나타나고 기본은 4턴이다. 데스크톱(폭 700px 이상)에서는 Enter로 전송, Shift+Enter는 줄바꿈.
- **피드 동기화**: 26초(25~28초 범위)마다 `GET /api/agent-chat/feed`를 다시 읽는다. 탭이 다시 보이거나 네트워크가 돌아오면 즉시 한 번 동기화한다.
- **화면 표시 확인(ack)**: 화면에 표시된 완료 항목은 `POST /api/muse-chat/ack`로 알려 줘서, 릴레이가 오래된 항목을 정리할 수 있게 한다.

## API 호출

| 시점 | 요청 |
|---|---|
| 로그인 | `POST /api/auth/login` `{password}` |
| 피드 동기화(26초) | `GET /api/agent-chat/feed` |
| 전송 | `POST /api/agent-chat/send` `{message, target, meeting_turns?}` |
| 표시 완료 | `POST /api/muse-chat/ack` `{id}` |

모든 요청(로그인 제외)에 `Authorization: Bearer <세션 토큰>` 헤더를 붙인다.

## 로컬에서 확인

정적 파일이므로 아무 정적 서버로 열면 된다. 단, 릴레이의 `ALLOWED_ORIGINS`에 그 출처를 넣어야 한다.

```bash
cd ai-office-web
python3 -m http.server 3000
# http://localhost:3000 → config.js의 RELAY_URL을 로컬 릴레이(예: http://127.0.0.1:8000)로
# 릴레이 ALLOWED_ORIGINS=http://localhost:3000
```
