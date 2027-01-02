# 준의 서재 — 장동준 문집

제41회 현대계간문학 신인문학상 수필부문 당선 · 시, 수필, 기사 모음

- 주소: https://euniiiii95.github.io/jun-library/
- 검색 차단: `<meta name="robots" content="noindex, nofollow">` + `robots.txt`
- 구성: `index.html`(단일 페이지), `data.json`(작품·댓글·방명록·공감 스냅샷), 이미지 7장, `og-cover.jpg`(카카오톡 미리보기 표지)

## 방명록·댓글·공감 저장소 연결

`index.html` 안의 `const GUESTBOOK_API_URL = '';` 에 쓰기용 엔드포인트 주소를 넣으면 방명록·댓글 입력 폼과 공감 버튼이 활성화됩니다.

- `GET {주소}?action=load` → 스냅샷 JSON (`likes`, `comments`, `recentComments`, `wishes`, `customWorks`, `workOverrides`, `deletedWorks`, `hiddenPhotos`)
- `POST {주소}` JSON
  - `{type:'wish', name, text}`
  - `{type:'comment', workId, name, text}`
  - `{type:'like', workId}` → `{ok, count, liked}` 또는 스냅샷 JSON
  - `{type:'work_save', kind:'custom'|'override', work:{...}}` (미니앱 글 등록·수정)
  - `{type:'work_delete', workId, deletedAt}` (글 삭제·원문 복원)
  - `{type:'works_sync', works:[], overrides:[], deleted:[]}` (미니앱 첫 동기화 일괄 반영)
  - `{type:'photo_hide', src}` / `{type:'photo_restore', src}` (시상식 사진 숨김·복원)
- 저장 후에는 스냅샷 JSON을 돌려주면 화면이 바로 갱신됩니다.
- 글 등록·수정·삭제는 피클 미니앱 「준의 서재」에서 하고, 그 변경이 구글 시트를 거쳐 이 웹사이트로 자동 반영됩니다. 구글 시트 Apps Script에 `downloads/jun-guestbook-script.txt`(v4)를 붙여 넣고 새 버전으로 배포하면 켜집니다.
