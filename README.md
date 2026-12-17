# 미지 님 비서실 웹앱 (miji-ai-office)

- 프론트: https://miji4860-wq.github.io/miji-ai-office/ (GitHub Pages, `index.html`)
- 구글 연동 API: Google Apps Script 웹앱 `미지오피스 연동 API (구글)`
  `https://script.google.com/macros/s/AKfycbxOIZ0kffUjKPcMwwQu1TfjZR8ShGuyG_rX6_HBX7WZuHiWKOgncT23DoF5nOTkJZ1UBQ/exec`
- 시트: 🎨 비서실 파이프라인 체크보드 & 현황 `1bbG0nHlnKA1o6kLLJEm-v5NZClRvx8rplBifADePVZk`
- 구글 공용 허브(문서): https://docs.google.com/document/d/1ucWlxnO6ZNbumLyA-ZjmRRfdk6U0H28xLVDwHWqHoaY/edit

## 연동 구조 (2026-12-15, 노션·Vercel → 구글 전환)

- `GET  {API}?k=4860` → `{ok, members, pipeline, memos, hub}`
  - `members`: `비서진_현황` 6명 — 이름·상태·핵심 역할·지금 하는 일·갱신시각
  - `pipeline`: `파이프라인_체크보드` — row(2부터)·날짜·시간·담당·할 일·상태·완료시각/비고
  - `memos`: `회의안건_메모` — 시각·구분·작성자·내용
  - `hub`: `{url, sheetUrl, updatedAt}`
- `POST {API}` (`Content-Type: text/plain;charset=utf-8`, 본문 JSON에 `k` 포함)
  - `{action:'toggle_pipeline', row, status, note}` — E열 상태, F열 완료시각/비고 갱신(비고가 있으면 그대로 두고 `· 완료 …`만 덧붙였다 뗌)
  - `{action:'update_member', name, status, task}` — `비서진_현황` 행 갱신
  - `{action:'instruction'|'agenda'|'memo', text}` — `회의안건_메모` 2행에 새 기록 삽입
- 키가 틀리면 `{"ok":false,"error":"unauthorized"}`.

## 화면

- **작업실**: `🎨 3플랫폼 공용 3D 아이콘 파이프라인 체크보드` — 행을 누르면 `⬜ 대기 → 🔄 진행중 → ✅ 완료`로 토글되어 시트에 바로 저장, `⏭` 버튼은 해당없음. 헤더에 `n / m 완료` 진행률. 아래 '내 할 일' 카드(`DEFAULTS`)는 2026-12-16 역할 개편 8단계(04:00 의견 → 04:30 취합 → 05:00 10종 제작 → 06:00 검수 → 06:30 재작업 → 07:00 메타 → 19:30 3플랫폼 업로드 → 19:30 이후 시트·기록 동기화)이며 `localStorage['mijiOffice.task.v3']`에 저장됩니다.
- **회의실**: 시트의 안건·메모와 6명 현재 작업을 60초마다 다시 읽습니다.
- **지도**: `🔄 실시간 자동` 모드가 시트 상태를 따라 캐릭터를 배치합니다.
- **대회의실·지휘실·라운지** 어느 방에서 보낸 메시지도 시트 `회의안건_메모`에 기록됩니다. 본문 앞에 `[방 이름 @대상]` 태그가 붙고(예: `[대회의실 @부이] …`), `안건:`으로 시작하면 `안건`으로 올라갑니다(태그는 유지).

## Apps Script

- 스크립트 ID: `1SHTFl5cWXJcr9Ih5tf12x4UCwXgj1Sq5aXMAhZOxjka6O0ccPpSgOe_0` (시트에 바인딩)
- 배포: 웹 앱 / 실행 `나(miji4860@gmail.com)` / 액세스 `모든 사용자`
- 코드 사본: `Code.gs` (워크스페이스 `work/gas/Code.gs`)

## 접속 잠금

- `index.html`에는 비밀번호가 들어 있지 않습니다. 앱은 이 기기의 `localStorage['mijiOffice.key.v3']`에 저장된 키로만 동작합니다.
- 저장된 키가 없으면 잠금 화면만 보이고, 입력값이 API에서 `{"ok":true}`를 받을 때만 저장·해제됩니다.
- 헤더의 🔒 버튼으로 다시 잠글 수 있습니다(저장된 키 삭제).
