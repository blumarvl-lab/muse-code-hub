# Muse Code Hub — Meta Muse Invite Code Notice Board (KO · EN · 日本語 · 简体中文 · Español)

**Live page:** https://blumarvl-lab.github.io/muse-code-hub/

**Troubleshooting guide (48h expired · invite code not working · Muse vs ChatGPT):** https://blumarvl-lab.github.io/muse-code-hub/troubleshoot.html

**Pinned notice: Meta Muse invite code `6ZMULE` — remaining uses drop over time (first come, first served)**

> Includes my invite code — both sides receive 1 billion Muse tokens.

A static notice board for the **Meta Muse invite code `6ZMULE`**. The page is built around two separate things:

1. **공지사항 / Notice board** — `6ZMULE` is the pinned notice at the very top. It is a notice, not a post, and never moves down.
2. **게시판 / Board** — codes shared by other people are shown as **posts** (loaded live from open GitHub Issues). They are posts, never notices.

---

## The pinned notice — `6ZMULE`

- **Status:** remaining uses drop over time · first come, first served — the code closes when they run out; **not** unlimited (updated 2026-12-30)
- **Disclosure:** Includes my invite code — both sides receive 1 billion Muse tokens.
- **Sign up:** https://muse.ai/join
- **How to redeem (within 48 hours of signing up):**
  1. Sign up at https://muse.ai/join or in the Meta Muse app.
  2. Open the redeem screen — **Web (muse.ai):** Settings → General → Usage → Redeem invite code · **App (mobile):** Settings → Redeem referral code
  3. Enter **`6ZMULE`** and confirm. Both sides receive 1 billion Muse tokens.
- **Please check:** an invite code can only be entered within **48 hours** of signing up; it is entered **once** and grants 1B tokens once to both the inviter and the new user; first come, first served (not unlimited); terms follow Muse's own policy.
- Troubleshooting: https://blumarvl-lab.github.io/muse-code-hub/troubleshoot.html (48h expired · code not working · Muse vs ChatGPT)

The notice board also lists three operator notices (collapsible): other people's codes are posts (not notices), we don't print a remaining-uses number, and the troubleshooting guide.

---

## The board — other people's codes are posts

- The post list is read live from open GitHub Issues:
  `https://api.github.com/repos/blumarvl-lab/muse-code-hub/issues?state=open&per_page=100&sort=created&direction=desc`
  Issues labeled `code` (or `featured`) are posts; the newest comes first. `6ZMULE` is excluded from the board by design and is also de-duplicated by code.
- Each post shows: issue number (`#46`), the code, a one-tap copy button, a `Post` chip, the uses left as reported by the poster, the date and a link to the GitHub issue.
- **Search box:** filter posts by code (e.g. `5O`) or issue number; the post count updates (`36 posts` → `1 result`).
- **Featured 24h posts:** if a submitter ticked “Used 6ZMULE first” (or an issue has the `featured` label) within 24 hours of submission, the post is shown in a “Featured posts · 24 hours” group at the top of the board — still a post, never a notice.
- **Submit your code:** opens the GitHub issue form (`?template=submit-code.yml`).
- If the API call fails, the page falls back to the last successful list saved in the browser (`localStorage`).

---

## Languages

한국어 · English · 日本語 · 简体中文 · Español — auto-detected from the browser (`?lang=ko|en|ja|zh|es` also works; the choice is remembered). The language tabs sit in the top bar; dark mode is available too.

## SEO

- `<title>`: “Muse 초대코드 6ZMULE · Meta Muse Invite Code 공지 (2026-12-30)” (localized per language in JS)
- meta description, keywords, canonical, hreflang (`ko`, `en`, `ja`, `zh-CN`, `es`, `x-default`)
- Open Graph + Twitter `summary_large_image` with `og.png` (1200×630)
- JSON-LD: `WebSite` + `FAQPage` (including “Is 6ZMULE a post? — No…”)
- `sitemap.xml` (with `es` alternate) and `robots.txt`
- No ads, no trackers, no cookies. One CSS font (Pretendard via jsDelivr); no build step, no framework.

## Files

| File | Purpose |
|---|---|
| `index.html` | The notice board + board page (single file, inline CSS/JS) |
| `troubleshoot.html` | Troubleshooting guide (kept unchanged, linked from the notice) |
| `og.png` | Social preview image (1200×630) |
| `sitemap.xml`, `robots.txt`, `404.html`, `favicon.svg` | SEO / hosting helpers |
| `.github/ISSUE_TEMPLATE/submit-code.yml` | “Submit your code” GitHub issue form (posts) |

## Notes

- This is a static page hosted on GitHub Pages. It collects no personal information and sets no tracking cookies.
- This is an independent page and is not affiliated with Meta Muse.
- Posts are submitted by visitors. The page does not verify or guarantee any code; remaining uses are as reported by the poster.

## Search keywords / 검색어 / 検索キーワード / 关键词 / palabras clave

Meta Muse invite code · Meta Muse referral code · Meta Muse invite code 6ZMULE · Meta Muse 1 billion tokens · Meta Muse 48 hours · muse.ai/join · invite code exchange · Muse 招待コード · Meta Muse 招待コード · メタミューズ 招待コード · 招待コード 交換 · 메타 뮤즈 초대코드 · 메타 뮤즈 추천인 코드 · 메타 뮤즈 10억 토큰 · 뮤즈 초대코드 · 뮤즈 코드 입력 · 48시간 이내 입력 · 메타 뮤즈 48시간 지남 · 뮤즈 초대코드 입력 안 됨 · 10억 토큰 안 들어옴 · Meta Muse 48 hours expired · Muse invite code not working · Muse 招待コード 入力できない · 메타 뮤즈 vs 챗GPT · Meta Muse vs ChatGPT · Meta Muse 邀请码 · 邀请码交换 · 48小时过期 · 10亿token · 无法兑换 · Meta Muse 邀请码 无法兑换 · Meta Muse vs ChatGPT 区别 · código de invitación Meta Muse · código de referido Muse · Muse invite code notice
