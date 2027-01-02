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
  - `{type:'verify_pin', pin}` → `{ok:true, verified:true}` 또는 `{ok:false, error:'bad_pin'|'empty_pin'}` (작가님 편집 코드는 Apps Script 안에서만 검증)
  - `{type:'work_save', kind:'custom'|'override', work:{...}, pin}` (글 등록·수정 · v4.1부터 `pin` 필요)
  - `{type:'work_delete', workId, deletedAt, pin}` (글 삭제·원문 복원 · v4.1부터 `pin` 필요)
  - `{type:'works_sync', works:[], overrides:[], deleted:[], pin}` (미니앱 첫 동기화 일괄 반영)
  - `{type:'photo_hide', src, pin}` / `{type:'photo_restore', src, pin}` (시상식 사진 숨김·복원)
- 저장 후에는 스냅샷 JSON을 돌려주면 화면이 바로 갱신됩니다 (`work_save`·`work_delete`는 `{ok, id}`만 돌려주고, 화면은 즉시 자체 반영합니다).
- 구글 시트 Apps Script에 `downloads/jun-guestbook-script.txt`(v4.1)를 붙여 넣고 새 버전으로 배포하면 켜집니다. `pin`이 맞지 않으면 `work_save`·`work_delete`·`works_sync`·`photo_hide`·`photo_restore`는 `{ok:false, error:'unauthorized'}`로 거절됩니다.

## 작가님 전용 편집 모드 (웹)

- `작가 소개` 탭 맨 아래 `작가님 전용 (편집·삭제)` 상자에 4자리 코드를 넣고 `열기`를 누르면 Apps Script `verify_pin`으로 확인한 뒤 편집 모드가 열립니다.
- 인증된 코드는 이 브라우저 `localStorage.jun_editor_pin`에 기억되어 같은 폰에서는 다시 입력하지 않아도 되고, `잠그기` 버튼으로 지울 수 있습니다. 일반 방문자 화면에는 편집·삭제 버튼이 나오지 않습니다.
- 편집 모드에서 홈 `+ 새 글 서재에 올리기`, 목록 `+ 글 등록`, 본문 `글 수정`·`삭제`(기본 수록작 수정본은 `원문 복원`)가 나타납니다. 삭제는 `confirm()` 없이 `한 번 더 누르면 삭제` 2단계 확인입니다.
- 피클 미니앱 「준의 서재」(`apps/jun-library/app.py`)도 시트로 보내는 모든 글 요청에 같은 `pin`을 함께 보냅니다.
- 아직 구버전 스크립트가 배포되어 있으면 `verify_pin`이 `unknown_type`으로 답하므로 편집 모드가 열리지 않고 "구글 시트 스크립트 재배포 후 웹 편집이 저장돼요" 안내가 나옵니다.
