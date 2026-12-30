# Pickle Invite — 피클(Pickle) 초대장 「마감 · 감사합니다」 페이지

**Live page:** https://blumarvl-lab.github.io/muse-code-hub/

> 참고: 저장소 이름(`muse-code-hub`)과 Pages 주소는 이전 프로젝트에서 쓰던 그대로입니다. 페이지 내용은 2026-12-30에 **Pickle 초대 링크 공지**로 전환했다가, 같은 날 22:55 KST **초대장 5/5장이 모두 소진되어 「마감 · 감사합니다」 상태**로 바뀌었습니다.

## 이 페이지가 안내하는 것 (2026-12-30 22:55 KST · 마감)

- **첫 화면(히어로):** 「마감 · 감사합니다」 — 「초대장이 모두 소진되었습니다」 / 감사 인사 · 재업로드 안내 / 「마감됨 · 남은 초대장 0/5장」 배지 / 남은 초대장 `0 / 5` 티켓 비주얼
- **마감 공지 카드:** 피클(Pickle) 초대장 5/5장이 모두 소진되었습니다. 관심 가져 주셔서 정말 감사합니다. 혹시 추가 초대장이 들어오면 이 페이지에서 다시 업로드해 안내드리겠습니다.
- **초대 카드(마감 안내):** `assets/pickle_closed_card_ko.png` · `assets/pickle_closed_card_en.png` — 링크 없는 마감 카드(클릭 불가)
- **실사용 후기 4가지:** 캘린더·할 일 정리 / 메일·알림 핵심 요약 / 보고서·안내문 초안 / 귀찮은 확인·반복 점검 + 솔직한 장단점
- **다음 안내 3단계:** 새 초대장이 생기면 → 페이지에 다시 업로드 → 가입하고 티켓 받기
- **FAQ:** 지금 초대장이 남아 있나요? / 추가 초대장이 들어오면 어디서 알 수 있나요? / 티켓은 몇 장 받게 되나요? / 어떤 기기에서 사용할 수 있나요?

> 초대 링크(`pickle.com/i/4ND3G69DCDBM`)는 소진 완료로 **페이지에서 모두 내렸습니다**. 활성 초대 링크 버튼·복사 버튼·초대 코드 표시는 없습니다.

## 구성

- 단일 정적 페이지(`index.html`) — 한국어 / English 전환 (`?lang=ko|en`, 상단 언어 버튼), 밝은 종이 배경, Pretendard 1개 CSS 외 외부 의존성 없음. 광고·추적기·쿠키 없음.
- 히어로(마감 카피 + 닫힌 티켓 비주얼) → 마감 공지 카드 → 초대 카드(마감) 2종 → 실사용 후기 4가지 → 추가 초대장 안내 3단계 → 꼭 확인하세요 · FAQ
- SEO: `<title>`·meta description·canonical·hreflang(ko/en)·Open Graph/Twitter 카드(`og.png`, 1200×630 · 「마감 · 감사합니다」)·JSON-LD(`WebSite` + `FAQPage`)·`sitemap.xml`·`robots.txt`
- `404.html` → Pages 루트가 아닌 경로로 들어왔을 때 `/muse-code-hub/`로 이동

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | Pickle 초대 마감 · 감사 안내 페이지 (본문·스타일·스크립트 포함) |
| `og.png` | 1200×630 공유 카드 이미지 (마감형 — 「초대장이 모두 소진되었습니다」 + 마감 카드) |
| `assets/pickle_closed_card_ko.png` | 895×1120 마감 카드 (한국어) — 페이지 카드 프리뷰 |
| `assets/pickle_closed_card_en.png` | 895×1120 마감 카드 (English) |
| `assets/pickle_review_hook_ko.png` | 895×1120 실사용 후기 후크 카드 (이전 라운드 자산 · GitHub 댓글용 raw 이미지) |
| `assets/pickle_invite_5of5_ko.png` | 895×1120 이전 초대 카드 (5/5장) — 페이지에서 더 이상 쓰지 않음 (GitHub 댓글 이전 버전용으로만 남음) |
| `assets/pickle_invite_5of5_en.png` | 895×1120 이전 초대 카드 (English, 5/5장) |
| `favicon.svg` | 초록 바탕 티켓 아이콘 |
| `404.html` | `/muse-code-hub/`로 리다이렉트 |
| `sitemap.xml` | 메인 페이지 1건 |
| `robots.txt` | 전체 허용 + sitemap |

## 이전 상태와 되돌리는 법

- 바로 이전 커밋: `b31f568` (2026-12-30 16:00 KST · 실사용 후기형 5/5 초대 페이지)
- 마감 전환 커밋을 되돌리려면: `git revert <마감 커밋 해시>` 후 `main`에 푸시 (GitHub Pages가 자동 재배포).
- Pages 자체를 내리려면: 저장소 **Settings → Pages → Build and deployment → Branch: None**(또는 `gh api -X DELETE repos/blumarvl-lab/muse-code-hub/pages`). 저장소는 그대로 남습니다.
