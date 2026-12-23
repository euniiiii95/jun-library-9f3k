# 준의 서재 — 장동준 문집

제41회 현대계간문학 신인문학상 수필부문 당선 · 시, 수필, 기사 모음

- 주소: https://euniiiii95.github.io/jun-library/
- 검색 차단: `<meta name="robots" content="noindex, nofollow">` + `robots.txt`
- 구성: `index.html`(단일 페이지), `data.json`(작품·댓글·방명록·공감 스냅샷), 이미지 7장, `og-cover.jpg`(카카오톡 미리보기 표지)

## 방명록·댓글·공감 저장소 연결

`index.html` 안의 `const GUESTBOOK_API_URL = '';` 에 쓰기용 엔드포인트 주소를 넣으면 방명록·댓글 입력 폼과 공감 버튼이 활성화됩니다.

- `GET {주소}?action=load` → 스냅샷 JSON (`likes`, `comments`, `recentComments`, `wishes`, `customWorks`)
- `POST {주소}` JSON
  - `{type:'wish', name, text}`
  - `{type:'comment', workId, name, text}`
  - `{type:'like', workId}` → `{ok, count, liked}` 또는 스냅샷 JSON
- 저장 후에는 스냅샷 JSON을 돌려주면 화면이 바로 갱신됩니다.
