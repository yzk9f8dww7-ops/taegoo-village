우리 마을 이장님은 엄태구 🏡

엄태구 팬 페이지 **@sonyeon_taegoo** 의 인터랙티브 마을 웹사이트입니다.

- 주소: https://yzk9f8dww7-ops.github.io/taegoo-village/
- 이장님(엄태구)에게 인사 · 하트 · 아바라 조공(하루 5잔) · 마을 게시판 · 빨간 우체통 편지 · 전광판 사진첩 · 태구극장 · 오늘의 추천작 · 🎁 선물상자 · 🕹️ 태구 오락실(엄태구 카드 짝 맞추기 4×4/4×8 · 민철이의 아바라 받기 + 🏆 실시간 랭킹판) · 🎄 응원 트리(소원등)
- 오락실 최고 기록은 브라우저 localStorage(`taegu-village.arcade.best.v1.4x4` / `.4x8` / `.dodge`)에 모드별로 저장됩니다(웹·미니앱 동일 키).
- 🏆 오락실 랭킹판: 게임 클리어/오버 화면에서 닉네임으로 `🏆 랭킹 등록`(한 판에 한 번). 게임별 탭 `아바라 받기`(점수 높은 순) / `짝 맞추기 4×4` / `짝 맞추기 4×8`(시간 짧은 순, 동률이면 시도 적은 순) TOP 10, 1~3위 메달·닉네임·점수/시간·날짜 표시. 관리자(비번 3515)는 잘못된 기록을 삭제할 수 있습니다.
- 🎄 응원 트리: 마을 광장 북쪽 · 아바라 가게 앞. 응원을 하나 걸 때마다 트리 전구/오너먼트(⭐/💖/🧋/🎄)가 아래 1단부터 하나씩 켜지고(최대 30개), 이름표 `🎄 응원 트리 (N)`·`지금 N개의 불빛이 켜졌어요` 배지, 밤에는 `NIGHT_LIGHTS`의 황금·분홍·파랑 불빛이 함께 반짝입니다. 80자 응원 한 줄 + 4자리 삭제 비번(선택), 작성자 비번 또는 관리자(3515) 삭제.
- 모바일/데스크톱 브라우저에서 바로 열립니다. 마을 게시판 · 댓글/대댓글 · 빨간 우체통 편지 · 하트/아바라 누적 · 🏆 오락실 랭킹 · 🎄 응원 트리 · 접속 중인 주민 캐릭터는 **Firebase Realtime Database**(무료 Spark 요금제, asia-southeast1)로 모든 방문자가 실시간으로 함께 봅니다. 연결이 끊기면 그 브라우저(localStorage)로 자동 대체됩니다.

### 실시간 공유 (Firebase)
- 프로젝트: `taegoo-village` (Spark 무료) · 웹 앱 `taegoo-village-web`
- DB 주소: https://taegoo-village-default-rtdb.asia-southeast1.firebasedatabase.app
- 보안 규칙: `village` 아래만 읽기/쓰기 허용 (그 밖의 경로는 거부)
- 데이터 경로
  - `village/stats` — `hearts`, `abara` 누적 (transaction 으로 증가)
  - `village/board/{id}` — 글 + `comments/{commentId}` (댓글·대댓글)
  - `village/letters/{id}` — 편지
  - `village/presence/{sessionId}` — 접속 중인 주민 위치 (창을 닫으면 onDisconnect 로 삭제, 30초 넘게 조용하면 화면에서 숨김)
  - `village/arcadeRankings/{dodge|card_4x4|card_4x8}/{id}` — 오락실 랭킹 `{id, nick, score}`(아바라 받기) / `{id, nick, time, tries}`(짝 맞추기 ms·시도) + `ts`. 앱에서는 TOP 10만 표시
  - `village/wishTree/{id}` — 응원 불빛 `{id, nick, text, icon, ts, pw}` (icon: ⭐·💖·🧋·🎄, pw: 4자리 해시 또는 null)
- 연결이 안 되거나 피클 미니앱(외부 네트워크 차단)에서는 같은 기능이 이 기기의 localStorage로 대체됩니다 — 랭킹 `taegu-village.arcade.rankings.v1.{dodge|card_4x4|card_4x8}`, 응원 트리 `taegu-village.wishTree.v1` + `taegu-village.wishTree.item.v1.{id}`.
- 아바라 하루 5잔 제한은 각자 브라우저(localStorage) 기준, 누적 잔 수만 마을 전체 합산입니다.

팬 페이지: https://www.instagram.com/sonyeon_taegoo/
