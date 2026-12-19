우리 마을 이장님은 엄태구 🏡

엄태구 팬 페이지 **@sonyeon_taegoo** 의 인터랙티브 마을 웹사이트입니다.

- 주소: https://yzk9f8dww7-ops.github.io/taegoo-village/
- 이장님(엄태구)에게 인사 · 하트 · 아바라 조공(하루 5잔) · 마을 게시판 · 빨간 우체통 편지 · 전광판 사진첩 · 태구극장 · 오늘의 추천작 · 🎁 선물상자 · 🕹️ 태구 오락실(엄태구 카드 짝 맞추기 4×4/4×8)
- 오락실 최고 기록은 브라우저 localStorage(`taegu-village.arcade.best.v1.4x4` / `.4x8`)에 모드별로 저장됩니다(웹·미니앱 동일 키).
- 모바일/데스크톱 브라우저에서 바로 열립니다. 마을 게시판 · 댓글/대댓글 · 빨간 우체통 편지 · 하트/아바라 누적 · 접속 중인 주민 캐릭터는 **Firebase Realtime Database**(무료 Spark 요금제, asia-southeast1)로 모든 방문자가 실시간으로 함께 봅니다. 연결이 끊기면 그 브라우저(localStorage)로 자동 대체됩니다.

### 실시간 공유 (Firebase)
- 프로젝트: `taegoo-village` (Spark 무료) · 웹 앱 `taegoo-village-web`
- DB 주소: https://taegoo-village-default-rtdb.asia-southeast1.firebasedatabase.app
- 보안 규칙: `village` 아래만 읽기/쓰기 허용 (그 밖의 경로는 거부)
- 데이터 경로
  - `village/stats` — `hearts`, `abara` 누적 (transaction 으로 증가)
  - `village/board/{id}` — 글 + `comments/{commentId}` (댓글·대댓글)
  - `village/letters/{id}` — 편지
  - `village/presence/{sessionId}` — 접속 중인 주민 위치 (창을 닫으면 onDisconnect 로 삭제, 30초 넘게 조용하면 화면에서 숨김)
- 아바라 하루 5잔 제한은 각자 브라우저(localStorage) 기준, 누적 잔 수만 마을 전체 합산입니다.

팬 페이지: https://www.instagram.com/sonyeon_taegoo/
