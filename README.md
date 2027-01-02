# Pickle Invite — 피클(Pickle) 실사용 후기 · 초대 링크 페이지

**Live page:** https://blumarvl-lab.github.io/muse-code-hub/

> 참고: 저장소 이름(`muse-code-hub`)과 Pages 주소는 이전 프로젝트에서 쓰던 그대로입니다. 페이지 내용은 2026-12-30에 **Pickle 초대 링크 공지**(실사용 후기형)로 전환했다가, 같은 날 22:55 KST 초대장 5/5 소진으로 「마감」 상태(`fa6a628`)가 됐고, **2027-01-02 05:00 KST 초대장 5/5장 리셋**으로 다시 열림 상태(커밋 `b9f98cc` 되돌리기 + 2027-01-02 리셋 문구·카드)로 바뀌었습니다.

## 이 페이지가 안내하는 것

- **첫 화면(히어로):** 「AI 비서한테 진짜 맡겨 본 4가지」 실사용 후기 후크 카드(`assets/pickle_review_hook_ko.png`) — 이미지·버튼 어디를 눌러도 `https://pickle.com/i/4ND3G69DCDBM` 열림
- **실사용 후기 4가지:** 캘린더·할 일 정리 / 메일·알림 핵심 요약 / 보고서·안내문 초안 / 귀찮은 확인·반복 점검 + 솔직한 장단점(좋았던 점 · 참고/아쉬운 점)

- **초대 링크:** https://pickle.com/i/4ND3G69DCDBM (초대 코드 `4ND3G69DCDBM`)
- **혜택:** 아래 링크로 가입하면 친구와 나 둘 다 '전체 초기화 티켓 1장씩'을 받습니다. (피클 앱 초대 화면 안내 기준)
- **남은 초대장:** 아직 열려 있음 · 마감 임박 — 2027-01-03 00:50 KST 기준 (링크 열림 `accepting:true` 확인 · 선착순, 수시로 줄어들 수 있음 · 05:00 리셋 직후 5/5장에서 줄어듦)
- **리셋 안내 배너:** 「다시 리셋됐어요 — 어제 소진됐던 피클 초대장이 5/5장으로 다시 열렸습니다」
- **사용 가능:** iOS / Android
- **후기:** 직접 써 본 AI 비서 중 제일 만족스러웠습니다.
- **대가성 고지:** 추천인에게도 혜택이 돌아가는 초대 링크입니다.

금액·기간에 대한 확인되지 않은 표현(예: 쿠폰 금액, "즉시 사용", "무제한" 등)은 쓰지 않았습니다.

## 구성

- 단일 정적 페이지(`index.html`) — 한국어 / English 전환 (`?lang=ko|en`, 상단 언어 버튼), 다크 모드 없음(밝은 종이 배경), Pretendard 1개 CSS 외 외부 의존성 없음. 광고·추적기·쿠키 없음.
- 히어로: 후기 후크 카드(`assets/pickle_review_hook_ko.png`, 클릭 → 초대 링크) + 초대 링크 열기 버튼
- 실사용 후기 섹션: 「실제로 제일 자주 맡기는 4가지」 카드 4장 + 「솔직한 장단점」 2칸
- 초대 링크 · 초대 코드 · 큰 링크 표시, **링크 복사** 버튼(복사 시 "복사됨" + 토스트), **초대 링크 열기** 버튼
- **초대 카드 미리보기 2종**(`assets/pickle_invite_reset_ko.png` · `assets/pickle_invite_reset_en.png`) — 카드 이미지를 누르면 `https://pickle.com/i/4ND3G69DCDBM`로 바로 이동(새 탭)
- 3단계 안내(링크 열기 → 가입 완료 → 친구와 나 둘 다 전체 초기화 티켓 1장씩 지급), 꼭 확인하세요 3항목, FAQ 3문항(details/summary)
- SEO: `<title>`·meta description·canonical·hreflang(ko/en)·Open Graph/Twitter 카드(`og.png`, 1200×630)·JSON-LD(`WebSite` + `FAQPage`)·`sitemap.xml`·`robots.txt`
- `404.html` → Pages 루트가 아닌 경로로 들어왔을 때 `/muse-code-hub/`로 이동

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | Pickle 실사용 후기 · 초대 링크 페이지 (본문·스타일·스크립트 포함) |
| `og.png` | 1200×630 공유 카드 이미지 (2027-01-02 리셋판 — 후크 이미지 + 「AI 비서한테 진짜 맡겨 본 4가지」) |
| `assets/pickle_review_hook_ko.png` | 895×1120 실사용 후기 후크 카드 (히어로 + GitHub 댓글용 raw 이미지) |
| `assets/pickle_invite_reset_ko.png` | 895×1120 초대 카드 이미지 (2027-01-02 리셋판 · 한국어, 다시 리셋 5/5장) — 페이지 카드 프리뷰 + GitHub 댓글용 raw 이미지 |
| `assets/pickle_invite_reset_en.png` | 895×1120 초대 카드 이미지 (2027-01-02 리셋판 · English, Reset again · 5/5 invites left) |
| `assets/pickle_invite_5of5_ko.png` · `_en.png` | (구) 2026-12-30 카드 — 더 이상 페이지에서 쓰지 않음(보관용) |
| `favicon.svg` | 초록 바탕 티켓 아이콘 |
| `404.html` | `/muse-code-hub/`로 리다이렉트 |
| `sitemap.xml` | 메인 페이지 1건 |
| `robots.txt` | 전체 허용 + sitemap |

## 이전 상태와 되돌리는 법

- 2026-12-30 마감 상태 커밋: `fa6a628` / 되돌리기 커밋 `b9f98cc` (2027-01-02 리셋)
- 2026-12-30 09:43 KST 이전 공지판: `80abd66455ae755287be4908cf2009710cf48d3e`
- 전환 커밋을 되돌리려면: `git revert <전환 커밋 해시>` 후 `main`에 푸시 (GitHub Pages가 자동 재배포).
- Pages 자체를 내리려면: 저장소 **Settings → Pages → Build and deployment → Branch: None**(또는 `gh api -X DELETE repos/blumarvl-lab/muse-code-hub/pages`). 저장소는 그대로 남습니다.
