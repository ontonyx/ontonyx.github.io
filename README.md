# Ontonyx 회사 사이트 — ontonyx.co.kr

GitHub Pages(Jekyll)가 main 브랜치를 그대로 사이트로 만든다. 구조 표준: `ai-company-hq/docs/표준/홈페이지_구조_표준.md`.

| 하고 싶은 것 | 고칠 곳 |
|---|---|
| 앱 상태 바꾸기(만드는 중 → 베타 모집 → 출시) | `_data/apps.yml` 의 `status` — 큰 버튼과 칸이 저절로 바뀜 |
| 신청 폼 연결 | 앱 폼은 `_data/apps.yml` 의 `beta_form_url`·`notify_form_url`, 회사 폼은 `_config.yml` 의 `forms` |
| 채널(블로그·인스타 등) 링크 | `_data/channels.yml` 의 `url` (비면 안 보임) |
| 질문·답 글 | `_articles/` — 초안은 `published: false` |
| 개발 일기 | `_journal/` |
| 무료 자료 | `_guides/` (`app:` 와 `permalink: /<앱>/guides/<이름>/`) |
| 바뀐 것 소식 | `_updates/` (`app:`) |
| 검색 등록 확인 값 | `_config.yml` 의 `google_site_verification`·`naver_site_verification` |
| App Links | `.well-known/assetlinks.json` (앱 서명 지문이 생기면) |

- 디자인: 회사 틀 = 오닉스 밤하늘(별·은하수·진주 테두리), 앱 방 = 그 앱의 theme. `assets/style.css`
- 로고: `_includes/logo.html` (원본 `assets/brand/`)
- 이 저장소는 공개다. 이메일·전화·이름 같은 개인정보는 넣지 않는다.
