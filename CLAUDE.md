# CLAUDE.md — AIToolGrade.com
> Read this file before every task.

## Project Location
`~/Desktop/ClaudeWork/aitoolgrade/`

## Hosting & Deploy
- **Domain:** AIToolGrade.com (registered on Namecheap)
- **Host:** Hostinger
- **Nameservers:** `nova.dns-parking.com` / `cosmos.dns-parking.com`
- **GitHub repo:** github.com/richn33-sys/aitoolgrade
- **SSH:** `ssh -p 65002 u877849432@145.79.4.163`
- **Deploy command (run on server after push):**
  ```bash
  cd ~/domains/aitoolgrade.com/public_html && git fetch origin && git reset --hard origin/main
  ```
- **Full deploy workflow:**
  1. Make changes locally
  2. `git add . && git commit -m "message" && git push`
  3. SSH in and run deploy command above
- **Note:** Hostinger auto-deploy via webhook is unreliable — always use SSH force pull

## What This Project Does
An AI tools review and affiliate website. Independent reviews, ratings, category pages, comparisons, and a blog. Monetized via affiliate links (not yet live — waiting for traffic). No CMS — pure HTML/CSS files.

## File Structure
```
/                        ← root
├── index.html           ← homepage
├── reviews.html         ← reviews index
├── compare.html         ← comparison page with working JS category filters
├── favicon.svg / .png   ← favicon on all pages
├── robots.txt
├── sitemap.xml          ← submitted to Google Search Console
├── nav.js               ← shared nav (single source of truth — see Site Architecture)
├── review/              ← 37 individual tool review pages
│   ├── jasper.html              (AI Writing, 8.2)
│   ├── copyai.html              (AI Writing, 7.4)
│   ├── writesonic.html          (AI Writing, 8.0)
│   ├── grammarly.html           (AI Writing, 8.5)
│   ├── cursor.html              (AI Coding, 8.8)
│   ├── github-copilot.html      (AI Coding, 8.9)
│   ├── windsurf.html            (AI Coding, 8.2)
│   ├── bolt.html                (AI Coding, 8.3)
│   ├── replit.html              (AI Coding, 8.3)
│   ├── lovable.html             (AI Coding, 8.1)
│   ├── v0.html                  (AI Coding, 8.4)
│   ├── google-antigravity.html  (AI Coding, 7.5)
│   ├── deepseek-v4.html         (AI Coding, 8.1)
│   ├── claude-code.html         (AI Coding, 8.0)
│   ├── kimi-code.html           (AI Coding, 7.8)
│   ├── grok-build.html          (AI Coding, 6.7)
│   ├── minimax-m3.html          (AI Coding, 7.9)
│   ├── opencode.html            (AI Coding, 8.4)
│   ├── aider.html               (AI Coding, 7.8)
│   ├── midjourney.html          (AI Image, 7.8)
│   ├── adobe-firefly.html       (AI Image, 8.7)
│   ├── leonardo-ai.html         (AI Image, 8.7)
│   ├── zapier.html              (Automation, 8.1)
│   ├── n8n.html                 (Automation, 8.3)
│   ├── microsoft-agent-365.html (Automation, 7.1)
│   ├── grok-imagine-video.html  (AI Video, 7.5)
│   ├── runway.html              (AI Video, 8.9)
│   ├── synthesia.html           (AI Video, 8.0)
│   ├── heygen.html              (AI Video, 8.1)
│   ├── descript.html            (AI Video, 7.9)
│   ├── elevenlabs.html          (AI Video, 8.3 — AI Voice/TTS; see category note)
│   ├── chatgpt.html             (Productivity, 9.0)
│   ├── notion-ai.html           (Productivity, 8.4)
│   ├── perplexity.html          (Productivity, 8.8)
│   ├── claude-cowork.html       (Productivity, 8.2)
│   ├── perplexity-computer.html (Productivity, 7.4)
│   ├── notebooklm.html          (Productivity, 8.7)
│   ├── zoommate.html            (Productivity, 7.2)
│   └── ollama-open-webui.html   (Productivity, 8.4)
├── category/            ← 6 category listing pages
│   ├── writing.html
│   ├── coding.html
│   ├── image.html
│   ├── automation.html
│   ├── video.html
│   └── productivity.html
└── blog/              ← 21 blog posts + index
    ├── index.html
    ├── cursor-vs-windsurf-vs-github-copilot.html
    ├── best-free-ai-tools-2026.html
    ├── best-ai-tools-for-seo-2026.html
    ├── chatgpt-vs-claude-vs-perplexity.html
    ├── how-to-automate-business-with-n8n.html
    ├── cursor-pricing-2026.html
    ├── notion-ai-pricing-2026.html
    ├── best-ai-agents-non-developers-2026.html
    ├── best-ai-app-builders-2026.html
    ├── best-ai-coding-agents-2026.html
    ├── chatgpt-go-vs-plus-2026.html
    ├── chatgpt-pro-100-vs-200-2026.html
    ├── claude-code-vs-cursor-vs-github-copilot-2026.html
    ├── best-free-ai-tools-students-2026.html
    ├── grok-build-vs-codex-vs-claude-code-2026.html
    ├── chatgpt-go-vs-plus-vs-pro-2026.html
    ├── v0-vs-lovable-vs-bolt-2026.html
    ├── perplexity-max-vs-pro-2026.html
    ├── grok-imagine-video-vs-runway-vs-sora-2026.html
    ├── github-copilot-token-billing-2026.html
    ├── claude-sonnet-5-vs-opus-4-8-vs-gpt-5-5-2026.html
    └── spacex-cursor-acquisition-2026.html
```
> Root also has: about.html, resources.html, how-we-review.html, contribute.html, contact.html,
> advertise.html, and legal pages (see "Missing File Structure Details"). author/ holds only
> the brand X images (persona author pages deleted Nov 22, 2026). Full HTML page count: 83 (file count, Nov 22, 2026).

## Category Review Counts (homepage displays these — keep in sync)
- AI Writing: 4 (Jasper, Copy.ai, Writesonic, Grammarly)
- AI Coding: 15 (Cursor, GitHub Copilot, Windsurf, Bolt.new, Replit, Lovable, v0 by Vercel, Google Antigravity, DeepSeek V4, Claude Code, Kimi Code, Grok Build, MiniMax M3, OpenCode, aider)
- AI Image: 3 (Midjourney, Adobe Firefly, Leonardo AI)
- Automation: 3 (Zapier, n8n, Microsoft Agent 365)
- AI Video: 6 (Grok Imagine Video 1.5, Runway, Synthesia, HeyGen, Descript, ElevenLabs)
- Productivity: 8 (ChatGPT, Notion AI, Perplexity, Claude Cowork, Perplexity Computer, NotebookLM, ZoomMate, Ollama + Open WebUI)

Total: 39 reviews. (Verify against `index.html` when counts change — do not assume they are in sync.
Re-derive from disk rather than trusting this block: `ls review/*.html | wc -l` for the total, and
`grep -o 'href="\.\./review/[a-z0-9.-]*\.html"' category/<cat>.html | sort -u | wc -l` per category.
History: AI Coding 15 as of June 23, 2026 after adding aider; AI Video 5 as of June 21, 2026 after
adding Grok Imagine Video 1.5; Productivity 8 as of July 7, 2026 after adding Ollama + Open WebUI;
AI Video 6 as of July 20, 2026 after adding ElevenLabs (first AI Voice/TTS entry — see category note below).)

When adding a new review, update the count in `index.html` using this script pattern:
```bash
python3 << 'EOF'
content = open('index.html').read()
content = content.replace('<div class="cat-count">3 tools reviewed</div>', '<div class="cat-count">4 tools reviewed</div>')
open('index.html','w').write(content)
EOF
```

## Design System (CSS Variables)
All pages share these variables — never hardcode colors:
```css
--bg: #fafaf8          /* page background */
--bg2: #f3f2ee         /* section/card background */
--bg3: #eceae3         /* deeper background */
--text: #1a1a18        /* primary text */
--text2: #4a4a45       /* secondary text */
--text3: #8a8a82       /* muted/meta text */
--accent: #e85d26      /* brand orange — CTAs, links, scores */
--accent2: #f07d4a     /* accent hover state */
--accent-dim: rgba(232,93,38,0.08)
--border: #e2e0d8      /* borders */
--white: #ffffff
```

## Typography
```css
--display: 'Playfair Display', serif   /* headings, logo, scores */
--sans: 'DM Sans', sans-serif          /* body text */
--mono: 'DM Mono', monospace           /* labels, badges, ratings */
```
Google Fonts link (include in every page head):
```html
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@700;800&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
```

## Site Positioning
The site is positioned as a research-based resource, NOT a hands-on testing site. Never claim personal hands-on testing, 30-day trials, or first-person use. Instead frame everything as: verified pricing, documented features, primary source research, community sentiment analysis, and structured scoring. The methodology page at how-we-review.html explains this fully — all content must be consistent with it.

## Tone Rules — Prohibited Language
Never use the following hyperbolic or promotional language anywhere on the site:
- "game changer" / "game-changer"
- "must-try" / "must try"
- "no-brainer"
- "fundamentally changes"
- "genuinely transformative" / "genuinely exceptional" / "genuinely impressive"
- "changes everything"
- "revolutionary"
- "unmatched" (unless a specific, verifiable claim)
- "outstanding" as a verdict label

Use instead: measured, specific, comparative language grounded in documented capabilities. Strong evaluative claims are fine — promotional phrasing is not. The goal is authoritative, not enthusiastic.

## Writing Style
All content (reviews, blog posts, any copy) must be humanized — not AI-sounding. Vary sentence lengths, use natural phrasing, improve transitions, make it feel organic and authentic. No fluff, no generic AI sentence structures. Short punchy sentences mixed with longer ones. Write like a knowledgeable person, not a content generator.

As a final step in any writing task, humanize the text so it does not feel AI-generated. Vary sentence length, add natural phrasing, improve transitions, and make it feel organic and authentic — without adding fluff or changing the message.

## Bylines & Authorship (personas retired November 22, 2026)
- **Every byline is "AIToolGrade Team."** The fictional writer personas were retired site-wide on
  November 22, 2026: bylines swapped, author pages and persona photos deleted, sitemap entries removed,
  about.html reframed around the editorial team. Do not create, revive, or write as a named persona.
- **Visible byline:** reviews `Researched by AIToolGrade Team &middot; Last verified [Month Year]`;
  blog posts `By AIToolGrade Team &middot; Last verified [Month Year]`. Plain text, no author-page link
  (there are no author pages).
- **Schema author (reviews AND blog posts):**
  `"author": {"@type": "Organization", "name": "AIToolGrade Team", "url": "https://aitoolgrade.com/"}`.
  Leave `publisher` as the AIToolGrade Organization.
- A byline-only change is not a content refresh: don't bump dateModified, visible dates, or sitemap lastmod for it.
- Rich Nashawaty appears only as founder on about.html. Do not add a real name to bylines.
- Historical log entries in this file were relabeled to "AIToolGrade Team"; before Nov 22, 2026 those
  pages carried persona bylines.

## Key UI Patterns
- **Scores:** displayed as `★ X.X / 10` (neutral placeholder — substitute the tool's real score) using `var(--mono)` font, `var(--accent)` color
- **Free badge:** `<span class="free-badge">FREE</span>` — green pill badge
- **Nav:** sticky, frosted glass (`backdrop-filter: blur(12px)`), dropdown menus on hover
- **Cards:** white bg, `var(--border)` border, 14px border-radius, lift on hover (`translateY(-2px)` + box-shadow)
- **Section label:** small all-caps mono text in accent color above headings
- **Footer:** 4-column grid (brand desc + 3 link columns) + bottom bar with copyright + affiliate disclosure

## Nav Structure (current — defined once in nav.js; see Site Architecture)
> As of May 30, 2026 the nav is rendered from `nav.js` (single source of truth). Do NOT
> edit nav markup per-page — edit `nav.js` only and it updates all 61 pages. The structure
> below documents what nav.js renders.
```
Categories ▾         Reviews ▾            Compare    Blog    Get Updates
  AI Writing           Jasper AI
  AI Coding            Copy.ai
  AI Image             Cursor
  Automation           ChatGPT
  AI Video             Writesonic
  Productivity         GitHub Copilot
                       Windsurf
                       Bolt.new
                       Lovable
                       v0 by Vercel
                       Claude Code
                       DeepSeek V4
                       Kimi Code
                       Grok Build
                       MiniMax M3
                       Zapier
                       n8n
                       Midjourney
                       Adobe Firefly
                       Leonardo AI
                       Grok Imagine Video
                       Runway
                       Synthesia
                       HeyGen
                       Notion AI
                       Perplexity AI
                       Perplexity Computer
                       NotebookLM
                       Grammarly
                       Replit
                       Claude Cowork
```

### Nav & logo href patterns by file location
Nav and logo links are now generated by `nav.js` via server-relative depth detection — you no
longer hand-write these per page. The patterns below still apply to **non-nav links** authored
directly in page content (breadcrumbs, in-body links, footer links):
- Root files (`index.html`, `reviews.html`, etc): `href="review/jasper.html"`, `href="compare.html"`, `href="blog/index.html"`
- Sub files (`review/`, `category/`): `href="../review/jasper.html"`, `href="../compare.html"`, `href="../blog/index.html"`
- Blog posts (`blog/`): `href="../../review/jasper.html"`, `href="../../compare.html"`
- Logo link resolves to the homepage at the correct depth (`index.html` / `../index.html` / `../../index.html`) — handled automatically by nav.js.
- Reminder: nav.js depth detection is server-relative — test via an HTTP server, not `file://`.

## Coding Conventions
- **No JavaScript frameworks** — vanilla HTML/CSS only
- **No external CSS files** — all styles are inline `<style>` blocks in each HTML file
- **No separate JS files** — any JS is inline `<script>` at bottom of body. **Exception:** `nav.js` (project root) is a shared external script that renders the nav on all pages (see Site Architecture, implemented May 30, 2026).
- **Self-contained pages** — each page has its own styles and footer. **Exception:** the nav is no longer hardcoded per page — it is injected by `nav.js`.
- Mobile breakpoint at `768px` — always include responsive styles
- Breadcrumbs on all non-homepage pages: `Home › Category › Page Name`

## Do NOT Touch Without Asking
- CSS variable names — changing them breaks all pages
- Nav link structure — edit `nav.js` only (single source of truth); never hand-edit nav markup per page
- Footer affiliate disclosure link — legally required on every page
- Score ratings — don't change published scores without a reason
- Google Search Console verification meta tag in `index.html`: `l6ZuoKnWQSEezpQ3liP8-QwvV045Q2LQLML-ryisN0o`

## Adding a New Review Page
1. Use an existing review page as template (e.g. `review/cursor.html`)
2. Update: title, meta description, tool name, score, pros/cons, affiliate link
3. Add to nav dropdown — edit `nav.js` only (one line; updates all 61 pages)
4. Add a card to the relevant `category/` page
5. Add a card to `reviews.html`
6. Add a row to `compare.html`
7. Update homepage category count in `index.html`
8. Add URL to `sitemap.xml`
9. Run prohibited language check — grep the full list (zero results before deploy)
10. Push and SSH deploy
- [ ] Editorial sanity check — paste this into Perplexity after deploy:
  "Review [LIVE URL] for promotional language, unsupported claims, and anything that reads more like marketing than research-based analysis. Flag specific phrases that should be qualified or removed."
  Fix any flagged issues with a quick Claude Code prompt before promoting on social.

## Editorial Quality Control

### Perplexity editorial review (implemented June 3, 2026)
After publishing any review, paste the URL into Perplexity and ask:
"What promotional language or unsupported claims appear in this review?"

Issues found and fixed June 3, 2026:
- HeyGen review: "hard to tell you're not watching filmed video" → sourced G2 attribution
- HeyGen review: "most convincing AI avatar widely available" → "highest-rated on G2 among platforms we reviewed"
- NotebookLM review: "no hallucination" → "dramatically reduces hallucination risk" (3 instances)

Pattern to watch: superlative claims without source attribution, absolute statements about AI capabilities (especially "eliminates" or "no" anything)

The Perplexity editorial check is now a standard step on all new reviews per the checklist.
Reviews checked this session (June 5-6, 2026): Kimi Code (fixes applied), Bolt.new (pending check), Adobe Firefly (pending check).

MiniMax M3 review — Perplexity check June 10, 2026
Key fixes: "legally accessible" → "raises data-access concerns", "first" → "one of the first", pricing promo/standard separation, benchmark "(vendor-reported)" qualifiers

### Prohibited language grep (existing)
Run before every deploy: grep for full prohibited language list per CLAUDE.md

## Updating Nav (nav.js — single source of truth)
> Superseded May 30, 2026. The old per-page Python find-and-replace pattern is no longer used —
> all 61 pages now load nav markup from `nav.js`, so there is no per-page nav HTML to rewrite.

To change the nav:
1. Edit `nav.js` (project root) only — add/remove a review or category entry (one line).
2. The change propagates to all 61 pages automatically; no per-page edits.
3. Test via an HTTP server (depth detection is server-relative — `file://` will not resolve paths correctly).
4. Commit, push, and SSH deploy as usual.

## SEO Conventions
- Title format: `[Tool Name] Review 2026 — [Hook] | AIToolGrade`
- Category title format: `Best [Category] Tools 2026 | AIToolGrade`
- Blog title format: `[Topic] — [Hook] | AIToolGrade`
- Always include `<meta name="description">` — keep under 160 chars
- Google Search Console verified — sitemap submitted and fetching successfully
- Several pages already indexed by Google as of April 2026

## Monetization Status
- Affiliate links: **FIRST LINK LIVE (July 6, 2026)** — `review/synthesia.html` carries the site's first affiliate link (Synthesia, direct program). The broad rollout is still gated on traffic; add links one-by-one only as programs approve. Comparison/category-page affiliate links = deliberate LATER pass (a paid link must never look like it tilts a ranking).
- **LOCKED link pattern (used on Synthesia, reuse verbatim):** `target="_blank" rel="sponsored nofollow noopener"` on every affiliate link (sponsored + nofollow is what Google requires on paid/affiliate links; noopener is the security attribute for `target="_blank"`), plus the FTC disclosure. Never let a paid link change a score.
- Affiliate disclosure in footer on every page (legally required)
- Display ads: planned but not implemented
- Company name for legal pages: NashMart, LLC

## What to Build Next
- More review pages (priority: AI coding tools, more productivity)
- More blog posts (comparisons and best-of lists perform best for SEO)
- Affiliate links once traffic starts coming in
- Email newsletter backend (signup form exists on homepage)
- Display ad slots

## Long-Term SEO Strategy

### Google Ranking Systems That Matter Most for This Site
1. **Helpful Content System** — every content decision should ask: does this genuinely help someone decide whether to use this tool? Not just rank for a keyword.
2. **Reviews System** — rewards insightful analysis, original research, and evidence of expertise. Screenshots, specific observations, and methodology transparency directly feed this system.
3. **Link Analysis / PageRank** — quality inbound links from relevant sources are required to break through on competitive queries. Content quality alone is not enough.

### Near-Term Priorities (Content and Credibility)
- ~~Add screenshots to Tier 1 review pages: Cursor, Grammarly, Perplexity, Jasper~~ ✅ done (May 31, 2026) — all Tier 1 reviews now embed their pricing screenshot. Jasper now references `img/reviews/jasper-pricing.jpg` (replaced a non-standard `images/reviews/jasper/pricing.png` path; orphaned file removed)
- Add a methodology callout box at the top of each review page linking to how-we-review.html
- Keep adding reviews and blog posts to build topical depth

### Medium-Term Priorities (Authority Building)
- Contributor bylines from people with existing web presence = author entity signals
- Outreach for mentions and links from AI tools communities, newsletters, and roundups
- Guest posts or contributions on other sites under Rich's name pointing back to AIToolGrade
- Rich's 20 years of SEO experience = relationships to leverage for link building

### Longer-Term Priorities (Topical Authority)
- Build topic clusters: each category needs a pillar page, multiple reviews, and supporting blog content all interlinked
- Deep blog posts (2,000+ words) on comparison and best-of topics earn the most backlinks
- Quality links over quantity — one link from a respected AI newsletter beats ten from directories
- Brand signals matter: direct traffic, branded searches, and return visits all feed ranking confidence

### Content Quality Standard
Every piece of content should be good enough that a reader would share it or link to it naturally. That is what creates the content quality gap that earns links over time.

## Social Media Accounts

### Brand Account
- **X/Twitter:** @aitoolgrade
- **Email:** rich@aitoolgrade.com (site contact on about/contact/legal pages since Nov 23, 2026; replaces aitoolgrade@proton.me)
- **Bio:** "The most thorough AI tools research on the web. Verified pricing · Documented features · Honest ratings"

### Persona accounts — RETIRED (November 22, 2026)
- The two persona X accounts are retired along with the persona bylines. Don't post from them,
  draft for them, or create new personas. Social posting is @aitoolgrade (brand) only.
- Old account details are in git history (before the persona-retirement commit) if you need them
  to deactivate the accounts.

### Social Strategy
- Post 1x per day per account during establishment phase — do NOT automate yet
- Brand account cross-posts every new article
- Space posts out — do not post all at once
- Automation via n8n + Claude Code Chrome DevTools MCP planned once accounts are established

### Article Attribution
- All articles: byline "AIToolGrade Team" (see Bylines & Authorship)
- Rich Nashawaty: listed as Founder on About page only (+ homepage Organization schema founder, url richnashawaty.com) — no bylines; every byline is "AIToolGrade Team" (personas retired Nov 22, 2026)

## X/Twitter Content Strategy

### Accounts
- @AIToolGrade — brand account, 3-4x per week

### Post Types by Account

**@AIToolGrade** (brand voice — authoritative, data-driven)
- Score highlights — share a score with the specific reasoning behind it
- Community sentiment — what Reddit/G2 users actually say about a tool
- Pricing alerts — changes, comparisons, value callouts
- Stat callouts — surprising numbers from reviews
- Month wrap — end of month roundup

### Content Rules
- Every post must link back to a specific review or aitoolgrade.com
- No prohibited language (game changer, revolutionary, unmatched, etc.)
- Posts are single tweets under 280 characters — not threads
- 1-2 hashtags max: #AITools #Productivity (use sparingly)
- Rest days: Day 6, 13, 20, 27 of each 30-day cycle

### 30-Day Calendar
A full 30-day content calendar exists at:
~/Desktop/ClaudeWork/aitoolgrade/x-calendar-30day.md
(It predates the persona retirement — use only the @AIToolGrade entries; skip the retired persona slots.)

After Day 30, rotate back to Day 1 — posts are evergreen.
Update stats and community sentiment pulls using the Sunday research brief.
> ⏸️ **Weekly research agent ON HOLD as of Dec 13, 2026**: no Sunday briefs until it is re-enabled. Re-enable steps are in `~/Desktop/ClaudeWork/aitoolgrade_research/CLAUDE.md`.

### Generating New Posts
When new content is published, generate posts for the @AIToolGrade brand account:
score + one specific insight + link. (Persona accounts retired Nov 22, 2026.)

## Schema Markup
All schema is implemented as JSON-LD in the <head> of each page. Do not add duplicate schema when updating pages.

### Implemented
- **Organization schema** — index.html (entity signal for Google)
- **Review schema** — all 35 review pages (eligible for star ratings in SERPs)
  - Includes: reviewRating, author, itemReviewed with applicationCategory + operatingSystem + offers
- **Article schema** — all 21 blog posts (eligible for article rich results)
  - Includes: headline, author (Organization — AIToolGrade Team), publisher (Organization), datePublished, dateModified
- **BreadcrumbList schema** — all review and blog pages

### When adding a new review page
Add Review schema with these required fields:
- reviewRating (ratingValue, bestRating: 10, worstRating: 0)
- author (Organization — "AIToolGrade Team", url https://aitoolgrade.com/)
- itemReviewed (SoftwareApplication with applicationCategory + operatingSystem + offers)
- datePublished and dateModified

### When adding a new blog post
Add Article schema with these required fields:
- headline
- author (Organization — "AIToolGrade Team", url https://aitoolgrade.com/)
- publisher (Organization — AIToolGrade)
- datePublished and dateModified

### Validation
Test any page at search.google.com/test/rich-results to confirm schema is valid.

## New Review Page Template Prompt
Use this prompt in Claude Code to build and deploy a new review page end-to-end.
Replace [TOOL NAME], [CATEGORY], and [SCORE] with the correct values.

Categories: AI Writing / AI Coding / AI Image / Automation / AI Video / Productivity
Byline: AIToolGrade Team (all pages — see Bylines & Authorship)

PROMPT TEMPLATE (copy from here):

[TOOL NAME] review page fully built and deployed on AIToolGrade.com

CONTEXT
- Project: AIToolGrade.com - read CLAUDE.md before starting
- Stack: vanilla HTML/CSS, no frameworks, all styles inline
- Working dir: ~/Desktop/ClaudeWork/aitoolgrade/
- Constraints: research-framing only, no hands-on testing claims, follow all prohibited language rules in CLAUDE.md

SUCCESS CRITERIA (ALL MUST BE TRUE)
1. review/[tool-name].html built - full content, score [SCORE]/10, pros/cons, pricing table, verdict box, Review schema, BreadcrumbList schema, "Researched by AIToolGrade Team" byline (no author link)
2. Nav Reviews dropdown updated in nav.js only (single source of truth — propagates to all pages; no per-page nav edits)
3. Card added to reviews.html and category/[CATEGORY].html
4. Row added to compare.html
5. Homepage [CATEGORY] count incremented by 1
6. sitemap.xml updated with new URL
7. Grep check run for prohibited language - zero results before deploying
8. All files git pushed and SSH deployed
9. Confirm live URL is accessible before stopping

OPERATING RULES
1. Read CLAUDE.md first - follow all conventions exactly
2. Output full task list before writing any code
3. Self-verify each step before moving to the next
4. Use existing review pages as templates for HTML structure and styling
5. Research tool from primary sources - official docs, pricing page, community feedback
6. Do not make hands-on testing claims - research-based framing only
7. Do not deploy until grep check passes
8. Confirm SSH deploy is live before stopping

DEPLOY COMMAND
SSH: ssh -p 65002 u877849432@145.79.4.163
Deploy: cd ~/domains/aitoolgrade.com/public_html && git fetch origin && git reset --hard origin/main

Begin by outputting your plan. Then execute end-to-end without checking in until done or genuinely blocked.

Final step after deploy: paste the live URL into Perplexity and ask — "Review [LIVE URL] for promotional language, unsupported claims, and anything that reads more like marketing than research-based analysis. Flag specific phrases that should be qualified or removed." Fix any flagged issues with a quick Claude Code prompt before promoting on social.


## Missing File Structure Details

### Additional Pages (root level)
- how-we-review.html - methodology page explaining research process
- contribute.html - contributor recruitment page
- contact.html, advertise.html - standard pages
- affiliate-disclosure.html, privacy-policy.html, terms-of-use.html, cookie-policy.html

### Author Folder
- author/aitoolgrade-x-profile.png, author/aitoolgradebanner.jpeg - brand X images
- Persona author pages and photos deleted Nov 22, 2026 (see Bylines & Authorship). No author pages exist.

### Image Folder
- img/reviews/ - pricing screenshots for review pages
- Files: cursor-pricing.jpg, grammarly-pricing.jpg, jasper-pricing.jpg, perplexity-interface.jpg, perplexity-pricing.jpg

### Review Page HTML Structure
Every review page must include:
1. head with meta, fonts, inline styles, Review schema, BreadcrumbList schema
2. Nav placeholder that loads `nav.js` (renders the full dropdown — all reviews, 6 categories — from the single source of truth; do not hardcode nav markup)
3. Review hero: breadcrumb, tool icon, name, category, score, verdict banner
4. Byline: Researched by AIToolGrade Team &middot; Last verified [Month Year] (plain text, no author link)
5. review-body div: related post callout, What is X, Who is it for, Key features, Pricing table, Score breakdown, Pros/cons, Verdict box
6. Footer 4-column grid

### Href patterns by file depth (for non-nav content links)
Nav links are generated by `nav.js` (server-relative depth detection) — these patterns apply only
to links authored in page content (breadcrumbs, in-body links):
- Root files: href="review/jasper.html"
- review/ and category/ files: href="../review/jasper.html"
- blog/ files: href="../../review/jasper.html"

### Schema required on every review page
1. Review schema - includes itemReviewed SoftwareApplication with applicationCategory + operatingSystem + offers
2. BreadcrumbList schema - Home > Reviews > Tool Name

### Schema required on every blog post
1. Article schema - author Organization (AIToolGrade Team), publisher Organization, datePublished, dateModified
2. BreadcrumbList schema - Home > Blog > Post Title


## Social Posting Workflow

When a new review or blog post is published, ask Claude to write posts for all three accounts.
Prompt: "Write X posts for [article name]"

### Social Drafts — Pending (status as of July 6, 2026)
Tracks which published pieces still need social posts written. **This is the biggest pool of
unrealized value right now: only ONE piece (ChatGPT Go vs Plus vs Pro) has drafts; every other
published piece below still needs posts written for all three accounts.**

**Drafted (posts written, not all posted yet):**
- **ChatGPT Go vs Plus vs Pro** — draft exists (`social-posts/chatgpt-go-vs-plus-vs-pro-posts.md`).
  PENDING FIX before posting: the Day 1 persona-account line (account now retired; drop it) still says Go "locks out reasoning
  models" — that's stale. Per the June 11, 2026 correction, GPT-5.5 Instant is the default base
  across all tiers (incl. Go); Go's real gap is features + no GPT-5.5 Pro, not a reasoning-model
  lockout. Reword that line before it goes out.

**Not yet drafted (need social posts):**
- ZoomMate review
- v0 by Vercel review
- OpenCode review
- v0 vs Lovable vs Bolt comparison post
- Cursor review refresh (June 16 re-score to 8.8)
- Perplexity Max vs Pro 2026 comparison (June 16)
- Notion AI pricing-blog refresh + Notion AI review refresh (June 19, re-score 8.4)
- Grok Imagine Video 1.5 review (June 21, 7.5) — note the safety-record framing; keep social sober/non-sensational, attributed, no operational detail
- Grok Imagine Video vs Runway vs Sora 2026 comparison (June 21) — same safety discipline
- aider review (June 23, 7.8) — angle: git-native workflow + free/BYOK; carries COI (built with Claude Code)
- GitHub Copilot Token Billing 2026 post (June 28) — angle: the meter changed, not the price; "control your own meter"; carries COI
- Claude Code review Sonnet 5 update (July 6, held 8.0) — angle: Sonnet 5 = new cost-efficient default alongside Opus 4.8 flagship; carries COI
- Claude Sonnet 5 vs Opus 4.8 vs GPT-5.5 comparison (July 6) — angle: near-Opus at ~40% price, route by task, no universal winner; carries COI; keep GPT-5.5 (not 5.6) as the comparison point
- SpaceX/Cursor acquisition post (July 14) — angle: the deal is **announced, not closed**; your editor still works; the real questions are data policy + direction, routed stay-or-go by user type. **SOCIAL DISCIPLINE (same bar as the Grok Imagine posts):** keep it sober and non-alarmist — do NOT post "your code trains Grok" (the piece explicitly says that goes beyond the evidence), do NOT frame it as flee-Cursor, do NOT crown Claude Code (COI). Attribute the $60B/Q3-close facts. @aitoolgrade = the stay-or-go framework + link (persona angles retired Nov 22, 2026).

### Post Types Per Article
1. Main post for @aitoolgrade
2. Follow-up post for @aitoolgrade (links to related content)
(Persona main/engagement posts retired Nov 22, 2026.)

### 4-Day Posting Cadence
- Day 1: @aitoolgrade main post
- Day 3-4: @aitoolgrade follow-up linking to related content

### Voice Guidelines Per Account
- @aitoolgrade: Authoritative, factual, links to article, no personality

### Engagement Post Rules
- No cross-account persona engagement (personas retired Nov 22, 2026)
- Keep them feeling natural — not scripted
- Space them out — do not post all at once

### No Automation
X posting is manual. Write posts in Claude.ai, copy and paste to each account.
Do not attempt to automate X posting via n8n or Claude Code.

PROMPT TEMPLATE (copy from here):

[TOOL NAME] review page fully built, deployed, and social posts generated for AIToolGrade.com

CONTEXT
- Project: AIToolGrade.com - read CLAUDE.md before starting
- Stack: vanilla HTML/CSS, no frameworks, all styles inline
- Working dir: ~/Desktop/ClaudeWork/aitoolgrade/
- Constraints: research-framing only, no hands-on testing claims, follow all prohibited language rules in CLAUDE.md
- Byline: AIToolGrade Team (Organization schema author, url https://aitoolgrade.com/)
- Category: [CATEGORY]

SUCCESS CRITERIA (ALL MUST BE TRUE)
1. review/[tool-name].html built - full content, score/10, pros/cons, pricing table, verdict box, Review schema, BreadcrumbList schema, "Researched by AIToolGrade Team" byline (no author link)
2. Nav Reviews dropdown updated in nav.js only (single source of truth — propagates to all pages; no per-page nav edits)
3. Card added to reviews.html and category/[CATEGORY].html
4. Row added to compare.html
5. Homepage [CATEGORY] count incremented by 1
6. sitemap.xml updated with new URL
7. Grep check run for prohibited language - zero results before deploying
8. All files git pushed and SSH deployed
9. Confirm live URL is accessible before stopping
10. Social posts file created at ~/Desktop/ClaudeWork/aitoolgrade/social-posts/[tool-name]-posts.md
11. Email summary sent to richn33@gmail.com with live URL and social posts

SOCIAL POSTS TO GENERATE (save to file)
Following the voice guidelines in CLAUDE.md, generate:
- @aitoolgrade main post (authoritative, factual, links to review)
- @aitoolgrade follow-up post (links to related content on site)

POSTING CADENCE (include in social posts file)
- Day 1: @aitoolgrade main
- Day 4: @aitoolgrade follow-up

OPERATING RULES
1. Read CLAUDE.md first - follow all conventions exactly
2. Output full task list before writing any code
3. Self-verify each step before moving to the next
4. Use existing review pages as templates for HTML structure and styling
5. Research tool from primary sources - official docs, pricing page, community feedback
6. Do not make hands-on testing claims - research-based framing only
7. Do not deploy until grep check passes
8. Confirm SSH deploy is live before stopping
9. Create social-posts/ folder if it does not exist
10. Send completion email via Gmail MCP to richn33@gmail.com with live URL and path to social posts file

DEPLOY COMMAND
SSH: ssh -p 65002 u877849432@145.79.4.163
Deploy: cd ~/domains/aitoolgrade.com/public_html && git fetch origin && git reset --hard origin/main

Begin by outputting your plan. Then execute end-to-end without checking in until done or genuinely blocked.

Final step after deploy (before generating social posts): paste the live URL into Perplexity and ask — "Review [LIVE URL] for promotional language, unsupported claims, and anything that reads more like marketing than research-based analysis. Flag specific phrases that should be qualified or removed." Fix any flagged issues with a quick Claude Code prompt before promoting on social.

## Schema Markup
All schema is JSON-LD in the head of each page. Do not add duplicate schema.

Required on every review page:
1. Review schema - reviewRating + author + itemReviewed (SoftwareApplication with applicationCategory + operatingSystem + offers)
2. BreadcrumbList schema - Home > Reviews > Tool Name

Required on every blog post:
1. Article schema - headline + author Organization (AIToolGrade Team) + publisher Organization + datePublished + dateModified
2. BreadcrumbList schema - Home > Blog > Post Title

Organization schema on index.html only.
Validate at: search.google.com/test/rich-results

## Factual Accuracy Rules
- Never claim a specific number of tools evaluated unless documented
- Do not claim personal hands-on testing of any tool
- Rich Nashawaty bio: 20 years in SEO, search strategy, content, digital growth
- Do not add biographical details beyond what is established

## Pricing Last Verified

All pricing verified May 2026. Update this table when pricing changes are confirmed.

| Tool | Last Verified | Notes |
|---|---|---|
| ChatGPT | May 2026 | 7-tier structure — Free, Go $8, Plus $20, Pro $100, Pro $200, Business $20-25, Enterprise |
| Cursor | June 2026 | Credit-based since June 2025 — ~225 usable requests at Pro when selecting frontier models manually. June 1, 2026 Teams restructure: Teams Standard $40/seat (split credit pools — Composer/Auto vs third-party frontier models), Teams Premium NEW $120/seat ($96 annual), Enterprise custom |
| Grammarly | May 2026 | Premium renamed to Pro, Business replaced by Enterprise |
| Perplexity | May 2026 | Max $200 tier added, Comet browser now free |
| ElevenLabs | July 2026 | Credit-based (~1 char ≈ 1 credit; Flash/Turbo discounted; credits reset monthly, no rollover). Free $0/~10k · Starter $6/~30k · Creator $22/~121k · Pro $99/~600k · Scale $299/~1.8M · Business $990/~6M · Enterprise custom. Annual ≈ 2 months free. Low-latency TTS pricing gated to Business on self-serve. NOTE: earlier brief figures (Scale ~$330, "1 credit = 2 chars") were STALE — corrected at source. Feb 2026 $500M raise (~$11B) → ~50% price cut, so current tiers are already the discounted ones |
| Jasper | May 2026 | Boss Mode discontinued, Starter gone, Creator $49/Pro $69 |
| Notion AI | May 2026 | $10 add-on gone since May 2025, full AI requires Business $20/user/month |
| n8n | Nov 22, 2026 | Prices in € as listed on n8n.io/pricing, annual-billed: Starter €20/mo (2.5K executions) · Pro €50/mo (10K) · Business €667/mo (40K, **self-hosted only**, n8n-hosted waitlist) · Enterprise contact sales. Annual toggle says "Save 17%"; **monthly-billed prices did not render — still [confirm on official pricing page]**. Community Edition self-hosted from GitHub, no plan price listed. Old figures (€24/€60/€800, Business 500K executions) were STALE |
| Zapier | Nov 22, 2026 | USD, per zapier.com/pricing: Free 100 tasks · Professional $19.99/mo annual / $29.99 monthly (750 tasks) · Team $69 annual / $103.50 monthly (2,000 tasks, 25 users) · Enterprise via sales. Overage 1.25× base (annual) / 2.5× (monthly). Agents + Chatbots are separate add-ons. (Used for the n8n vs Zapier table; review/zapier.html itself NOT refreshed against this) |
| Copy.ai | Nov 22, 2026 | copy.ai/prices: **no free plan.** Chat $29/mo monthly or $24/mo annual ($288/yr), 5 seats, unlimited Chat words · Growth $1,000/mo billed $12,000/yr (75 seats, 20K workflow credits) · Expansion $2,000/mo ($24,000/yr, 150 seats, 45K) · Scale $3,000/mo ($36,000/yr, 200 seats, 75K) · Enterprise custom (demo). Growth+ showed annual-billed only |
| Writesonic | Nov 22, 2026 | Repositioned as "AI Search Visibility Platform." Starter $79/mo annual (self-serve "from $99/mo" monthly) · Basic $199 annual · Growth $399 annual · Enterprise custom; annual "Save 20%"; Basic/Growth monthly **did not render — [confirm on official pricing page]**. **No free plan; 7-day trial, card required** (FAQ, verbatim). Self-serve tracks 3 AI platforms (ChatGPT, Gemini, AI Overviews); all 8 Enterprise-only. Old figures (Free forever / ~$20 Starter / Lite $39 / Standard ~$79 / Professional $249, "no credit card") were STALE. Chatsonic/Botsonic/Photosonic/templates/Ahrefs integration/credits NOT on current pricing page — unverified |

All tools verified May 25, 2026 via research agent brief — no new changes beyond what was updated May 19-20.

**Model versions verified:** June 11 2026 — GPT-5.5 Instant is default across all tiers (including Go and Free); GPT-5.5 Pro = Pro/Business/Enterprise/Edu only. (The pricing table tracks tiers/prices, not per-tier model versions — this line is the source of truth for ChatGPT model assignments.) Model assignments and promo expirations are fast-drift facts — re-verify against OpenAI's own posts before publishing any ChatGPT/OpenAI content. (This pass caught a GPT-5.3→5.5 drift that secondary sources had stale.)

## Long-Term SEO Strategy
Key Google ranking systems:
1. Helpful Content System - every piece must genuinely help someone decide whether to use a tool
2. Reviews System - screenshots, specific observations, methodology transparency
3. Link Analysis - quality inbound links from relevant sources required for competitive queries

Near-term: screenshots on remaining reviews, methodology callout box, keep adding content
Medium-term: contributor bylines, outreach for links from AI newsletters
Longer-term: topic clusters, deep comparison posts (2000+ words)

Content published to date: 38 reviews, 23 blog posts, 1 comparison page, 1 resources page
(Re-counted from disk July 14, 2026 — was stale at 37/21. ✅ **Tree drift RESOLVED July 15, 2026**:
`review/ollama-open-webui.html` (July 7, Productivity, 8.4) and `blog/spacex-cursor-acquisition-2026.html`
(July 14) are now both in the File Structure tree, and the Productivity count reads 8. All six category
counts were re-derived from the category pages and match; only Productivity had drifted.)
Next content priorities (from May 24, 2026 session):
- Monitor Search Console in 2-3 weeks for position movement on Notion AI, Copy.ai, Midjourney rewrites
- Monitor CTR improvement on Bolt.new and ChatGPT vs Claude
- Next rewrite candidates: identify from next Search Console export

## Content Queue (updated June 12, 2026 session — reconciled against the v0 research brief)

### End-of-session reconciliation — June 28, 2026
Verified the queue/Completed/counts against the actual repo (filesystem + `git log`), not just the session notes. Net result: most items were already logged correctly by per-item housekeeping; the corrections below are the only deltas.

- **⚠️ CORRECTION — Marpipe review and "Best AEO Tools 2026" anchor were NOT built this session.** Despite being listed as session deliverables in the consolidation prompt, **neither exists** — no `review/marpipe.html`, no `blog/best-aeo-tools-*.html`, no Conductor file, and **no commit** for any of them (`git log --all` clean of marpipe/aeo/conductor). They remain **OPEN / queued ideas**, not done. **There is no AEO anchor on the site yet**, so any "AEO cluster phase 2" work is contingent on building the anchor first. Do not mark these done until the files + commits exist.
- **✅ Site-wide consistency audit — COMPLETE this session** (already detailed in the C2/C4 bullets below + the June 28 Search Console entries; not re-logged here to avoid duplication): **C1** FAQ-schema copy clean (0 findings) · **C2** frontier baseline DONE (10/10 AI-Coding pages → Opus 4.8 88.6% / GPT-5.5 ~82.6% / Gemini 3.1 Pro 80.6%; cost-multiples recomputed ~8x; claude-code.html score **HELD 8.0**) · **C3** Windsurf→Devin Desktop DONE · **C4** score-ghost sync DONE (Copy.ai 7.3, Writesonic 8.0, Midjourney 7.8 [de-crowned on image surfaces], Zapier 8.1, n8n 8.3, Synthesia 8.0) · homepage **Cursor 9.5→8.8** stray fixed.
- **🔁 REUSABLE LESSON (record once, apply forever): after ANY re-score or score change, grep the OLD number site-wide before declaring done.** Scores leak onto surfaces an enumerated checklist misses — homepage hero score-bars, featured-review cards, the comparison table, and blog listicles. A **canonical-anchored re-grep** (take the review page's number as truth, grep the old value everywhere) beats walking a fixed surface list — it's what caught the Cursor 9.5 homepage card + table + the best-free-ai-tools listicle badge, and the Claude Code 88.6% leaks onto grok-build/category/reviews.
- **Queue dedup — Itential FlowAI is listed twice:** **HIGH** under the June 28 brief (line ~"Itential FlowAI review — HIGH") and **LOW** under the June 19 brief. The HIGH entry is current (it "graduated"); the LOW one is superseded — treat FlowAI as one **HIGH** item.
- **OpenCode vs Cursor vs Claude Code comparison — READY to build.** Scores are fresh (OpenCode 8.4 / Cursor 8.8 / Claude Code 8.0) AND the frontier baseline is now current after the C2 sweep, so there's no stale-anchor blocker. AIToolGrade Team; COI box (Claude Code); use-case routing, no universal winner.
- **AEO / ad-marketing cluster — decisions to make at build time:** (1) **category decision** — whether to create a new "Ad &amp; Marketing Tools" / "AEO" category vs. folding into an existing bucket; this gates how Marpipe + the AEO anchor + Conductor get filed. (2) **Conductor AI — NOT a standalone review** (enterprise procurement, no real monetization path) — fold it into AEO comparison content only. (3) **AEO phase 2** (individual graded reviews — Profound, Otterly.AI, Peec AI, xSeek) is **contingent on first building the anchor AND it earning traffic** — don't start phase 2 before the anchor exists.
- **Bolt model menu** was left **version-agnostic** in the C2 sweep (live menu couldn't be verified) — re-verify the real Bolt model lineup at bolt.new when convenient and pin it.

### Remaining queue (OPEN)
- **Keep dev files out of the web root — OPEN (flagged Nov 22, 2026).** The deploy is `git reset --hard origin/main` inside `public_html`, so every repo file ships to the public web root: CLAUDE.md, AIToolGrade-*-Briefing.md, x-calendar-30day.md, affiliate-tracker.md, SKILL.md, screenshot-*.md, the `.py` scripts, `social-posts/` (.md/.csv). These were publicly readable (HTTP 200) until Nov 22, 2026. **Stopgap in place:** `.htaccess` (commit afd1ea6) returns 403 for `*.md`, `*.csv`, `*.py` and `social-posts/`. That's a patch: it fails open if `.htaccess` is lost or a new dev-file type is added. **Real fix:** exclude dev files from the deployed tree entirely. Options: (a) move the site into a `public/` subfolder of the repo and point the deploy at it (sync `public/` into public_html, or symlink); (b) clone the repo outside public_html and rsync only site files in, with an exclude list; (c) keep dev files in a separate private repo/folder. After the fix, re-test that the dev-file URLs return 404 and the site pages still return 200.
- **Reconcile scoring methodology — OPEN (flagged Nov 23, 2026).** about.html + how-we-review.html disagree on category names (Output Quality vs Integration/Support & Docs) and how-we-review doesn't publish weights; some overall scores differ from the 5-category average (e.g. Lovable 8.1 vs 8.0 avg). Decide canonical categories + weights (or state "simple average"), make both pages agree. The about.html "How we score" section currently says this openly; update it once resolved.
- **Writesonic Value re-score — OPEN (flagged Nov 22, 2026).** The Nov 22 refresh corrected facts only; the **8.0 score (Value 8.0) was set against the old pricing** (~$20 entry + free plan) and has **NOT been re-run** against the current $79 annual / $99 monthly entry with no free plan. The live review carries a visible note saying so. Re-run the rubric (score checkpoint — pause before writing), then remove the note and, if the score moves, do the canonical-anchored re-grep across index/compare/reviews/category/writing + listicles.
- ~~**Monthly-price gaps**~~ ✅ **RESOLVED Nov 22, 2026 (QA patch, commit 443665c).** The "[confirm on official pricing page]" cells (n8n Starter/Pro/Business monthly + vs-Zapier row; Writesonic Basic/Growth monthly + Jasper/Copy.ai comparison cells; Lovable top-ups) now read "See official pricing" and link to each vendor's pricing page. No numbers were guessed. If a monthly toggle renders on a future fetch, the actual figures can replace the links.
- ~~**Unverified Writesonic / Copy.ai claims**~~ ✅ **RESOLVED Nov 22, 2026.** Jasper: the "can't browse URLs" point is now framed as this review's May 2026 claim to confirm on Jasper's site, and Writesonic's official "Deep web research" mode (writesonic.com/ai-article-writer, checked Nov 22) is cited instead of "live research" (commit 443665c). Copy.ai: the free-tier / "2,000 words, no credit card" claims were removed after a live check of copy.ai/prices (no free plan; Chat $29/mo or $24/mo annual) (commit 443665c). The stale Writesonic framing on the Copy.ai page was fixed in the leftover cleanup pass (see Completed).
- ~~**aider review**~~ ✅ DONE June 23, 2026 — AI Coding, **7.8**, AIToolGrade Team. Git-native CLI agent; momentum caveat foregrounded; COI box. See Completed + Search Console below.
- ~~**review/notion-ai.html pricing refresh**~~ ✅ DONE June 19, 2026 (re-scored 8.6 → 8.4, Value-only) — see Completed + Search Console below.
- ~~**cursor-vs-windsurf-vs-github-copilot verdict re-eval**~~ ✅ DONE June 24, 2026 (dateModified 2026-06-24) — REFRESH of the existing comparison (same URL/slug/AIToolGrade Team byline). Folded in: (1) the **Windsurf → Devin Desktop rebrand** (Cognition retired the Windsurf brand June 2, 2026; ACP openness running Codex/Claude Agent/OpenCode; ownership backstory Google ~$2.4B team poach + Cognition ~$250M acquisition; Cascade EOL July 1 2026 → Devin Local) stated prominently up top + throughout, historical Windsurf refs kept legible for search, transition framed as uncertain; (2) **June 2026 pricing** — Cursor Teams restructure (Standard ~$32 / Premium ~$96 per seat annual, two usage pools, eff. July 1 renewals) + individual tiers (Pro $20 / Pro+ $60 / Ultra $200, JetBrains support since March 2026); Copilot flex billing live June 1 + new $100 Max (backlash attributed neutrally — 400+ comments / ~900 downvotes / 10–50× agentic projections); Devin Desktop Free/Pro $20/Max $200; (3) **verdict re-eval** — no single universal winner, route by use case, rebrand carried, no stale winner language; (4) **score reconcile** (see below). All verified at source (cursor.com/Cognition coverage, GitHub blog/Visual Studio Magazine, devin.ai). Prohibited-language + superlative scan clean; Article/BreadcrumbList schema valid; TOC anchors fixed; sitemap lastmod 2026-06-24. Committed 7b03723, pushed, SSH force-pulled; live HTTP 200 confirmed. Perplexity editorial check: pending user's manual run. See Search Console below.
  - **GitHub Copilot score reconcile — RESOLVED: canonical = 8.9.** `review/github-copilot.html` is the source of truth (ratingValue 8.9, verdict 8.9, sidebar 8.9, breakdown 9.0/8.0/9.5/9.5/8.5 = 8.9). CLAUDE.md File Structure tree was already 8.9 (correct); the **stale 8.8 was on category/coding.html, compare.html, and reviews.html** (and the comparison post itself). Synced all four display surfaces up to **8.9**. The 8.9-vs-8.8 split is closed.
  - **Windsurf score reconcile — RESOLVED to canonical 8.2.** The review page (and the File Structure tree) carry **8.2**, but the comparison, category/coding.html, compare.html, and reviews.html all displayed a stale **9.1** (the old de-facto "winner" crown). Reconciled all four to **8.2** per "display = review page." NO re-score — this is a display sync to the existing review value. (Note: the review's 8.2 itself predates the rebrand — flagged for refresh below.)
  - **Cursor Teams/Business naming:** the comparison now uses the June 2026 "Standard / Premium seat" terminology (matches cursor.com); the broader Cursor-review/pricing-blog naming reconcile is carried by those pages' own June 12 refresh and was not re-touched this pass.

- ~~**review/windsurf.html refresh for the Devin Desktop rebrand**~~ ✅ DONE June 24, 2026 (dateModified 2026-06-24) — REFRESH in place (same URL/slug/AIToolGrade Team byline; AI Coding). Reframed around Devin Desktop (Cognition's June 2, 2026 OTA rebrand) while keeping "Windsurf" legible for search; verified at devin.ai/devin.ai/pricing/docs.devin.ai. Added rebrand callout + COI box + Agent Command Center/ACP section + Cascade EOL (July 1) section; SWE-1.5→SWE-1.6; pricing Free/Pro $20/Max $200/Teams $80+$40 (quota-based). **Score held at 8.2 — no change** (Integration 8.5→9.0 for ACP openness vs Support&amp;Maturity 6.5→6.0 for transition/Cascade EOL roughly cancel; within 0.2, no checkpoint pause). **Card-copy sync DONE** on category/coding.html, compare.html, reviews.html (was "Cascade/windsurf.com" → now "Windsurf (Devin Desktop)/devin.ai/desktop" + open-multi-agent framing) — this closes the card-copy part of the stale-Windsurf follow-up. See Completed + Search Console below. **STILL OPEN (remaining sweep):** other stray "Windsurf/Cascade" references beyond the three cards — cursor-pricing-2026 + best-ai-coding-agents-2026 + (already-done) claude-code-vs-cursor-vs-github-copilot posts; nav.js label still reads "Windsurf" (kept deliberately for search; revisit). Folds into the broader AI-Coding stale-reference sweep.
- ~~**coding-cluster frontier-baseline sweep**~~ ✅ **DONE — marked complete July 15, 2026** (header reconciled to match its own sub-bullets: the C2 mechanical sweep covered 9 pages + review/claude-code.html = **10/10**, which the C2 audit line already recorded as DONE. The parent had been left reading OPEN, contradicting its children.) Original scope, carried from the June 24 DeepSeek V4 refresh: The DeepSeek refresh dropped stale "near-parity" framing and re-baselined to the current closed frontier (Opus 4.8 ~88.6%, Fable 5 ~95.0%). Other AI Coding pages may still compare to a stale frontier (Opus 4.6/4.7, GPT-5.x snapshots). Sweep review/claude-code, the coding comparison posts, and best-ai-coding-agents-2026 for outdated frontier baselines and re-anchor to Opus 4.8 / Fable 5.
  - **June 28, 2026 — scoped by the consistency audit (this IS audit Category C2).** Confirmed ~10 pages anchored on a stale frontier: review/claude-code.html (built throughout on Opus 4.7 + Opus 4.6 for the 1M-context GA claim — biggest target; refreshing the model version likely means re-checking the 87.6% SWE-bench figure and possibly the score → its own checkpoint), review/kimi-code.html, review/minimax-m3.html (internally mixed: Opus 4.7 anchor but one Opus 4.8 ref), review/claude-cowork.html, review/opencode.html, review/bolt.html (also Gemini 1.5 Pro + GPT-4o), blog/chatgpt-vs-claude-vs-perplexity.html (Opus 4.6 + **GPT-5.4** benchmark table + "closer than ever" parity written against old models), blog/best-ai-coding-agents-2026.html, blog/grok-build-vs-codex-vs-claude-code-2026.html, blog/claude-code-vs-cursor-vs-github-copilot-2026.html. Use review/deepseek-v4.html as the corrected template.
  - **✅ DONE June 28, 2026 — C2 mechanical sweep deployed (9 of 10 pages), commit 1d7a58b, live HTTP 200.** Refreshed stale model names + benchmarks to verified June-2026 figures (Opus 4.8 = 88.6% SWE-bench Verified, $5/$25, 1M ctx; GPT-5.5 = ~82.6%, wins Terminal-Bench 2.1; Gemini 3.1 Pro = 80.6%). **NO AIToolGrade review scores changed** — all ratingValues verified intact (model-version copy updates don't re-score the tool). The 9: chatgpt-vs-claude-vs-perplexity (4.6/GPT-5.4 table → 4.8/GPT-5.5; "closer than ever" recalibrated to a use-case split, added a Terminal-Bench 2.1 row where GPT-5.5 wins), grok-build-vs-codex (GPT-5.5's stale 88.7% → ~82.6% flips the SWE-bench winner to Opus 4.8 88.6%; Codex keeps Terminal-Bench + speed → still a split), best-ai-coding-agents + claude-code-vs-cursor (Claude Code 80.8%/87.6% Opus 4.7 → 88.6% Opus 4.8; 128K GPT-4o default → current backends), kimi-code + minimax-m3 (Opus 4.7 → 4.8 throughout; **cost multiples recomputed on Opus 4.8's $5/M input — 25x→~8x, 12x→~8x; SWE-bench gap 7.4→8.4 pts vs 88.6%**; pricing tables $15/$75 → $5/$25), claude-cowork (Opus 4.7 → 4.8, current flagship), opencode ("Opus 4.7 model lead" → 4.8). **bolt — source-verification was DECLINED (web search blocked); per the fallback rule the model menu was made version-agnostic** ("a current Claude model is the default… check bolt.new for the current lineup"; GPT-4o/Gemini 1.5 Pro dropped) rather than blindly bumped, and the Jan-2026 changelog kept as dated history. **claude-cowork — also could not web-verify; updated to Opus 4.8 on the documented "same model Anthropic offers through its API" basis** (current flagship). Card-sync: reviews.html + category/coding.html DeepSeek/Kimi/MiniMax excerpts → Opus 4.8 (to not contradict the edited reviews). dateModified 2026-06-24 + visible "June 2026" + sitemap lastmod 2026-06-24 on edited pages; prohibited/superlative scan clean; JSON-LD valid.
  - **✅ DONE June 28, 2026 — review/claude-code.html frontier refresh deployed (commit 35a95bd), live HTTP 200.** Verified via the claude-api reference that **Opus 4.8 (`claude-opus-4-8`, $5/$25, 1M ctx, released May 2026) is Claude Code's current flagship**; Sonnet 4.6 / Haiku 4.5 current (Fable 5 above Opus but suspended/reference-only — not recommended) **[SUPERSEDED July 1, 2026: Fable 5 redeployed, metered $10/$50 via credits; no longer "offline". Opus 4.8 remains the practical flagship — Fable is the expensive specialist.]**. Swapped Opus 4.7 → 4.8 and 87.6% → 88.6% SWE-bench throughout (meta, verdict banner, pros, features, pricing tiers, What-Changed callout, benchmark table, sidebar, stat box, COI); dropped the dated "1M context GA March 2026 with Opus 4.6" framing (1M is now a standard current feature); Pro-tier default Sonnet 4.5 → 4.6. COI box preserved (model version refreshed inside it). **SCORE CHECKPOINT — HELD at 8.0** (delta 0.0): re-ran the 5-dim rubric (Ease 7.0 / Features 9.5 / Value 7.0 / Integration 8.5 / Support 8.0 = 8.0); only the underlying default model improved incrementally at the **same subscription price**, product experience unchanged → no movement, well within the 0.2 threshold. NO re-score → no ratingValue sync needed (held 8.0). The only "Opus 4.7/87.6%" left on the page is the intentional "up from Opus 4.7's 87.6%" historical line in the What-Changed callout. dateModified 2026-06-24; "verified June 2026"; sitemap lastmod 2026-06-24. **Card-sync follow-on (commit f076a75):** reconciled every cross-referencing surface to the canonical 88.6%/Opus 4.8 — category/coding.html (Claude Code card + Grok Build card's "vs Claude Code"), reviews.html (Claude Code card desc + "Opus 4.7" tag + Grok Build card), and review/grok-build.html (meta + con-item + community quote: Claude Code 87.6→88.6, **Codex CLI 88.7→~82.6** matching the verified GPT-5.5 figure + the sibling blog; reworked the "17 points below both" framing). Site-wide grep confirms **zero remaining stale Claude Code 87.6% / Codex 88.7%**. Prohibited/superlative scan clean; schema valid on all touched pages.
  - **✅ C2 / coding-cluster frontier-baseline sweep COMPLETE (June 28, 2026).** All 10 pages done — the 9-page mechanical sweep (commit 1d7a58b) + this claude-code.html refresh (35a95bd) + the cross-reference card-sync (f076a75). No AI-Coding page presents a stale frontier (Opus 4.6/4.7, GPT-5.4, GPT-4o, Gemini 1.5) as current; the cluster is anchored to Opus 4.8 (88.6%) / GPT-5.5 (~82.6%) / Gemini 3.1 Pro (80.6%). The only out-of-scope leftovers (ChatGPT/Perplexity GPT-4o product-model refs — see the C2 Search Console entry) are a *separate, non-coding* item, deliberately not part of this sweep.
  - **Out-of-scope leftovers flagged (NOT in the 9; report-only):** stale **GPT-4o-as-current-ChatGPT** refs on review/chatgpt.html (:239 free tier, :265), blog/best-free-ai-tools-2026.html (:130), blog/best-free-ai-tools-students-2026.html (:206/:277) — should become GPT-5.5 per the model-version source-of-truth line, BUT ChatGPT's free-tier model is a fast-drift fact: re-verify against OpenAI before editing. Also review/perplexity.html (:221) lists "GPT-4o, Claude Sonnet, Mistral" as Pro's model menu (likely stale). Legitimate/leave: review/aider.html (:294 intentionally lists aider's stale pre-2026 guidance), review/writesonic.html (:306 GPT-4o-mini is Writesonic's actual free model), review/bolt.html (:330 dated changelog).

#### New brief items (logged June 28, 2026 — alongside the GitHub Copilot Token Billing post, now DONE)
- ~~**GitHub Copilot Token Billing 2026 post**~~ ✅ DONE June 28, 2026 — see Completed + Search Console below.
- **Itential FlowAI review** — **HIGH** (graduated from the last brief). IT/network automation. Verify the tool/positioning at scoping; Automation category.
- **"OpenCode vs Cursor vs Claude Code" comparison** — **MEDIUM**. Scores are fresh (OpenCode 8.4 / Cursor 8.8 / Claude Code 8.0). AIToolGrade Team; COI box required (Claude Code). Use-case routing, no universal winner; pairs naturally with this billing post.
- **"Best AI Agents for Infrastructure Operations" post** — **MEDIUM**. Best-of/listicle that clusters FlowAI + n8n + Microsoft Agent 365 (existing reviews). AIToolGrade Team.
- **JetBrains Mellum2 review** — **MEDIUM**. JetBrains' coding model; AI Coding category. Verify positioning at scoping.
- **NVIDIA Nemotron 3 Ultra review** — **MEDIUM**. Open-weight model; AI Coding. Verify benchmarks/weights availability before building; carry vendor-reported qualifiers like the MiniMax M3 pass.
- **Wordtune review** — writing-category gap (only 4 AI Writing reviews) and monetizable. AIToolGrade Team; AI Writing category.
- **local-LLM / Ollama post** — [VERIFY-low]. Subscription-fatigue angle (pairs with this billing post's "control your own meter" / local-LLM section). Confirm demand before committing.

#### Weekly brief — logged July 12, 2026
> Status as of July 15, 2026: **TWO of this brief's items are now DONE** — the **SpaceX/Cursor acquisition post**
> and the **GPT-5.6 / Fable 5 / Gemini comparison** (both in Completed). The remaining **FOUR are still OPEN**:
> **ZCode review**, **Meta Muse [VERIFY]**, **Google Video Remix**, and the **ChatGPT 7-tier pricing refresh** —
> none built, none source-verified beyond what's noted per item. Do not mark anything below done until the
> file + commit exist.

- ~~**"SpaceX's Cursor Acquisition: What It Means for Developers" analysis post**~~ ✅ **DONE July 14, 2026** — `blog/spacex-cursor-acquisition-2026.html`, AIToolGrade Team. See Completed for the full entry.
- **ZCode review** — **OPEN**. AI Coding category. [VERIFY at primary source before building] — confirm the product actually exists under that name, its pricing, and its model backing; the category is crowded with near-name collisions, so pin the vendor URL first. AIToolGrade Team.
- ~~**GPT-5.6 / Fable 5 / Gemini comparison**~~ ✅ **DONE July 15, 2026** — `blog/gpt-5-6-vs-claude-fable-5-vs-gemini-3-1-pro-2026.html`, AIToolGrade Team. See Completed for the full entry. **BOTH prior blockers cleared before build:** (1) **GPT-5.6 went GA July 9, 2026** (ChatGPT Plus+, Codex, API, GitHub Copilot) — the "still limited-preview / unofficial extrapolation, don't build" rule is now SUPERSEDED for a *standalone GPT-5.6 post*. (It still holds for the Sonnet 5 comparison, which correctly stays vs **GPT-5.5** and was NOT retro-fitted.) The comparison uses **Gemini 3.1 Pro** (verified/GA) as the third model; **Gemini 3.5 Pro remains unconfirmed** and is flagged imminent-but-unverified, not headlined. (2) **Fable 5 metered-availability reconciliation was satisfied** — the site-wide "suspended/offline/reference-only" framing was already corrected in the July 15 Fable 5 reconcile pass (see Completed), so the prerequisite was met.
- **Meta Muse** — **OPEN / [VERIFY]**. Explicitly flagged VERIFY in the brief. Confirm existence, positioning, and category placement at primary source before any build decision. Follows the documented house rule: single weak source → **park it**, don't publish.
- **Google Video Remix** — **OPEN**. AI Video category. Verify at primary source (product page + pricing) before building; carry vendor-reported qualifiers per the MiniMax M3 precedent.
- **ChatGPT 7-tier pricing update** — **OPEN**. Maintenance refresh, not net-new. The pricing table currently records the ChatGPT 7-tier structure as verified **May 2026** (Free, Go $8, Plus $20, Pro $100, Pro $200, Business $20-25, Enterprise) — re-verify at openai.com and propagate to `review/chatgpt.html` + the three ChatGPT tier-comparison posts. Note the standing correction: **GPT-5.5 Instant is the default base across all tiers incl. Go** — Go's gap is features + no Pro model, NOT a reasoning-model lockout. Any score movement triggers a checkpoint.

#### Weekly brief — logged July 6, 2026
**HIGH / timely:**
- ~~**Claude Sonnet 5 → review/claude-code.html update**~~ ✅ DONE July 6, 2026 (THIS pass; dateModified 2026-07-06, "verified July 2026"). Added Sonnet 5 (claude-sonnet-5, launched June 30, 2026) as the new cost-efficient **default** alongside the unchanged Opus 4.8 flagship: new Key-Features paragraph (SWE-bench Pro 63.2% vs Opus 4.8's 69.2%; leads on GDPval-AA v2; "near-Opus agentic at ~40% of Opus's API price"; API $2/$10 intro through Aug 31 → $3/$15 vs Opus $5/$25; 1M context; effort levels low→x-high; updated-tokenizer ~1.0–1.35x caveat, intro pricing ~cost-neutral vs Sonnet 4.6), Pro-row default Sonnet 4.6→Sonnet 5, pricing intro + What-Changed box + affiliate blurb + sidebar (Default model: Sonnet 5 / Flagship: Opus 4.8) + meta description. **Opus 4.8 / 88.6% content left fully intact** (18 Opus 4.8 + 10 "88.6%" refs). Did NOT present Sonnet 5 as displacing Opus 4.8; did NOT recommend Fable/Mythos (stay offline) **[SUPERSEDED July 1, 2026: Fable 5 redeployed, metered $10/$50 via credits; no longer "offline". The not-recommended-as-daily-driver conclusion still holds, but on cost/classifier-reroute grounds, not availability.]**. **SCORE CHECKPOINT — HELD at 8.0.** Re-ran the 5-dim rubric on only what changed: a stronger default (Sonnet 5 near-Opus) at the *same subscription price* + a cheaper near-Opus API option nudges Value 7.0→~7.5 → computed **8.1** (Ease 7.0 / Features 9.5 / Value 7.5 / Integration 8.5 / Support 8.0). Delta +0.1, within the 0.2 threshold → held at 8.0, no ratingValue change. The subscription pricing structure (Pro $20 / Max $100·$200 / Team Premium $125) and the main Value drag (≈3x Cursor team pricing) are unchanged, so the improvement is real but incremental. Prohibited/superlative scan clean; both JSON-LD blocks valid (Review ratingValue 8.0, dateModified 2026-07-06; BreadcrumbList); COI box preserved. **Committed 9618305, pushed, SSH force-pulled to Hostinger; live HTTP 200 confirmed** (Sonnet 5 present, Opus 4.8 intact, "Last verified July 2026", ratingValue 8.0). Sitemap lastmod bumped to 2026-07-06.
- ~~**"Claude Sonnet 5 vs Opus 4.8 vs GPT-5.5" comparison**~~ ✅ DONE July 6, 2026 (datePublished/dateModified 2026-07-06) — `blog/claude-sonnet-5-vs-opus-4-8-vs-gpt-5-5-2026.html`, AIToolGrade Team. COMPARISON blog post (NOT a review; not in nav.js/compare.html; no count change). Target KW "claude sonnet 5 vs opus 4.8" (secondary: "claude sonnet 5 vs gpt-5.5", "claude sonnet 5 benchmarks"). Built from the github-copilot-token-billing structural template + FAQPage schema. **ANGLE held:** Sonnet 5 collapses the price-performance frontier (near-Opus agentic at ~40% of Opus's price) → route by task, NO universal winner. **Routing:** Sonnet 5 = most agentic/day-to-day coding + value (SWE-bench Pro 63.2%); Opus 4.8 = capability ceiling, hardest reasoning/accuracy-critical/cyber (69.2%); GPT-5.5 = terminal/CLI (Terminal-Bench 2.1 83.4% vs 80.4%) or OpenAI ecosystem. **ACCURACY GUARDRAILS honored:** SWE-bench **Pro** used throughout + explicitly flagged as a DIFFERENT test from **Verified**; Opus Verified kept consistent with the site at **88.6%** (referenced only via the Claude Code review, NO conflicting Opus number, NO unverified Sonnet 5 Verified figure introduced); cross-vendor set = GPT-5.5 + Gemini 3.5 Flash (system card), with GPT-5.6/Gemini-3.5-Pro named ONLY in the "that would be unofficial extrapolation, so we don't" disclaimer; tokenizer caveat present (~1.0–1.35x tokens, intro pricing ~cost-neutral vs Sonnet 4.6); Fable 5/Mythos 5 noted above-Opus but OFFLINE/reference-only, Opus 4.8 = usable flagship **[SUPERSEDED July 1, 2026: Fable 5 redeployed, metered $10/$50 via credits; no longer "offline" — the post's 3 Fable surfaces were corrected July 15, 2026. Opus 4.8 remains the *practical* usable flagship; thesis unchanged.]**. **GPT-5.5 pricing** initially shipped ~$5/$30 labeled "Approximate — verify at OpenAI"; **later CONFIRMED at OpenAI ($5/M in, $30/M out, cached input $0.50/M) and the qualifier REMOVED** (commit 680c774, deployed, live HTTP 200). Sonnet 5 ($2/$10 → $3/$15) and Opus 4.8 ($5/$25) unchanged; no GPT-5.6 introduced; no score/verdict change. **COI box present** (2 of 3 models are Anthropic's + site built with Claude Code). Answer-first "short answer" box + 6-Q FAQPage schema mirrored by a visible 6-item FAQ; benchmark table (variants labeled) + pricing table + use-case routing table. NO fabricated AIToolGrade /10 scores (models, not graded reviews). Article + BreadcrumbList + FAQPage schema all valid (3 blocks); all 7 TOC anchors resolve; prohibited-language + superlative scan CLEAN; no hands-on/first-person claims; all benchmarks/pricing attributed. Internal links out: claude-code.html review, cursor/opencode/aider reviews, AI Coding category, best-ai-coding-agents-2026 + grok-build-vs-codex + claude-code-vs-cursor comparisons. **Reciprocal link** added from review/claude-code.html related-reviews box → this post. Card added to blog/index.html (top, newest-first, ⚖️, Comparison tag); sitemap URL lastmod 2026-07-06 (weekly/0.7). Committed 1652e76, pushed, SSH force-pulled to Hostinger; live HTTP 200 confirmed (title/63.2%/SWE-bench Pro/88.6%/FAQPage all present; index card + review reciprocal propagated). **Perplexity editorial check: PENDING user's manual run** (priority: benchmark figures attributed + variant-labeled correctly [Pro vs Verified], no single model crowned universal winner, GPT-5.5 [not 5.6] is the comparison point, tokenizer cost caveat present, COI disclosed).
- ~~**Synthesia affiliate link — FIRST monetized page**~~ ✅ DONE July 6, 2026 (commit 3eca22c, deployed). Inserted the live Synthesia affiliate link on `review/synthesia.html` — the site's **first monetized page**. Used the locked pattern: `target="_blank" rel="sponsored nofollow noopener"` + FTC disclosure. **Score untouched (8.0)** — a paid link must never look like it tilts a ranking. This is the template for future links once Writesonic/Otterly approve (see Affiliate Programs section for verified July 6 status).
- ~~**Cursor review update (ONE cursor.html refresh)**~~ ✅ DONE July 7, 2026 (commit 8e1d083, pushed, SSH force-pulled to Hostinger; live HTTP 200 confirmed — iOS section / two-pool pricing / Premium seat / 79.8% Composer benchmark / "Last verified July 2026" / ratingValue 8.8 / dateModified 2026-07-07 all present). REFRESH in place (same URL/slug/AIToolGrade Team byline; AI Coding). **Added:** (1) "Cursor for iOS (public beta)" section + "What changed" bullet + pros item + Bottom Line mention — June 29, 2026, on all paid plans; mobile/cloud agents, remote-control desktop agents, lock-screen Live Activities + push notifications, PR review/merge; framed as "one of the first native mobile apps from a major AI coding tool" (qualified, accurate as PUBLIC BETA). (2) Teams **two-pool** pricing (Composer & Auto pool incl. Composer 2.5 + separate Third-Party API pool) — Standard seat $40/$32 (same price, more included usage), new Premium seat ~$120/~$96 (~5× Standard), admin dashboard per-pool usage + smart spend alerts; rewrote the pricing rows + What-Changed box; kept "Business" label + "(Standard seat)" clarifier — did NOT reintroduce stale Teams=Business equivalence. (3) Composer 2.5 as the cost-efficiency engine, **vendor-attributed** (Cursor-reported ~79.8% SWE-Bench Multilingual ~ Opus 4.7/GPT-5.5 range, ~1/10th per-token cost $0.50/$2.50 Standard, 200K context = main limitation). **EXPIRED 75%-off promo NOT presented as live** — omitted entirely (only "75%" on page is the CSS bar-width for the 7.5 Value score). **SCORE CHECKPOINT — HELD at 8.8** (delta +0.1, within 0.2): re-ran the 5-dim rubric on only what changed — Value 7.5→~8.0 (more Teams usage at same price + cheap near-frontier Composer 2.5 in-pool; but individual usage-based unpredictability, top-end API overage, and 2025 backlash unchanged), Features held 9.5 (iOS adds breadth but already near ceiling), Code Quality 9.3 / Ease 9.0 / Support 8.5 unchanged → computed ~8.9, held at 8.8, **no ratingValue change, no secondary-surface sync needed**. Prohibited-language + superlative scan clean; both JSON-LD blocks valid (Review 8.8, dateModified 2026-07-07; BreadcrumbList); no COI box on this page (nothing to preserve); no new file/URL, no count change, nav.js untouched; sitemap lastmod 2026-07-07 (no dupe). **Perplexity editorial gate: PENDING user's manual run** (priority: iOS beta status accurate, Teams pricing current, expired promo not presented as live, Composer 2.5 benchmarks vendor-attributed).
- **"Cursor iOS App Review 2026" post** — **STILL OPEN / HIGH** (first-mover). Decision deferred — iOS is now folded into the cursor.html refresh (above); revisit whether a standalone iOS post is worth building.

**MEDIUM / net-new — local-LLM cluster:**
- ~~**Ollama + Open WebUI review**~~ ✅ DONE July 7, 2026 — `review/ollama-open-webui.html`, **8.4**, AIToolGrade Team. The anchor of the local-AI cluster. See Completed below.
- **Langfuse review** — **[VERIFY]**. NOTE: this is its OWN LLMOps / observability lane, NOT part of the local-first chat cluster — it's an ops-tooling item that happens to be adjacent. Treat separately.
- **WhisperX review** — **[VERIFY]**. OPTIONAL / lower priority — local speech-to-text; only loosely tied to the local-chat cluster.
- **"Best Local LLM Setup 2026: Ollama vs llamafile" post** — **ON HOLD**. The llamafile comparison is deferred; build a standalone llamafile/LM Studio review first (or fold llamafile into a future comparison) before this post is worth doing.

**PRICING housekeeping:**
- **Perplexity** — Comet browser now **FREE** (March 18, 2026). Verify review/perplexity.html + pricing reflect it.
- **ChatGPT $100 tier** — likely already covered by blog/chatgpt-pro-100-vs-200-2026.html; verify, skip if so.
- **Jasper** — no change.

> **Recurring theme:** local-first / subscription-fatigue keeps surfacing across briefs (ties to the Copilot billing post's "control your own meter" angle). The **local-LLM cluster** anchor (Ollama + Open WebUI) is now BUILT (July 7, 2026); remaining cluster items are Langfuse (own LLMOps lane, separate), WhisperX (optional), and the Ollama-vs-llamafile post (on hold pending a llamafile/LM Studio anchor). See the July 7, 2026 local-AI category decision logged in Completed.

**NET-NEW surfaced July 6 (log only — do NOT action now):**
- **GPT-5.6** — **NOW GA (July 9, 2026).** Surfaced as a limited preview June 26, 2026 (~20 govt-approved partners under a US-gov access review); went **generally available July 9, 2026 across ChatGPT (Plus & up), Codex, the API, and GitHub Copilot.** Tiers: **Sol $5/M in · $30/M out · Terra $2.50/$15 · Luna $1/$6**; Sol adds a multi-agent "ultra" mode (4 agents default). **[SUPERSEDES the old "limited preview / unofficial extrapolation, don't build" standing rule.]** A standalone GPT-5.6 comparison was **built July 15, 2026** (see the July 12 brief item + Completed). Key distinction preserved: **the Sonnet 5 comparison still correctly stays vs GPT-5.5** (Anthropic's official system-card comparison point) — GPT-5.6 was NOT retro-fitted into it; the GPT-5.6 head-to-head is its own post. Verified benchmarks used: Sol Terminal-Bench 2.1 88.8% (ultra 91.9%), SWE-bench Pro ~64.6%; Fable 5 SWE-bench Pro ~80% **carried with the July 8 OpenAI contested-benchmark caveat**; Gemini 3.1 Pro Terminal-Bench 2.1 ~70.7%.

**STANDING cross-session items (confirmed present July 6, 2026):**
- **Site-wide consistency audit CLOSED** — C1 clean, C2/C3/C4 done, homepage Cursor 9.5→8.8 stray fixed (see June 28 entries). The canonical-anchored **re-grep-after-any-re-score** lesson stands.
- **PENDING manual Perplexity editorial gates** on recent pieces before promoting — including the July 6 Sonnet 5 comparison (and older pieces marked "pending user's manual run").
- **SOCIAL DRAFTS remain the biggest unrealized value** — still only ChatGPT Go-vs-Plus-vs-Pro drafted; ~15+ pieces since (through the July 6 comparison) have NO social posts. See the Social Drafts — Pending section.
- **WORKFLOW shape (keep):** prompts are now "safe to auto-run, but STOP-and-summarize before any deploy or score-write." Maintain this shape.
- **Deferred maintenance:** (1) GPT-4o currency pass on chatgpt/perplexity + 2 listicles — **verify each free-tier model at source first** (fast-drift fact); (2) Bolt model menu left version-agnostic — re-verify the real bolt.new lineup when convenient; (3) Hostinger OpenSSH is a bit dated — SSH deploys emit a **post-quantum KEX warning** ("store now, decrypt later"); non-urgent, deploys still succeed.

> **June 16, 2026 — June 12 research brief CLOSED OUT.** With "Perplexity Max vs Pro" shipped (below), every content item from the June 12 brief is complete. The ONLY remaining OPEN item is the maintenance follow-up above: the **cursor-vs-windsurf-vs-github-copilot verdict re-eval** (which folds in the GitHub Copilot 8.9-vs-8.8 score reconcile + the Cursor Teams/Business naming reconcile). Perplexity pricing facts were verified current at build — the existing review/perplexity.html already carries the $200 Max tier and $325/seat Enterprise Max, so no stale-pricing refresh was needed.

> **June 19, 2026 update.** Notion AI pricing refresh shipped (blog post — see Completed). Two items now OPEN alongside the cursor-vs-windsurf re-eval: **aider review** (net-new, from the latest brief) and **review/notion-ai.html pricing refresh** (flagged stale during the blog refresh — old add-on/Plus-has-AI model still on the review page). See Remaining queue (OPEN) above.

#### Weekly research brief — week of June 19, 2026 (logged June 21, 2026)
New items prioritized below. Carried-over OPEN items still stand: **aider review** and the **cursor-vs-windsurf re-eval** (now also folding in the June 2026 Cursor Teams pricing update + the GitHub Copilot 8.9-vs-8.8 reconcile — see the re-eval item above). Note: the `research_agent.py` de-dup upgrade worked this brief — no already-covered tools were re-suggested.

**HIGH**
- ~~**Grok Imagine Video 1.5 review**~~ ✅ DONE June 21, 2026 — built at `review/grok-imagine-video.html`, AI Video (existing category — NOT a new one), **7.5**, AIToolGrade Team. Safety record foregrounded + scored (Trust &amp; Maturity 4.0); scored independent of the #1 Arena ranking; final 7.5 vs the brief's pre-safety 8.5–9.0 estimate. See Completed + Search Console below.
- ~~**"Grok Imagine Video vs Runway vs Sora 2026" comparison**~~ ✅ DONE June 21, 2026 — built at `blog/grok-imagine-video-vs-runway-vs-sora-2026.html`, AIToolGrade Team, use-case routing (no universal winner). Pulled canonical on-site scores (Grok 7.5, Runway 8.9; Sora not separately reviewed — covered as the exiting option, no fabricated score). Safety record carried into the verdict (NBC/WIRED/regulators, attributed, no operational detail); leaderboards framed as a contested third-party signal. See Completed + Search Console below.

**MEDIUM**
- **Cursor Teams pricing update** (June 2026) — **NOT queued standalone; FOLDED INTO the cursor-vs-windsurf re-eval** (see that item's sub-bullets above). $40 Standard seat → two usage pools + more usage, same price, eff. July 1 renewals.
- **Marpipe review** [VERIFIED] — ad creative automation. New tool, not on the site. Category TBD at scoping (likely a new "ad creative"/marketing angle or fits an existing bucket).
- **Conductor AI review** [VERIFY] — AEO/SEO content writing. Verify the tool/positioning before building.
- **"Best AI Tools for Product Ads 2026" post** [VERIFIED] — best-of/listicle (pairs with the Marpipe angle). AIToolGrade Team byline.
- ~~**DeepSeek V4-Pro** [VERIFIED] — refresh-check the existing `review/deepseek-v4.html`~~ ✅ DONE June 24, 2026 — REFRESH of the existing review (NOT a new model; "V4-Pro" is the family flagship the page already covers). Permanent pricing + frontier recalibration; score held at **8.1** (Value up vs competitiveness down roughly cancel). See Completed + Search Console below.

**LOW**
- **Itential FlowAI review** [VERIFY] — IT automation. Verify the tool before committing; Automation category.

**SKIP / REDUNDANT**
- **"ChatGPT Pro $100 vs $200"** — already covered by `blog/chatgpt-pro-100-vs-200-2026.html`. Only revisit if the $100-tier Deep Research detail is missing (a one-line refresh, NOT a new post).

**CAUTION — do NOT build without solid sourcing + COI box**
- **"Claude reliability issues"** [VERIFY] — single weak source (eesel.ai), and AIToolGrade is built with Claude Code (**COI**). High verification bar; **park** unless independently corroborated, and carry a COI box if it ever proceeds.

### Standing cross-session items (carry across the break — logged June 23, 2026)
These are NOT content-build items; they're recurring obligations and projects that must survive a session boundary.

- **PENDING manual Perplexity editorial gates** — the build can't reach Perplexity directly, so every new piece carries a "pending user's manual run" until you paste the live URL and run the editorial check. Open gates (run before promoting each on social): **Windsurf → Devin Desktop review refresh** (June 24 — priority: rebrand stated accurately+prominently, Cascade EOL + ownership transition factual+attributed, pricing reflects current Devin Desktop tiers, COI present, verdict reflects a product in transition without overstating), **DeepSeek V4 refresh** (June 24), **aider review** (June 23), **Notion AI review refresh + pricing-blog refresh** (June 19), **Grok Imagine Video review** + **Grok vs Runway vs Sora comparison** (June 21 — both passed an independent proxy/adversarial read at build but still need the manual gate; priority = safety framing reads factual/attributed/non-sensational), plus the earlier still-open gates: **ZoomMate, v0, OpenCode, Perplexity Max vs Pro, Cursor pricing refresh**. **NEW open gates (June 28):** **GitHub Copilot Token Billing post** (priority: billing mechanics accurate — base prices unchanged / completions free / fallback removed; extreme bill figures qualified not sensationalized; alternatives honest with COI disclosed); and the C2/consistency-audit refreshes are copy/benchmark-only (Opus 4.8 currency, score-syncs) so they don't strictly need an editorial gate, but if promoting **claude-code / cursor-vs-windsurf / DeepSeek V4 / windsurf→Devin Desktop** on social, sanity-check the frontier numbers read current. Priorities per piece are noted in each Completed entry.
- **Social drafts backlog** — still the biggest pool of unrealized value, but the pile shrank this session. **Drafts now exist for THREE article sets** (in `social-posts/`): ChatGPT Go-vs-Plus-vs-Pro (`chatgpt-go-vs-plus-vs-pro-posts.md`), **GitHub Copilot Token Billing** (`github-copilot-token-billing-posts.md`, 3 accounts / 4-day cadence), and **Grok Build comparison** (`grok-build-posts.md`). A **scheduler-import system was built** — `social-posts/scheduler-import.csv` (importable, ~18 posts across 3 articles) + `social-posts/SCHEDULER-IMPORT.md` (the import guide). The CSV is an *import aid*, not auto-posting — posting stays manual per the X strategy. **Still un-drafted (~10+ pieces):** ZoomMate, v0, OpenCode, v0-vs-Lovable-vs-Bolt, Cursor refresh, Perplexity Max vs Pro, Notion AI (review+blog), Grok Imagine Video review + the Grok-vs-Runway-vs-Sora comparison, aider, DeepSeek V4 refresh, GitHub Copilot Token Billing's siblings, claude-code/cursor-vs-windsurf refreshes. Full per-piece angles in **Social Drafts — Pending** above (that status block predates this session's three new drafts — treat this line as the current truth). Generate via "Write X posts for [article name]".
- **FUTURE PROJECT — site-wide score-consistency audit.** Pull every review's canonical score (review page = source of truth) and sweep all listicles, category pages, and compare.html to match. Rationale: three score drifts surfaced THIS quarter (Cursor 9.4→8.8 re-score, GitHub Copilot 8.9-vs-8.8 CLAUDE.md-vs-category split, Bolt 8.6→8.3 on best-ai-app-builders — last one now resolved). A periodic automated sweep would catch these before they reach a reader. Scope it as its own session.
  - **June 28, 2026 — RAN as the consistency audit + mechanical fix pass (C4 DONE).** Swept all secondary surfaces against canonical: found + fixed 6 drifting tools (Copy.ai, Writesonic, Midjourney, Zapier, n8n, Synthesia) across index/compare/reviews/category + two blog listicles, with Midjourney de-crowned on image surfaces. The known-clean set (Cursor 8.8, Copilot 8.9, Windsurf 8.2, Bolt 8.3, Notion 8.4, DeepSeek 8.1, aider 7.8, Grok Imagine 7.5) re-verified reconciled. **Homepage Cursor stray — ✅ DONE June 28, 2026** (commit b173afd, deployed, live HTTP 200). Display-synced the pre-re-score Cursor strays to canonical **8.8** (review/cursor.html ratingValue unchanged): `index.html` featured-review card **9.5→8.8**, and a re-grep caught **two more** the first flag missed — the `index.html` comparison-table row **9.5 (★★★★★)→8.8 (★★★★☆)** and the `blog/best-free-ai-tools-2026.html` listicle badge **9.4→8.8** (softened its adjacent "the highest-impact free AI tool on this list" crown to "one of the highest-impact", no replacement crowned). Site-wide re-grep now clean — the only remaining 9.5s are legit per-dimension sub-scores on review pages (Cursor's own Features 9.5, Copilot's Value/Integration), not headline scores. The C2 frontier-baseline drift is the other open category (above).
- **INFRA (optional)** — convert remaining site repos from expiring-PAT HTTPS remotes to SSH via `git remote set-url` (aitoolgrade is already on SSH). Prevents PAT-expiry push failures mid-session.
- **AFFILIATE — start the clocks.** The apply-tracker is built (`affiliate-tracker.md`, last verified May 16, 2026) with confirmed-active programs (Notion AI, Synthesia, Grammarly, + others; Jasper/Writesonic/Copy.ai noted as pulled) — but **every program is still `[ ] Not started`; no applications submitted yet.** Approval + cookie windows don't start until you apply, so submitting the confirmed-active ones is pure upside even pre-traffic. When new monetizable tools land, add their programs too — specifically check **Marpipe** and the **AEO tools** (Otterly.AI / Peec AI / Surfer / Ahrefs) if/when those reviews get built. (Affiliate links themselves still gated on traffic per Monetization Status — this is about getting *approved* now.)
- **WORKFLOW — build prompts are "safe to auto-run, stop-and-summarize before deploy/score-write."** The end-to-end review/post prompts are written so an agent can run the research+build autonomously but must **pause for a human OK before** (a) any Hostinger deploy and (b) writing/changing a published score (re-score checkpoints). Keep this contract when authoring new build prompts.

### Completed
- Leftover cleanup pass + Copy.ai re-score ✅ (Nov 22, 2026). **Copy.ai re-score 7.3 → 7.4:** re-ran Value for Money only, now that the price list is public (the "Pro hidden / contact sales" penalty was removed in the QA patch). Value 6.5 → 7.0: Chat $24–29/mo for 5 seats is inexpensive for the category, but there's no free plan and Workflows (the differentiator) starts at Growth, $1,000/mo billed annually. Other dimensions unchanged: Ease 7.0 · Features 8.5 · Value 7.0 · Integration 8.0 · Support 6.5 → equal-weight mean **7.4** (+0.1, under the 0.2 checkpoint). Synced across the review (verdict, sidebar, JSON-LD ratingValue, Value bar, visible score note), index.html (score bar, review card, table), compare.html, reviews.html, category/writing.html, and blog/best-free-ai-tools-2026.html (score badge only). **Copy.ai free claims removed on secondary surfaces:** FREE badges → $24/mo (index, compare, writing card); "free plan is genuinely useful" excerpts + "Free plan" tags (index, reviews.html); "Free — $49/mo" → "From $24/mo" (index card); writing.html intro "offers a free tier" → GTM pivot + Chat from $24. **blog/best-free-ai-tools-2026.html:** Copy.ai entry removed (no free plan) and replaced with **Grammarly (8.5)**, whose Free plan ($0; spelling/grammar, tone, 100 AI prompts/mo; Pro $12) was verified on grammarly.com/plans Nov 22, 2026. Count still 10. The closing line now reads "Grammarly if you write a lot". The stale "✅ Hands-on tested" meta badge was changed to "🔍 Research-based". dateModified 2026-05-01 → 2026-11-22, visible date → "Updated November 22, 2026", sitemap lastmod added. Homepage "Best Value: Copy.ai" mini-card left as-is. **Writesonic framing on review/copyai.html:** comparison column now AI search visibility + SEO / templates not listed / best for brands tracking AI-search visibility; the "strongest pick for individual creators and budget-conscious teams", "Writesonic for individuals" and "Writesonic and Jasper serve that segment better" lines rewritten to match its $79+ AI-search-visibility positioning. **Footers:** copyai + jasper → "No affiliate links on this page." **vs-post:** og:title added, "v0 vs Lovable vs Bolt 2026 — Which Fits You? | AIToolGrade" (58 chars). dateModified/visible date/sitemap lastmod on copyai.html were already 2026-11-22.
- Writesonic review refresh + sitewide fact sync ✅ (Nov 22, 2026, dateModified 2026-11-22) — `review/writesonic.html`, AIToolGrade Team byline kept, **score held 8.0 (NOT re-run — see OPEN queue)**. Pricing rebuilt from writesonic.com/pricing (Starter $79 / Basic $199 / Growth $399 annual, self-serve from $99/mo monthly, Enterprise custom; footnote "Checked on November 22, 2026 against writesonic.com/pricing; confirm before you buy"). **Corrected wrong facts:** $20 entry → $79/$99; "free-forever" + "no credit card" → no free plan, 7-day trial **card required**. Repositioned "what it is" around AI Search Visibility (prompt tracking, Action Center, agentic workflows, AI Article Writer, site audits; GSC/WordPress all plans, GA4/Looker Enterprise). Legacy claims not on the current pricing page (Chatsonic, Botsonic, Photosonic, "80+ templates," Ahrefs integration, credit model) moved to a visible "Needs a fresh pass" box rather than asserted. Title/H1/og:title "Writesonic Review 2026 — Plans, SEO, and Who It's For" (em dash); new meta. Superlatives softened ("most feature-rich… at its price point," "hard to beat," "strongest value case," "✓ Best" cells). CTAs → official-site labels. **Sitewide sync (7 surfaces total):** writesonic review + sitemap lastmod (added) + compare.html ($20 → $79 annual · $99 monthly) + index.html ($16 → $79, Free plan ✓ → ✗) + category/writing.html (From $20 → From $79 annual; "strong free tiers" intro fixed; card copy repositioned) + review/jasper.html (removed "permanent free tier," "Writesonic Lite," and two now-false "better value / half the cost" Writesonic lines; comparison column rebuilt). **review/copyai.html:** dead affiliate-framed CTA ("Try Copy.ai Free — No Credit Card Needed" + commission note) and "Affiliate link" sidebar replaced with "Visit Copy.ai (official site)" / "Official site — not an affiliate link." (program terminated). No scores changed anywhere. Commit 53347ee, pushed, SSH force-pulled; all 7 surfaces HTTP 200 live and verified. **Perplexity editorial gate: PENDING user's manual run.**
- n8n review pricing refresh ✅ (Nov 22, 2026, dateModified 2026-11-22) — `review/n8n.html`, AIToolGrade Team byline kept, **score held 8.3**. Pricing table rebuilt from n8n.io/pricing (Starter €20 / Pro €50 / Business €667 annual-billed; Business now **self-hosted only**, 40K executions; Enterprise contact sales; monthly marked [confirm]; footnote "Checked on November 22, 2026 against n8n.io/pricing; confirm before you buy"). **Removed stale/unverifiable claims everywhere** (title, H1, meta, lead, verdict, score text, cost section, vs table, AIToolGrade Take, sidebar): "75% cheaper than Zapier," "3-20x less," "Cloud from €24/month," €60/€800, the unsourced Zapier "$500+/month" estimate — **no savings percentage on the page**. Cost section reframed as per-execution vs per-task mechanics using verified Zapier figures. Title/H1/og:title "n8n Review 2026 — Cloud Pricing, Self-Host, vs Zapier" (em dash; og:title newly added). Six unsourced category superlatives softened to criteria-based wording ("most AI-native," "strongest automation tool," "deepest native AI," etc.). CTAs mislabeled as affiliate → "Visit n8n (official site)", rel="noopener", "Official site — not an affiliate link." Contextual link to review/zapier.html added in who-it's-for. sitemap lastmod added. Commits 7d2d02b (deploy verified HTTP 200). **Perplexity editorial gate: PENDING user's manual run.**
- GPT-5.6 Sol vs Claude Fable 5 vs Gemini 3.1 Pro comparison ✅ (July 15, 2026, datePublished/dateModified 2026-07-15) — `blog/gpt-5-6-vs-claude-fable-5-vs-gemini-3-1-pro-2026.html`, AIToolGrade Team. **COMPARISON blog post** (NOT a review; not in nav.js/compare.html; no review-count change — blog-post count 22→23). Target KW "gpt-5.6 vs claude fable 5" (secondary: "gpt-5.6 sol vs fable 5 vs gemini", "best ai coding model 2026", "gpt-5.6 sol benchmarks"). Built from the Sonnet 5 comparison as the structural template + FAQPage schema. **ANGLE held:** the frontier split three ways, NO universal winner — route by task; "the best model has become three different answers." **Routing:** Sol = agentic/terminal + token efficiency (GA July 9); Fable 5 = peak in-repo coding quality if you'll pay the metered premium; Gemini 3.1 Pro = value/context/availability. **FIVE ACCURACY GUARDRAILS — ALL HELD:** (1) **Sol framed GA-now, not preview-locked** — gated preview June 26 (~20 govt partners, US-gov review) → GA July 9 across ChatGPT Plus+/Codex/API/Copilot; one line of history, not a live caveat. (2) **Gemini 3.1 Pro = verified third model** (Terminal-Bench 2.1 ~70.7%, ~$2/$12, large context); **Gemini 3.5 Pro flagged imminent-but-UNCONFIRMED** (Google targeting July, no firm date, declined to comment; "beats Fable/GPT-5.6" = unverified leak) — not headlined as fact. (3) **SWE-bench Pro cited WITH the July 8 OpenAI contested-benchmark caveat** (~30% of tasks flawed — overly strict tests, misleading/incomplete descriptions) inline in the benchmark row + footnote + by-task + FAQ + verdict; Fable 5's ~80% is category-leading but the measuring stick is disputed. (4) **Fable 5 = metered** ($10/$50 via usage credits, ~2x Sol on output) **+ classifier reroute** to Opus 4.8 ("the model you pay for isn't always the model that answers") — peak-but-priciest, not freely usable. (5) **Mythos 5 NOT conflated with Fable** — labeled a separate Glasswing/critical-infra-only tier; the ~88.0% Terminal-Bench figure attributed to Mythos, not Fable. **Verified data used:** Sol Terminal-Bench 2.1 88.8% (ultra multi-agent 91.9%), SWE-bench Pro ~64.6%, $5/$30 (Terra $2.50/$15, Luna $1/$6); Fable 5 SWE-bench Pro ~80% (caveated), 1M context, $10/$50; Gemini 3.1 Pro ~70.7%, ~$2/$12. **Tokenizer caveat present** (per-token price ≠ per-task cost; same text ~1.3x more tokens on some models). **COI box present** (Fable 5 is Anthropic's + site built with Claude Code). NO fabricated AIToolGrade /10 scores (models, not graded reviews). Answer-first "short answer" box + 5-Q FAQPage mirrored by a visible 5-item FAQ; benchmark table (mode-labeled + attributed) + pricing table + use-case routing table; 7 TOC anchors resolve. Article + BreadcrumbList + FAQPage schema all valid (3 blocks); prohibited-language + superlative scan CLEAN; no hands-on/first-person claims; all benchmarks/pricing attributed. Internal links out: claude-code.html review, deepseek-v4.html (open-weight cost-leader thread), cursor/opencode reviews, AI Coding category, best-ai-coding-agents-2026 + grok-build-vs-codex comparisons, the Sonnet 5 vs Opus 4.8 vs GPT-5.5 sibling comparison. **Reciprocal link** added into the Sonnet 5 comparison's Related Reading box. Card added to blog/index.html (top, newest-first, ⚖️, Comparison tag); sitemap URL lastmod 2026-07-15 (weekly/0.7). **Committed 7239d72, pushed, SSH force-pulled to Hostinger; live HTTP 200 confirmed.** **ENHANCEMENT PASS (same day, commit 3e21ad2, no date/URL/slug/byline change) — 4 targeted post-gate precision improvements** (piece already passed the Perplexity gate accurate + all guardrails held; these were improvements, NOT fixes): (a) token-efficiency claim softened to conditional + attributed ("reported ~one-third of Fable 5's output tokens on some coding workflows," workflow-dependent, not a universal constant); (b) removed the vague "cyber capabilities" clause (no verifiable named eval → cut per specify-or-cut, let the measured Terminal-Bench lead stand); (c) COI disclosure sharpened to separate usage from influence ("we pay Anthropic for API usage; they do not influence our editorial content or conclusions"); (d) added ONE sentence of genuine Gemini 3.1 Pro upside (long-context synthesis / multimodal / retrieval-heavy) without implying coding parity. **Protected voice lines left verbatim** (the "no crown to hand out… independent read that vendor-adjacent launch recaps tend to skip" line; the route-by-task repetition across intro/routing/verdict). Schema re-validated (3 blocks; 5 visible FAQ ↔ 5 schema Qs in sync); prohibited + superlative scan CLEAN; committed 3e21ad2, pushed, SSH force-pulled, live HTTP 200 reconfirmed (cyber count 0, "do not influence our editorial" present, softened efficiency claim present, Gemini upside present, no-crown line intact). **Perplexity editorial gate: PASSED user's manual run** (confirmed accurate + all 5 guardrails held) — the enhancement pass touched 4 passages after that run, so a quick optional re-check of just those 4 (COI wording, softened efficiency claim, cyber removal, Gemini sentence) is available if wanted, but not required.
- Fable 5 status reconcile + claude-code accuracy fix ✅ (July 15, 2026) — **FACTUAL-COPY + MANIFEST pass, NO score changes** (claude-code held 8.0, deepseek-v4 held 8.1, Sonnet 5 post carries no ratingValue — all verified intact). Triggered by a two-part audit (Fable 5 drift + CLAUDE.md-vs-disk). **BACKGROUND (verified against the `claude-api` skill reference, not assumed):** Fable 5 (`claude-fable-5`) was suspended under export controls June 12, 2026 and **redeployed July 1, 2026** — now **available and METERED at $10/M input, $50/M output** (~2x Opus 4.8's $5/$25), with a **safety classifier that reroutes some flagged requests to Opus 4.8** (the reference confirms `claude-opus-4-8` is the only supported server-side fallback target). Mythos 5 (`claude-mythos-5`) restored but Project Glasswing / critical-infra only. **A1 — claude-code.html false-claim fix (the accuracy-exposure item):** the page asserted **"88.6% is the highest published score in the category"** on **4 surfaces** (meta/verdict L203, pro-item L248, features L282, verdict L415 — plus a 5th "highest ceiling on offer" at L282 the audit hadn't flagged). This was **FALSE**: Fable 5's ~95.0% is published, is Anthropic's own model, and is now deployable — and the site's own deepseek-v4.html already said Fable is "clearly ahead." **Took the FALLBACK, not the preferred qualifier — and the brief's two suggested qualifiers were both rejected as inaccurate:** (a) *"generally-available"* fails because the reference calls Fable 5 Anthropic's "most capable **widely released** model" — it IS generally available; (b) *"non-Mythos-tier"* is wrong because Mythos 5 is a **separate Glasswing-only model**, not Fable's tier (the ladder is Haiku → Sonnet → Opus → **Fable** → **Mythos**); (c) *"among the models Claude Code runs"* was **rejected as unverifiable** — the reference documents Claude Code's effort default and fast-mode tier but does **not** enumerate its model picker, so claiming Fable is excluded from it would be an unsourced assertion. Final wording drops the superlative and states the number plainly: L203 clause deleted; L248 → "among the highest published scores of any coding model"; L282 → "88.6% is among the highest published scores of any coding model" + "model quality is the ceiling… and this is a high one"; L415 → "among the highest published anywhere". **Score untouched (8.0), COI box untouched**; the "strongest coding agent in the category **for the developers it's built for**" verdict left as-is (scoped tool verdict, not a model-benchmark claim). **A2 — Sonnet 5 post Fable status (3 surfaces moved together to keep FAQ schema in sync):** body L217 + FAQPage schema answer + visible FAQ all rewritten from "offline… no confirmed return date… reference points, not deployable options" → redeployed July 1, metered $10/$50 via credits, ~2x Opus, **classifier-reroute caveat added HERE once** ("the model you pay for isn't always the model that answers" — reader-relevant reliability fact for a coding audience), Mythos noted as restored-but-restricted. **THESIS INTACT:** Opus 4.8 reframed "usable flagship" → "**practical** usable flagship"; a pricey, credit-metered, classifier-throttled Fable does NOT dethrone it as daily driver. No conclusion rewritten. **A3 — deepseek-v4.html light touch:** ONE clarifying clause at L218 where Fable 5 is first introduced (its $10/$50 figure was **already correct** and needed no change — the redeploy made that table *more* accurate); the 8 benchmark references left alone. **This also closed a live self-contradiction:** deepseek-v4 treated Fable as a live $10/$50 comparator while the Sonnet 5 post called it offline/undeployable. **PART B — CLAUDE.md reconcile:** File Structure tree += `review/ollama-open-webui.html` (37→38) and `blog/spacex-cursor-acquisition-2026.html` (21→22), both now matching disk; **Productivity count 7→8** (the only category of 6 that had drifted — all six re-derived from the category pages); **DELETED the false assurance** "Homepage cat-count values in index.html match these" (it was a stale 7 wearing a verification claim — the homepage correctly said 8; replaced with a neutral "verify against index.html when counts change" + the re-derive-from-disk commands, per the rule that a bare count is safer than a self-verifying one); internal "Total: 37" reconciled to **38** so CLAUDE.md no longer contradicts its own totals line; **queue header fixed** — "coding-cluster frontier-baseline sweep — OPEN" contradicted its own DONE children (C2's 9 pages + claude-code = 10/10, already logged DONE) → marked DONE; **3 Fable notes ANNOTATED as superseded, not deleted** (dated record preserved per instruction). **Root cause of every Part-2 miss: the July 7 Ollama review updated the SITE (category page, homepage, reviews.html all correct) but only partially updated CLAUDE.md** — no systemic rot, two incomplete manifest updates. Prohibited-language + superlative scans clean on all 3 touched pages; all schema re-validated (claude-code Review+BreadcrumbList, deepseek-v4 Review+BreadcrumbList, Sonnet 5 Article+BreadcrumbList+FAQPage with 6 schema Qs / 6 visible Qs in sync); all TOC anchors resolve. **Perplexity editorial check: PENDING user's manual run** on review/claude-code.html (priority: confirm the SWE-bench claim is now accurate and non-superlative given Fable 5's higher published score, and that the COI disclosure still reads honestly).
- SpaceX/Cursor acquisition analysis post ✅ (July 14, 2026, datePublished/dateModified 2026-07-14) — `blog/spacex-cursor-acquisition-2026.html`, AIToolGrade Team. **ANALYSIS blog post** (news-analysis, NOT a review; not in nav.js/compare.html/reviews.html; no count change). Target KW "spacex cursor acquisition" (secondary: "spacex buys cursor", "cursor spacex what it means for developers", "is cursor safe to use 2026"). Built from the github-copilot-token-billing structural template + FAQPage schema (4th FAQPage on the site). ~3,700 words. **ANGLE held:** not a news recap and not "flee Cursor" — the independent developer-decision piece, routed by user type. **FACTS (all attributed to CNBC/TechCrunch/Axios/Bloomberg/Forbes/WSJ/Reuters + SEC filing):** SpaceX **agreed to acquire** Anysphere for $60B all-stock, announced June 16 2026, largest VC-backed startup acquisition on record, **expected to close Q3 2026 pending regulatory approval**; SpaceX merged with xAI earlier in 2026; SpaceX IPO'd June 12 2026 (largest ever) and used post-IPO stock as currency; option signed ~April 21 2026 with ~$10B walk-away ($1.5B termination + $8.5B compute per some filings); Cursor ~$29B pre-deal; joint Cursor/Grok model already in training + Colossus access; **Ramp spending data** — Cursor share ~41% (June 2025) → ~26% (May 2026), Anthropic ~half the category, slide PREDATES and partly motivates the deal. **FOUR ACCURACY GUARDRAILS — ALL HELD:** (1) **PENDING not closed** — "agreed to acquire"/"expected to close" throughout, dedicated "The deal is announced, not done" paragraph, 17 pending-framing instances, grep for consummated phrasing (`SpaceX owns/acquired/bought`, `now owned by`, `after the acquisition`) returns ZERO. **DELIBERATE DEVIATION FROM BRIEF:** the specified H2 "Why SpaceX Bought Cursor" was changed to **"Why SpaceX Is Buying Cursor"** — past tense in a heading implies consummation and headings are what AI Overviews lift; also caught "will soon steward your code" → "would steward your code after close". (2) **DATA CLAIM ATTRIBUTED not overstated** — structure is *what reporting indicates* → *what has NOT been established* (which data, Privacy Mode users, enterprise agreements, retroactivity) → explicit line: the flat "your code trains Grok" claim **"is going further than the evidence… not, today, a documented fact."** Redirects to **Cursor's data-use policy** as the binding document + 4 concrete watch-signals. 9 attribution markers. (3) **xAI CONTEXT FACTUAL not a hit piece** — NBC (April 2026), WIRED (June 2026), March 2026 CA class action, **SpaceX's own IPO filings flagging Grok moderation as a business risk** (the company's disclosure to investors, not a critic's framing), 11 co-founder departures by end of March 2026. Both readings given (guilt-by-association vs trust-and-safety-is-organizational), neither called wrong. **ZERO real people named** — removed the one "Musk-company pile-on" meta-line, which was itself the move it disclaimed. (4) **NO FABRICATED QUOTES** — zero quotes attributed to any person. **The brief permitted a short paraphrase of the Cursor CEO's documented reaction; NO verified source was available, so it was OMITTED rather than reconstructed — open gap if the reporting surfaces.** **STAY-OR-GO FRAMEWORK (6 rows):** stay = happy/ownership-agnostic users deep in workflow + solo/OSS devs (check privacy settings); evaluate now = data-governance/vendor-approval teams (change of control is a compliance event) + enterprises on zero-retention (get it in writing from Cursor); evaluate alternatives = those objecting to xAI ownership (framed as a legitimate values judgment needing no technical justification); "you had reasons before this" = already unhappy with pricing. Unifying line: **panic-switching over a deal that hasn't closed is worse than waiting.** **ALTERNATIVES routed by what you're switching FOR, no winner crowned:** Copilot 8.9 (governance; trades an ownership question for its June 1 billing question), OpenCode 8.4 (BYO-key, addresses a data objection at the root vs moving it to another platform company), Devin Desktop 8.2 (closest like-for-like editor; but leaving one company's transition for another's), Claude Code 8.0. All scores canonical per review pages; **no scores changed** (analysis post, not a review). **COI box present** (blog variant, after the answer-first box / before TOC) — discloses the **double exposure**: Claude Code is both a discussed alternative AND Anthropic is the competitor whose Ramp share gains we cite as SpaceX's motivation. Claude Code section deliberately unflattering: "**not an IDE**", 8.0 vs Cursor's 8.8, token-metered, "Copilot or Devin Desktop is the more honest recommendation". Answer-first "short answer" box + 5-Q FAQPage mirrored by a visible 5-item FAQ + an "Our read, flagged as analysis" box separating interpretation from reporting. Article + BreadcrumbList + FAQPage schema all valid (3 blocks); all 7 TOC anchors resolve; all 27 internal link targets verified to exist. **Prohibited-language + superlative scan CLEAN** — superlative pass caught "the most direct answer" → **"one of the most direct answers"** (matches the documented prior Perplexity fix "the most direct way" → "one of the most direct ways"); 3 remaining "genuinely" hits are measured/comparative per the standing allowance. No hands-on/first-person claims. Internal links out: cursor/claude-code/github-copilot/opencode/windsurf reviews, AI Coding category, cursor-pricing-2026 + claude-code-vs-cursor + copilot-token-billing + best-ai-coding-agents posts. **Reciprocal links IN from `review/cursor.html`** (RELATED box) **and `review/grok-imagine-video.html`** (new para in the safety-record section tying the xAI record to developer tooling decisions). Card added to blog/index.html (top, newest-first, 🚀, "News Analysis" tag); sitemap URL lastmod 2026-07-14 (weekly/0.7, no dupe). Committed **6de1609**, pushed, SSH force-pulled to Hostinger; **live HTTP 200 confirmed** with guardrails re-verified against the LIVE html (no consummated phrasing, no named people) and all 4 surfaces propagated. **Perplexity editorial check: PENDING user's manual run** (priority: deal framed pending-not-closed; data/privacy claims attributed not overstated; xAI context factual not editorializing; no fabricated quotes; alternatives incl. Claude Code COI handled fairly). **OPEN follow-up:** `review/cursor.html` body still says nothing about the pending change of control — arguably a gap now; deliberately not touched (out of scope for this brief, and the page was just refreshed July 7).
- Ollama + Open WebUI review ✅ (July 7, 2026, datePublished/dateModified 2026-07-07) — `review/ollama-open-webui.html`, **8.4**, AIToolGrade Team. The **anchor of the local-AI / local-first cluster**. Target KW "ollama open webui review" (secondary: "local llm setup 2026", "self-hosted chatgpt", "run ai locally"). Built from the n8n review as the structural template (closest peer — self-hosted, free, Docker). **THE HONEST FRAMING held (the review's whole credibility play):** the aggregator "$200/mo replacement on an $800 mini PC" hype is **explicitly named and rejected** ("That's overstated") in the intro, then reframed as *a capable private AI stack for the ~80% of everyday tasks that don't need a frontier model* (quick Qs, drafting, code review, doc analysis, privacy-sensitive work) — NOT a dollar-for-dollar frontier replacement. Dedicated **"The Honest Limitations"** section foregrounds: no frontier reasoning, Ollama's ~4-parallel-request cap (personal/small-team, not production — vLLM/TGI for that), CPU single-digit tok/s vs consumer-GPU ~30–50 vs API's hundreds, 8K–32K context vs frontier 128K–200K+, ops-at-scale. **TWO-PART ARCHITECTURE made explicit** throughout (Ollama = model layer serving an OpenAI-compatible API on :11434 / Open WebUI = chat layer on :8080→:3000; talk over HTTP; need both). Apple Silicon caveat covered (run Ollama NATIVELY not in Docker for Metal GPU; Open WebUI in Docker via host.docker.internal:11434). Features: RAG (ChromaDB + nomic-embed-text, #collection), backend-agnostic (Ollama + any OpenAI-compatible API — OpenAI/vLLM/LocalAI/LM Studio + Anthropic via proxy), @web search, multi-user RBAC/SSO, image gen, voice, plugins, MCP (mcpo), desktop app; MIT-licensed, runs offline, self-hosting unrestricted, 65K+ stars. Cost: free software; hardware only (own machine ≈$0 / ~$5/mo CPU VPS / GPU server for speed) — the "control your own meter" hybrid (local everyday + frontier API by exception) links the Copilot token-billing post. **NO COI BOX** (local model runner + chat UI, not a Claude Code competitor) — but neutrally notes it CAN connect to Anthropic/OpenAI APIs. **Rubric (fresh, net-new, equal-weight mean of 5): Value 9.5 / Features 9.0 / Integration 8.5 / Support & Maturity 8.0 / Ease 7.0 → 8.4** — matched the ~8.4 provisional EXACTLY; deliberately **NOT inflated to the brief's 8.5–9.0** (Ease + honest capability ceiling hold it under 8.5; reported the per-dim breakdown at the STOP for sanity-check before deploy). **Schema: Review + Article + BreadcrumbList + FAQPage (6 buyer Qs) — all 4 JSON-LD blocks valid** (FAQPage is only the 3rd on the site, after two blog posts; Article on a review page per the brief). 12 TOC anchors resolve. Community-sentiment section (attributed r/LocalLLaMA + r/selfhosted, leads with the "people oversell this" caution). Prohibited-language + superlative scan CLEAN ("the most direct way" softened → "one of the most direct ways"; remaining superlative-grep hits are honest cloud-advantage framing or attributed quotes). No hands-on/first-person claims. **CATEGORY DECISION (surfaced, not unilaterally created): placed in Productivity** (closest existing fit — it's a "private ChatGPT," sits beside ChatGPT/Perplexity/NotebookLM). **FLAGGED for Rich: a new "Local AI / AI Infrastructure" category is worth considering** — a local-first cluster is forming (this + potential llamafile/LM Studio/WhisperX) plus an infra-ops lane (FlowAI); for now it lives in Productivity, Rich's call whether to spin up the category and move it later. **Wired:** nav.js Reviews entry (after Claude Cowork), category/productivity.html card + count **7→8**, reviews.html AI Productivity card, homepage Productivity cat-count 7→8, sitemap URL lastmod 2026-07-07 (monthly/0.8). **compare.html SKIPPED** (recent-review curated-subset convention — noted). Internal links out: ChatGPT + Claude Code reviews (frontier alternatives / the API it can connect to), n8n review (self-hosted sibling; n8n's AI Agent node can drive a local Ollama), GitHub Copilot token-billing blog ("control your own meter"). Committed 4da9c6f, pushed, SSH force-pulled to Hostinger; **live HTTP 200 confirmed** (8.4 / "Editor's Verdict: Very Good" / "not a frontier" / Two-Part Architecture / FAQPage all present). **Perplexity editorial gate: PENDING user's manual run** (priority: confirm the review is honest about the capability ceiling [not overselling local as a frontier replacement], the two-part architecture is clear, limitations are foregrounded, no unsupported claims / no "$200/mo" hype parroted).
- GitHub Copilot Token Billing 2026 post ✅ (June 28, 2026, datePublished/dateModified 2026-06-24) — `blog/github-copilot-token-billing-2026.html`, AIToolGrade Team. ANALYSIS + ALTERNATIVES blog post (NOT a review; not in nav.js / compare.html; no review-count change). Target KW "github copilot pricing 2026" (secondary: "github copilot token billing", "github copilot ai credits", "github copilot alternatives 2026"). Built from the cursor-pricing-2026 structural template + a new **FAQPage** schema block. **THE ANGLE held:** NOT "Copilot got greedy, flee to X" — it's the industry-wide end of subsidized flat-rate AI coding; "alternatives" = pick the metering model that fits your usage, because no truly unlimited tier exists to flee to. **ACCURACY GUARDRAILS all honored:** base subscription prices UNCHANGED (Pro $10 / Pro+ $39 / Max $100 / Business $19 / Enterprise $39 — stated as the #1 misconception up top); the change is the METER (PRUs → token-metered AI Credits, 1 credit = $0.01, June 1 2026); code completions + Next Edit Suggestions stay FREE, chat/agents/code-review consume credits (code review also burns Actions minutes); fallback REMOVED (agentic sessions now hard-stop, no drop-to-cheaper-model); annual plans retired. **Extreme bill numbers ($29→$750, 10–50×) carried but QUALIFIED + attributed** (TechCrunch May 30 "golden age… at an end for the little guy"; "what a joke"; r/programming + r/cursor_ai; the "baited" narrative) — explicitly framed as heavy-agent/expensive-model/preview-estimate cases, NOT typical, with the fallback-removal "bill becoming legible" nuance. **GitHub mitigations noted** (pay-as-you-go, user-level budget controls, preview bill + usage dashboard, sign-ups reopened June 16) — metering framed as economically defensible, clumsy rollout, not pure villainy. **AEO build:** answer-first "The short answer" box (June 1 / prices unchanged / meter is the difference); FAQPage schema with 6 buyer Qs (raise prices? completions free? bill jump? best alternatives? Claude Code cheaper? unlimited removed?) mirrored by a visible FAQ section; clean plans/credits table + alternatives-by-usage table. **COI BOX present** (yellow disclosure: site built with Claude Code; AND scrupulously honest — Claude Code is token-metered too, NOT an unlimited escape; Cursor has its own overages; local LLMs trail the frontier). Alternatives routed by usage profile, all linking existing reviews: stay-on-Copilot / Cursor (8.8) / OpenCode + aider (open-source BYOK) / Claude Code Max tiers ($100/$200, metered) / local LLMs (Ollama/llamafile). Internal links: Cursor, OpenCode, aider, Claude Code reviews + cursor-vs-windsurf comparison + cursor-pricing-2026 + best-ai-coding-agents-2026 + AI Coding category; **reciprocal link added back from cursor-pricing-2026.html** related-reading. Card added to blog/index.html (top, newest-first, 💳). Article + BreadcrumbList + FAQPage schema all valid (3 blocks); all 8 TOC anchors resolve. Prohibited-language + superlative scan CLEAN (incl. "unmatched"/"revolutionary"/"game changer" — zero). No hands-on/first-person claims; all pricing, backlash, and cost figures attributed + qualified. sitemap URL lastmod 2026-06-24 (weekly/0.7). Committed 69f65ee, pushed, SSH force-pulled to Hostinger; live HTTP 200 confirmed (AI Credits / June 1 2026 / "Pro is still $10" / "completions stay free" / "token-metered too" / FAQPage all present; sitemap + index card propagated). Perplexity editorial check: pending user's manual run (priority: billing mechanics accurate [base prices unchanged / completions free / fallback removed], extreme figures qualified not sensationalized, alternatives honest [no tool sold as "unlimited", Claude Code noted metered + COI disclosed], GitHub mitigations noted).
- Windsurf → Devin Desktop review REFRESH ✅ (June 24, 2026, dateModified 2026-06-24) — REFRESH of existing `review/windsurf.html` (same URL/slug/AIToolGrade Team byline; AI Coding). NOT a new file — windsurf.html holds the "windsurf" search value, kept for continuity. **VERIFIED AT SOURCE** (devin.ai/blog/windsurf-is-now-devin-desktop, devin.ai/pricing, devin.ai/desktop, docs.devin.ai/desktop/acp): (1) rebrand June 2, 2026 OTA, Agent Command Center = default surface [CONFIRMED]; (2) pricing Free $0 / Pro $20 / Max $200 / Teams $80 base + $40/seat / Enterprise custom, quota-based [CONFIRMED on live pricing page] — one secondary report that Max was restricted to existing subs as of June 11 was UNVERIFIED at source and OMITTED; (3) Cascade EOL July 1, 2026 → Devin Local (Rust, ~30% more token-efficient, subagents) [CONFIRMED]; (4) ACP runs Codex CLI/Claude Agent/OpenCode/Junie/Gemini CLI, requires Pro/Max/Teams, external-agent billing+terms fall to that provider [CONFIRMED]; (5) ownership Codeium→Windsurf, OpenAI ~$3B collapsed, Google ~$2.4B acquihire, Cognition ~$250M [CONFIRMED]; (6) carryover — VS Code base/extensions/keybindings/LSPs/MCP/plans carry over, **SWE-1.5 now superseded by SWE-1.6** [CONFIRMED]; FedRAMP High was a *legacy Windsurf* milestone NOT re-asserted post-rebrand (framed as continuity-implied, not claimed) and "flow-state" language COULD NOT be confirmed (not asserted). **CONTENT:** prominent rebrand callout up top + reframe throughout (kept "Windsurf" legible for searchers); new "ACP Pivot: Agent Command Center" + "Cascade Is Being Retired" sections; intro retitled "From Codeium to Windsurf to Devin Desktop"; pricing/sidebar/vs-Cursor table/pros-cons/community-sentiment/verdict all refreshed; title "Windsurf (Now Devin Desktop) Review 2026 | AIToolGrade"; tool-row "Devin Desktop (formerly Windsurf)" + devin.ai/desktop; CTAs → devin.ai/desktop. **COI BOX ADDED** — the existing file had NO COI box despite the brief assuming one; added the standard yellow box with the nuance that Devin Desktop competes with Claude Code yet can run Claude Agent inside it via ACP (site built with Claude Code). **SCORE CHECKPOINT — held at 8.2, NO CHANGE** (within 0.2, no pause): re-ran rubric on current product — Integration 8.5→9.0 (ACP openness/open multi-agent), Support&amp;Docs relabeled **Support&amp;Maturity** 6.5→6.0 (rebrand + Cascade EOL + Devin-roadmap transition); Ease 8.5 / Features 9.0 / Value 7.5 held; opposing moves roughly cancel exactly as the dossier predicted. Schema ratingValue 8.2 unchanged; itemReviewed name → "Devin Desktop (formerly Windsurf)", offer url → devin.ai/desktop, dateModified 2026-05-29→2026-06-24. Both JSON-LD blocks valid; all 12 TOC anchors resolve (2 new sections added to TOC). **CARD-COPY SYNC** (the deferred follow-up): category/coding.html (card + intro Cascade mention), compare.html (row), reviews.html (card) — "Cascade/windsurf.com" → "Windsurf (Devin Desktop)/devin.ai/desktop" + open-multi-agent framing; scores already 8.2 (untouched). Internal links: comparison post (already updated June 24) + AI Coding category confirmed; added contextual links to Claude Code review (ACP nuance) + Cursor. Prohibited-language + superlative scan clean (incl. "unmatched" — zero; old "only serious option"/"widest reach" softened to "one of the few"/"among the widest"; "fastest" claim attributed to vendor). No hands-on/first-person claims. NO review/blog count change (refresh); nav.js untouched (label still "Windsurf" — kept for search). sitemap lastmod 2026-06-24 (monthly/0.8). Committed dc2fcf6, pushed, SSH force-pulled to Hostinger; live HTTP 200 confirmed on the unchanged URL (Devin Desktop / Agent Command Center / ACP / July 1 2026 / SWE-1.6 / COI / 8.2 / devin.ai/desktop all present). Perplexity editorial check: pending user's manual run (priority: confirm the rebrand is stated accurately+prominently, Cascade EOL + ownership transition factual+attributed, pricing reflects current Devin Desktop tiers, COI present, verdict reflects a product in transition without overstating).
- DeepSeek V4 review REFRESH ✅ (June 24, 2026, dateModified 2026-06-24) — REFRESH of existing `review/deepseek-v4.html` (same URL/slug/AIToolGrade Team byline; AI Coding). NOT a new model — "V4-Pro" is the family flagship the page already covered, so refreshed in place per the queue's "refresh-check" instruction. Verified at api-docs.deepseek.com/quick_start/pricing + DeepSeek: V4-Pro standing price **$0.435/M input, $0.87/M output, $0.003625/M cache-hit** (the 75% cut became PERMANENT May 22, 2026 — no longer promotional); V4-Flash $0.14/$0.28; variants V4-Pro (1.6T/49B active) + V4-Flash (284B/13B active), both 1M context, MIT, HF weights; three reasoning modes (non-thinking/Think High/Think Max), V4-Pro-Max = Think-Max posting 80.6% SWE-bench. **TWO BIG RECALIBRATIONS:** (1) PRICING — page already said "permanent," kept/tightened; reframed the cost story from INPUT to OUTPUT tokens because the input edge collapsed (Opus 4.8 is now $5/M, so $0.435 vs $5 ≈ 11x, not 34x) — output basis is ~28x vs Opus 4.8 / ~34x vs GPT-5.5 (the dossier's framing). (2) FRONTIER — dropped all "near-parity / statistical tie / within a point / effectively indistinguishable" language; V4-Pro 80.6% is now framed as top OPEN-WEIGHT result that trails the closed frontier clearly (Opus 4.8 ~88.6%, Fable 5 ~95.0%, both from the claude-api skill catalog). Also: noted the 1M-context advantage is GONE (Opus 4.8 + Fable 5 both ship 1M now — reframed to "default, in an open-weight model," not exclusivity); added variant/reasoning-mode clarity; foregrounded world-knowledge/SimpleQA/HLE + long-context-retrieval weaknesses. Benchmark table rebuilt (V4-Pro-Max / Opus 4.8 / Fable 5 with input+output prices + open-weights row, all verified rates — avoided fabricating GPT-5.5 $ by using Fable 5's verified $10/$50 as the third column); workload table recomputed on verified rates (V4-Pro / Opus 4.8 / Fable 5) with a stated input-heavy-mix caveat. **COI:** page already had an editorial-disclosure box (direct Claude-vs-DeepSeek coding comparison + site built with Claude); kept it, updated Opus 4.7 → 4.8. **PREVIEW vs GA:** the official-docs WebFetch said "GA" but the dossier + multiple secondary sources + existing page say preview — kept the preview framing (conservative, well-sourced, dossier-instructed; not a strong-enough contradiction to pause). **SCORE CHECKPOINT (no pause needed):** re-ran the page's equal-weight rubric (Ease 7.0 / Features 9.0 / Value 10 / Integration 8.0 / Support 6.5 = 8.1). Value already maxed (permanent pricing reinforces it); frontier gap pressures competitiveness down by ~the same — **net 8.1, no change**, within the 0.2 threshold so proceeded without showing a breakdown (matches the dossier's predicted "Value up vs competitiveness down roughly cancel"). Internal links: added OpenCode (open-weight CLI peer) + AI Coding category to the related-reviews box; OpenCode also linked in the verdict; kept Cursor/Copilot/Antigravity. dateModified 2026-06-24, byline "Last verified June 2026," meta-row "Updated June 2026," sitemap lastmod 2026-06-24 (monthly/0.8). Review + BreadcrumbList schema both re-validated (ratingValue 8.1); all 9 TOC anchors resolve. Prohibited-language + superlative scan clean (incl. "unmatched" — zero; deliberately used "no open-weight peer on cost" framing per the brief). No hands-on/first-person claims. NO review/blog count change (existing page); nav.js + compare.html untouched. Committed b5743fe, pushed, SSH force-pulled to Hostinger; live HTTP 200 confirmed on the unchanged URL (new title "Open-Weight Cost Leader", "Cost Leader, Not the Capability Leader" verdict, ~88.6%, Opus 4.8, Think Max, "Last verified June 2026" all present). Perplexity editorial check: pending user's manual run (priority: confirm pricing reads as permanent standing rates not a promo; frontier comparison reflects the current gap vs Opus 4.8 / Fable 5 not April near-parity; open-weight/cost-leadership accurate; Claude comparison COI-disclosed).
- aider review ✅ (June 23, 2026, datePublished/dateModified 2026-06-23) — AI Coding, **7.8**, AIToolGrade Team. `review/aider.html`. Git-native, Apache-licensed, model-agnostic terminal pair-programming CLI (`pip install aider-chat`). Target KW "aider review" (sec. "aider ai coding", "aider vs opencode", "aider pricing"). Built from the OpenCode review as the structural/style template (closest peer — open-source CLI coding agent with COI box). **THE HONEST ANGLE — momentum caveat foregrounded, NOT buried:** dedicated "The Momentum Question" section on (a) slowed development (repo's last push May 22, 2026) and (b) stale curated model guidance (aider.chat still recommends Claude 3.7 Sonnet, DeepSeek R1, o1/o3-mini, GPT-4o) while peers ship daily — framed as *capability intact, velocity down* (model-agnostic, so you CAN point it at any current model yourself). **Signature strength credited honestly:** auto-commit-per-edit git workflow described as "the most granular git integration among CLI coding agents" + "a first-class feature rather than a convenience" — per the brief's required phrasing; "unmatched" deliberately avoided. Pricing: FREE / open-source, NO paid tiers, BYOK (one aggregator's false "Pro/Business plans" template error explicitly NOT repeated). Local-model/privacy (Ollama/LM Studio, fully offline) called out for fintech/healthcare/gov. Repo-map vs whole-context tradeoff stated even-handedly (Claude Code large-context pass may catch cross-cutting relationships a repo map misses on big monorepos). **Rubric (equal-weight mean of 5):** Output 8.0 / Ease 6.5 / Value 9.5 / Features &amp; Integrations 8.5 / **Support &amp; Maturity 6.5** → **7.8** — matches the ~7.8 provisional EXACTLY (no divergence, no checkpoint). Velocity caveat lands in Support &amp; Maturity (6.5); Value 9.5 (free + local ≈ $0). Scored INDEPENDENT of GitHub stars (~46K aider vs ~176K OpenCode) and benchmark leaderboards (Terminal-Bench top is Codex/GPT-5.5 + Claude Code/Opus 4.8; aider not a bench-topper) — all attributed as third-party signals only. Carries the yellow **COI box** (open-source competitor to Claude Code, which builds this site; can also run on Claude models) — same treatment as the OpenCode review. ~2,400 words. Review + Article + BreadcrumbList schema all valid; 9 TOC anchors resolve; prohibited-language + superlative scan clean (incl. "unmatched" — zero; three "genuinely" hits are measured/comparative — "genuinely useful/different/needs" — none are the banned transformative/exceptional/impressive combos). No hands-on/first-person claims. Added: nav.js AI Coding entry (after OpenCode), category/coding.html card + count 14→15, reviews.html AI Coding card, homepage AI Coding cat-count 14→15, sitemap URL lastmod 2026-06-23 (monthly/0.8). **Reciprocal links** added from review/opencode.html → aider (comparison-table cell + body, both "Aider" mentions). Internal links out: OpenCode review (cluster pair), Claude Code review, AI Coding category, best-ai-coding-agents-2026 post. NOT added to compare.html (recent-review curated-subset convention — every coding review since DeepSeek left out). Committed 9d7232f, pushed, SSH force-pulled to Hostinger; live HTTP 200 confirmed (7.8 + "May 22, 2026" + "most granular git integration" + COI + BreadcrumbList present; category count 15 + sitemap URL live). **EDITORIAL POLISH (same-day, June 23 2026, commit 291fbe7, dateModified unchanged 2026-06-23, NO score/count change):** tightened per a Perplexity pass — (1) strengthened the slowdown as a BUNDLE (no recent releases + stale model guidance + dropped commit cadence vs daily-shipping peers, not the May 22 date alone); (2) de-duped the momentum point so each mention does a distinct job (intro frames / momentum section = evidence bundle / pros-cons = one compressed line / score = one-line justification / verdict = interprets the trade-off); (3) sharpened repo-map-vs-large-context with a concrete mental model ("repo maps optimize for precision and cost; large-context agents optimize for holistic reasoning across a codebase"); (4) trimmed wordiness + explain-it-twice passes; (5) added a scoring-philosophy line ("Output Quality reflects real-world code accuracy and iteration success across models"); (6) tightened the COI line ("We use Claude Code internally to build AIToolGrade…" — still explicit); (7) removed a duplicate GitHub-stars mention, broke long sentences, cut the "not a takedown / a reassessment" cliché. Preserved verbatim the flagged memorable lines ("commit-per-edit is the workflow, not a feature", "adopted with eyes open", the privacy/local-first framing, the aider-vs-OpenCode decision heuristic). Prohibited + superlative scan (incl. "unmatched") clean; 3 schema blocks valid; HTTP 200 reconfirmed. Perplexity editorial check: pending user's manual run (priority: confirm momentum/stale-guidance caveat reads factual + attributed, free/BYOK/no-paid-tiers pricing accurate, stars/leaderboards framed as signals not proof, COI present).
- Grok Imagine Video vs Runway vs Sora 2026 comparison ✅ (June 21, 2026, datePublished/dateModified 2026-06-21) — `blog/grok-imagine-video-vs-runway-vs-sora-2026.html`, AIToolGrade Team. Comparison BLOG post (no nav.js / compare.html / review-count change). Target KW "grok imagine video vs runway" (sec. "grok vs runway vs sora", "best ai video generator 2026"). Built from the v0-vs-Lovable-vs-Bolt structural template. **NO UNIVERSAL WINNER — use-case routing:** Runway (8.9) for control/consistency/client work; Grok Imagine Video (7.5) for cheapest, fastest image-to-video from a still, *only* after weighing the safety record + 720p ceiling; Sora exiting (consumer app discontinued Apr 26 2026, API sunsets **Sept 24 2026**, "Spud" replacement on a different architecture) → migrate, don't build. **Canonical on-site scores pulled, none invented:** Grok 7.5 + Runway 8.9 from their live reviews; **Sora has NO on-site review → covered as the exiting option, no fabricated score** (table cell reads "Not separately reviewed — exiting"). **SAFETY DISCIPLINE:** Grok's documented moderation failure carried into the verdict, NOT a footnote — dedicated "Trust & Safety" callout box + a "Trust and safety" head-to-head row + a line in the verdict; attributed (NBC News Apr 2026, WIRED Jun 2026, CA federal class action Mar 2026, Canada privacy commissioner, EU DSA, UK Ofcom), ZERO operational/bypass detail, sober tone. **Leaderboards = contested third-party signal, not a crown:** Grok #1 on one Image-to-Video Arena but ~#10 on Artificial Analysis; Runway led at launch (~1247 Elo) but since dropped out of the AA top 10; one line noting none of the three is the current AA quality leader (Veo 3.1 / Seedance 2.0 / Kling 3.0 rank higher). Structure: intro (post-Sora landscape) → TOC (7 anchors) → at-a-glance table → Sora (exiting) → Runway (editor-first pro) → Grok (cheap/fast + safety foregrounded) → head-to-head (price / quality+leaderboards / control / trust) → who-picks-which routing table → verdict. Internal links: Grok review, Runway review, AI Video category, v0-vs-Lovable-vs-Bolt post; **reciprocal link added from review/grok-imagine-video.html → this comparison.** Blog index card added; sitemap URL lastmod 2026-06-21 (weekly/0.7). Article + BreadcrumbList schema both valid. Prohibited-language + superlative scan clean (the three "best" hits are two explicit no-winner negations + the standard "Best suited to" table label). No hands-on/first-person claims; rankings + safety reporting attributed. NO COI box (video-generation tools, not Claude substitutes). Committed b24ab71, pushed, SSH force-pulled to Hostinger; live HTTP 200 confirmed with key content present (no-winner verdict, Aurora engine, NBC News). Perplexity editorial check: pending user's manual run (the build can't reach Perplexity directly — paste the live URL and confirm safety factual/attributed/non-sensational + carried into verdict, leaderboards contested, Sora discontinuation accurate, no universal winner crowned).
- Grok Imagine Video 1.5 review ✅ (June 21, 2026) — AI Video, **7.5**, AIToolGrade Team. xAI's image-to-video model on the Aurora engine (native synced audio, up to 15s at 480p/720p, image-to-video only — explicitly NOT text-to-video per xAI's model docs; GA June 16, "wide release" June 17; API still carries a `-preview` alias). Built into the EXISTING AI Video category (the brief's "Video Generation — NEW category" tag was resolved to AI Video, not a new category). **SAFETY RECORD FOREGROUNDED + SCORED:** dedicated sober "The safety record" section on the late-Dec-2025/early-Jan-2026 reporting (TechTimes et al.) that the Grok Imagine image feature was misused at scale to generate non-consensual sexualized content, including content appearing to depict minors — attributed, ZERO operational detail, no lurid language, framed as a trust assessment/warning. Rubric (equal-weight mean of 5): Output 8.5 / Ease 8.5 / Value 9.0 / Features &amp; Integrations 7.5 / **Trust &amp; Maturity 4.0** → **7.5** (matches the ~7.5 provisional; deliberately NOT the brief's pre-safety 8.5–9.0). Scored INDEPENDENT of the #1 Image-to-Video Arena ranking (third-party signal only). Verdict foregrounds the safety caveat so the composite is not read as an endorsement. No COI box (xAI's video model is not a Claude substitute; the Grok chatbot is a separate product). Pricing: free web (~5/day, no X Premium) / SuperGrok $30/mo / xAI API $0.08/sec 480p, $0.14/sec 720p (~$4.20/min, ~86% below Sora 2 Pro), audio included, +$0.01 image input; also via 3rd-party ImagineArt — qualified as a June 2026 snapshot (verify docs.x.ai / grok.com). Added: nav.js AI Video entry, category/video.html card + count 4→5 (plus a pre-existing prohibited-word fix on that page's Runway card: "unmatched" → "strong"), reviews.html card, homepage AI Video cat-count 4→5, sitemap URL lastmod 2026-06-21. NOT added to compare.html (recent-review curated-subset convention). Review + Article + BreadcrumbList schema all valid; 8 TOC anchors resolve; prohibited-language + superlative scan clean; no hands-on claims. Committed 0625b08, pushed, SSH-deployed; live HTTP 200 confirmed (7.5 + safety section + Trust bar + count all present). Perplexity editorial check: pending user's manual run (priority: confirm the safety-record framing reads factual/attributed/non-sensational, the leaderboard is a third-party signal, and image-to-video — not text-to-video — is accurate). The dependent "Grok Imagine Video vs Runway vs Sora 2026" comparison remains OPEN (build next, same safety caveat).
- Notion AI REVIEW refresh + re-score ✅ (June 19, 2026, dateModified 2026-06-19) — REFRESH of existing `review/notion-ai.html` (same URL/slug/AIToolGrade Team byline). Companion to the June 19 pricing-blog refresh; resolves the stale-review follow-up that was flagged in the OPEN queue. Verified at notion.com/pricing June 2026. CONTENT: corrected the central error — the review implied Plus includes usable AI; reality is Plus carries only the same limited trial as Free, so the entry point for full Notion AI is Business ($20/seat annual, $24 monthly) + Enterprise. Standalone $10 add-on framed as retired for new users (existing grandfathered, no single clean cutoff date). Plus price corrected $12 annual/$16 monthly → $10/$12. Custom Agents detail fixed: feature launched Feb 24 2026, paid Notion Credits billing began May 4 2026 ($10/1,000, pooled monthly, no rollover, Business/Enterprise only; only Custom Agent runs burn credits — routine writing/Notion Agent/AI search don't). Reframed who-it's-for around the lost cheap AI-only path; GPT-4→GPT-5-class in pros; added contextual link to blog/notion-ai-pricing-2026.html; schema offer price 12→20. **SCORE CHECKPOINT (user-gated): 8.6 → 8.4.** Re-ran the rubric on current pricing reality — only Value moved (8.0 → 7.5; capabilities Q&A 9.4 / Writing 7.6 / Ease 9.0 / Agents 8.7 unchanged) for the loss of any sub-$20 ongoing-AI path. −0.2 overall crossed the 0.2 stop-threshold, so paused and showed the per-dimension breakdown; user approved 8.4 (Value 7.5) over the more aggressive 8.3 (Value 7.0) and over no-change. Synced 8.4 across review verdict/sidebar/schema ratingValue + Value bar (number + width 80%→75%), reviews.html, category/productivity.html, compare.html, and two blog score citations (best-free-ai-tools-2026, best-free-ai-tools-students-2026). Checked all blog posts for any "Notion AI as comparison winner / banned superlative" framing tied to the old 8.6 — NONE found (the two blog hits were plain score citations, now synced; the 8.6 in best-ai-app-builders is Bolt's, not Notion's). Prohibited-language + superlative scan clean (one "genuinely useful" remains inside an attributed r/Notion quote — acceptable). Article/Review + BreadcrumbList schema re-validated. NO review-count change (existing page). Committed 6aa73ea, pushed, SSH-deployed; live HTTP 200 confirmed with refreshed content + 8.4 present. FLAG (separate, out of scope) — ✅ RESOLVED June 23, 2026 (end-of-session verify): the Bolt score drift on blog/best-ai-app-builders-2026.html was fixed in commit 26957c2 ("Fix Bolt score drift … 8.6 → 8.3 + reframe rank"). Verified the file now shows Bolt **8.3** (matches canonical), no 8.6 present anywhere. No further action. Perplexity editorial check: pending user's manual run.
- Notion AI pricing refresh ✅ (June 19, 2026, dateModified 2026-06-18) — REFRESH of existing `blog/notion-ai-pricing-2026.html` (same URL/slug/KW "notion ai pricing 2026"/AIToolGrade Team byline — NOT a new URL). Verified at notion.com/pricing June 2026. CORE CORRECTION: the old post implied Plus includes usable AI — false. Reality now: standalone $10 add-on RETIRED for new users (existing subscribers grandfathered — no single clean cutoff date, so framed as "retired for new purchases" rather than asserting one date); full Notion AI bundled into Business ($20/seat annual, $24 monthly) + Enterprise only; Free/Plus = limited AI trial only. Stale monthly prices fixed (Plus $16→$12, Business $25→$24; Plus annual $12→$10). ADDED a dedicated "The New Layer: Custom Agents and Notion Credits" section — feature launched Feb 24 2026, paid credit billing began May 4 2026 ($10/1,000, pooled across workspace, monthly, no rollover, Business/Enterprise only; ONLY Custom Agent runs burn credits — routine writing tools, included Notion Agent, AI search do not). The "August" date some sources cite = Workers needing credits (Aug 11), a separate thing. Reader-angle rewrite: cheap AI-only path is gone; for AI-only users a standalone ChatGPT/Claude/Perplexity (~$20/mo) is the cheaper route — interlinked review/chatgpt.html + review/perplexity.html. Neutral multi-model note (Business/Enterprise AI routes to GPT-5-class, Claude, others at no extra per-seat cost) — NO COI box (productivity tool, not a Claude substitute). Softened "best in class" → "strong"; removed "genuinely". Kept links to review/notion-ai.html, review/chatgpt.html, review/grammarly.html, chatgpt-vs-claude-vs-perplexity. Article + BreadcrumbList schema re-validated; both JSON-LD blocks parse; all TOC anchors (incl. new #custom-agents) resolve. dateModified + sitemap lastmod 2026-06-18 (weekly/0.7). Prohibited-language + superlative scan clean; no hands-on claims. NO nav.js / compare.html / review-count change (existing blog post). Committed fa25e55, pushed, SSH force-pulled to Hostinger; live HTTP 200 confirmed on the unchanged URL with refreshed content present (Custom Agents section, add-on-retired framing, Business bundling). FOLLOW-UP FLAGGED: review/notion-ai.html pricing is now stale (see OPEN queue) — deliberately not refreshed this pass. Perplexity editorial check: pending user's manual run (final gate).
- "Perplexity Max vs Pro 2026" comparison ✅ (June 16, 2026) — `blog/perplexity-max-vs-pro-2026.html`, AIToolGrade Team, ~1,950 words, KW "perplexity max pricing" (secondary: "perplexity max vs pro", "is perplexity max worth it"). Decision/COMPARISON post (lives in blog/, NOT a review — no nav.js / compare.html / review-count change). CORE ANGLE held: Max is 10x Pro ($20→$200); the honest answer for most readers is **Pro**, with Max a specialist power-user plan justified only by named recurring workflows. FRAMING: BLUF box, "test before you upgrade," who's-overpaying section, "pick your tier" decision table, and verdict all steer toward Pro — never nudge to the expensive tier. The Pro→Max DELTA is the heart (unlimited Labs vs ~50/30d, Model Council multi-model orchestration, Perplexity Computer ~10k credits, unlimited advanced models incl. Opus 4.8, early access, priority support). Competitive section NEUTRAL/even-handed — ChatGPT Pro ($200, different product) and Claude Max ($100, undercuts both) stated as plain facts, explicit "none is the winner," no pro-Claude bias (the site builds with Claude Code — that was the watched risk). Full pricing ladder table (Free/Pro/Max + Education $10 / Enterprise Pro $40 / Enterprise Max $325). Pricing+quotas+model availability all qualified as a June 2026 snapshot (verify at perplexity.ai/pricing); ARR figure OMITTED (tangential). Internal links: review/perplexity.html (pricing already current — Max $200 + Enterprise Max $325 present, NO refresh/flag needed), blog/chatgpt-vs-claude-vs-perplexity, chatgpt-go-vs-plus-vs-pro-2026, chatgpt-pro-100-vs-200-2026. Card added to blog/index.html (top, newest-first). Article + BreadcrumbList schema; datePublished/dateModified 2026-06-16; sitemap weekly/0.7 lastmod 2026-06-16. Prohibited-language + superlative scan clean; no hands-on claims. Live HTTP 200 confirmed. Editorial check: independent adversarial agent run at build returned PASS on honesty/pricing-qualification/competitive-even-handedness/no-hands-on; 3 tightening fixes applied (snapshot disclaimer extended to quotas+model availability; "genuinely useful"→"well-suited"). Manual Perplexity run still pending (user's final gate). CLOSES OUT the June 12, 2026 research brief.
- "v0 vs Lovable vs Bolt 2026" comparison ✅ (June 12, 2026) — `blog/v0-vs-lovable-vs-bolt-2026.html`, AIToolGrade Team, ~2,175 words, KW "v0 vs lovable" (secondary: "v0 vs bolt vs lovable", "best ai app builder 2026", "lovable vs bolt"). Built from on-site review scores as the single source of truth (v0 8.4 / Bolt 8.3 / Lovable 8.1). At-a-glance scorecard, per-tool sections (v0 frontend-first UI quality + the not-yet-full-stack limitation; Lovable chat-first full-stack on Supabase, easiest for non-coders; Bolt WebContainers browser dev env + framework breadth + Bolt Cloud + token unpredictability), shared-limitations section, decision matrix, verdict. FRAMING GUARDRAIL held: explicitly NO universal winner — leads scoped per-dimension ("best UI quality of the three", not "best builder"); ARR/traction figures ATTRIBUTED as reported (Lovable ~$20M ARR in ~2 months, Bolt ~$40M ARR in ~5–6 months), not bare fact. Pricing qualified as a June 2026 snapshot (verify at each official site); Lovable tiers kept conservative/aligned with its review per the brief. In-post links to review/v0, review/lovable, review/bolt + blog/best-ai-app-builders-2026; reciprocal contextual links added UP from all three reviews (v0 placeholder filled, bolt + lovable callouts updated). Card added to blog/index.html (top, newest-first). Article + BreadcrumbList schema; datePublished/dateModified 2026-06-12; sitemap lastmod 2026-06-12 (weekly, 0.7). Prohibited-language + superlative scan clean; no hands-on claims. NO nav.js / compare.html / review-count change (blog post). Live HTTP 200 confirmed. Perplexity editorial check: independent adversarial editorial agent run at build (manual Perplexity run pending).
- Cursor pricing refresh ✅ (June 12, 2026) — REFRESH of existing `blog/cursor-pricing-2026.html` (same URL/slug/KW "cursor pricing 2026" — NOT a new URL; no cannibalization). AIToolGrade Team. Retitled keyword-forward: "Cursor Pricing 2026: What Changed and What It Really Costs." Pricing table updated to current six 2026 tiers (Hobby Free / Pro $20 w/ $20 credit pool / Pro+ $60 ~3x / Ultra $200 ~20x / Business $40, Premium ~$120 / Enterprise custom; ~20% annual). Verified at cursor.com/pricing June 2026. NEW plain-English credit-mechanic explainer (the real story): dollar-denominated pool; Auto mode unlimited and does NOT draw credits; manual frontier-model selection (Claude Opus/Sonnet, Gemini) DOES; pool exhaustion → API-rate, no-markup, billed in arrears; Tab ~unlimited; org bills swing on usage not seat count. Strengthened "what changed June 2025 + why backlash persists": request→credit switch, rushed/poorly-communicated rollout, July 4 2025 public apology + refunds (~Jun 16–Jul 4), Aug 2025 Teams→variable API billing. FRAMING GUARDRAIL held: "nagware" presented as an ATTRIBUTED representative Reddit/forum community quote, explicitly "their framing, not ours" — never AIToolGrade's verdict; backlash/apology/refund stated as documented facts, community feelings not stated as objective fact. Added cost-control tips + "if unpredictability is the problem" alternatives note → interlinked review/opencode.html (open-source/BYOK escape hatch) + blog/best-ai-coding-agents-2026.html; kept/refreshed Cursor + Windsurf review links. dateModified 2026-06-12, byline "Last verified June 2026," sitemap lastmod 2026-06-12. Article + BreadcrumbList schema re-validated. Prohibited-language grep + superlative scan clean; no hands-on claims. Live HTTP 200 confirmed. Perplexity editorial check: independent adversarial editorial agent run at build (pending manual Perplexity run). NO review/blog count changes (existing post).
- OpenCode review ✅ (June 12, 2026) — AI Coding, 8.4, AIToolGrade Team. Open-source, MIT-licensed, model-agnostic coding AGENT (agentic loop, not autocomplete); Go TUI + Bun/JS HTTP server, SQLite, client-server so multiple frontends drive one session. Built by the SST team (now "Anomaly"); repo github.com/sst/opencode. NEWS HOOK: entered LogRocket's June 2026 dev-tool power rankings at #1, displacing Cursor — framed as news/context, NOT scored on it. All adoption metrics ATTRIBUTED (~160K GitHub stars, ~7.5M MAU, 900+ contributors, #1 on HN March 2026 — "per LogRocket/secondary reports/community reporting"). Differentiators: 75+ providers switchable mid-session (Claude/GPT/Gemini/DeepSeek/local via Ollama/LM Studio), LSP diagnostics fed back into the agent loop for compiler-grade self-correction (uncommon among major agents), multi-session, MCP, per-agent permissions, Scout research agent. Cost model: free MIT core + BYOK (pay only provider API) or local at ~$0 marginal. CAVEATS carried throughout: ~78% slower than Claude Code on same model (Builder.io, Sonnet 4.5) BUT more thorough (21 more tests avg, DataCamp); terminal-first + BYO key (not beginner-friendly); 1GB+ RAM; aggressive release churn; community-only support, no SLA. AIR-GAP presented WITH the documented caveat — session-title generation reportedly phones home to OpenCode cloud even in local mode (GitHub issue #16117); framed as a real strength to verify/configure, not an unqualified guarantee. Carries the yellow COI box (AIToolGrade builds the site with Claude Code; OpenCode competes with Claude Code AND can run on Claude models). Rubric: Output 8.5 / Ease 7.0 / Value 9.5 / Features & Integrations 9.5 / Support & Maturity 7.5 → 8.4 (provisional 8.5; 0.1 divergence, immaterial; same resolution as v0). Scored INDEPENDENT of the #1 ranking. ~2,970 words. Review + Article + BreadcrumbList schema. NOT added to compare.html (curated subset — every coding review since DeepSeek left out). Prohibited-language grep clean; live HTTP 200 confirmed. Perplexity editorial check: pending manual run (independent adversarial editorial agent review run at build). datePublished/dateModified 2026-06-12.
- v0 by Vercel review ✅ (June 12, 2026) — AI Coding, 8.4, AIToolGrade Team. Vercel's AI development platform; natural-language prompts → React + Tailwind + shadcn/ui, one-click Vercel deploy. The news hook is the **February 4, 2026 rebuild**: added Git integration, a VS Code-style editor, a production-mirroring sandbox runtime, GitHub repository import, server-side/API-route handling, database connectivity (Snowflake, AWS), agentic workflows, and env-var import from existing Vercel projects — but pricing did NOT change with the rebuild. ACCURACY GUARDRAIL held: framed as moving TOWARD full-stack but NOT a full-stack builder / not at Bolt/Lovable parity — the frontend-first gap is the center of the verdict, not a footnote. 5-tier credit/token-metered pricing: Free $0 (~$5 credits) / Premium $20 / Team $30/user / Business $100/user / Enterprise custom. Markdowns: frontend-first, deep Vercel lock-in, hard-to-predict credit pricing, thin free tier. Unverified "6M+ users" claim OMITTED (only a single secondary 4M figure surfaced; left out entirely). Rubric: Output 9.0 / Ease 8.5 / Value 7.0 / Features & Integrations 8.5 / Support & Maturity 8.5 → weighted to 8.4 (top of the app-builder cluster, above Bolt 8.3, held under 8.5 by the full-stack gap + lock-in). Provisional was 8.5 — 0.1 divergence, immaterial. No COI box (app/UI builder, not a Claude substitute — consistent with other app-builder reviews). NOT added to compare.html (curated subset; Lovable, the closest peer, is itself absent, and every coding review since DeepSeek was left out). Review + Article + BreadcrumbList schema. Prohibited-language grep clean; live HTTP 200 confirmed. Perplexity editorial check: pending manual run. datePublished/dateModified 2026-06-12.
- ZoomMate review ✅ (June 12, 2026) — Productivity, 7.2, AIToolGrade Team. Zoom's agentic AI "work surface" add-on ($20/user/mo on any paid Zoom plan, AI credits included) that turns meeting conversations into finished work, not just summaries. Three capabilities: Agentic Search (across Zoom/web/Salesforce/ServiceNow/Workday), Orchestration (meeting context as the trigger to update records / schedule / keep Jira current), Content Creation (formatted decks/docs/sheets/plans from transcript + enterprise data, landing into Zoom Canvas/Slides/Sheets/Paper). Built on Zoom's March 2026 "system of action" vision; positioned vs Microsoft Copilot + Slack AI. Integrations: Salesforce, Jira, Slack, ServiceNow, Workday, Google Workspace, Microsoft 365. Scored conservatively on maturity — GA only ~2 weeks, North America only, enterprise-leaning, unproven integration reliability/governance at scale (open questions analysts are already flagging). Rubric landed at 7.2 (Output 7.5 / Ease 7.5 / Value 7.0 / Features &amp; Integrations 8.0 / Support &amp; Maturity 6.0), matching the provisional. No COI box (meeting/workflow agent, not a direct Claude substitute — consistent with other non-LLM-competitor productivity tools). NOT added to compare.html — agentic productivity agents (perplexity-computer, claude-cowork) were also deliberately excluded from the curated subset. Verdict: promising direction, not yet a proven default; recommend a scoped pilot. datePublished/dateModified 2026-06-12.
- "ChatGPT Go vs Plus vs Pro 2026" blog post ✅ (June 11, 2026) — Comparison hub, AIToolGrade Team. Covers the three individual-buyer tiers people actually confuse: Go $8, Plus $20, Pro $100/$200. Frames the decision, not the catalog. Key facts: Go runs **GPT-5.5 Instant** in regular chat (CORRECTED June 11 — GPT-5.5 Instant is the default base across ALL tiers incl. Go/Free per the "Model versions verified" source-of-truth line above; the earlier "Go runs GPT-5.3" claim was a stale-secondary-source drift. Go's real gap is no GPT-5.5 Pro + feature exclusions, NOT an older base model), still shows ads on Free/Go in the US since Feb 9, 2026, and excludes reasoning models / Sora / Agent Mode / Deep Research / Tasks. (Live blog `chatgpt-go-vs-plus-vs-pro-2026.html` verified clean — no GPT-5.3 present.) Plus = default for most professionals (full suite, ad-free, $20 held three years; GPT-5.5 default since Apr 23, 2026). Pro $100 (launched Apr 9, 2026, price-matched to Claude Max) and $200 share the same model suite — only volume differs (5x vs 20x Plus); the Pro $100 "10x Codex" promo expired May 31, 2026 (now 5x); $200 is for parallel/heavy-Codex/1M-token workloads. Naming caveat callout: two tiers display "Pro" in billing — verify at chatgpt.com/subscription. Codex Mobile free on all plans since May 14, 2026. 2,267 words. At-a-glance comparison table, TOC, decision section, verdict. Internal links to review/chatgpt.html + both sibling ChatGPT pricing posts; reciprocal contextual links added UP from chatgpt-go-vs-plus-2026 and chatgpt-pro-100-vs-200-2026. No COI box (pure ChatGPT pricing, no Claude head-to-head — consistent with the two sibling posts). datePublished/dateModified 2026-06-11.
- MiniMax M3 review ✅ (June 10, 2026) — AI Coding, 7.9, AIToolGrade Team. Open-weight frontier model from MiniMax (Shanghai), launched June 1, 2026. First open-weight model to combine frontier coding (59% SWE-Bench Pro, edging GPT-5.5's 58.6%), a 1M-token context, and native text/image/video input. New MSA sparse-attention architecture (brought back after M2 removed it) reports 15.6x faster decoding / 9.7x faster prefill at 1M context. $0.60/M input (~12x cheaper than Claude Opus 4.7; $0.30/M launch promo). Also: desktop computer operation, 66% Terminal-Bench 2.1, 83.5 BrowseComp, OpenAI-compatible API, MiniMax Code subscription. Carries the yellow COI box (AIToolGrade uses Claude; Opus 4.7/4.8 is a direct competitor) + the same Chinese-company / 2017 National Intelligence Law data-residency treatment as DeepSeek V4 and Kimi Code. Held to 7.9 because benchmarks are vendor-reported (independent verification pending), weights hadn't shipped at launch (~June 11 HuggingFace), and the model is new — note in review says score may rise in 60-90 days. Benchmark caveat carried throughout. NOT added to compare.html (consistent with deepseek-v4/claude-code/kimi-code/grok-build). datePublished/dateModified 2026-06-10.
- "Grok Build vs Codex vs Claude Code 2026" blog post ✅ (June 9, 2026) — Comparison, AIToolGrade Team. Three terminal coding agents: Claude Code (Anthropic, Opus 4.7 87.6% SWE-Bench, 1M context), Codex CLI (OpenAI, GPT-5.5 88.7% SWE-Bench, ~2.5x faster / 240+ tok/s, Terminal-Bench 2.0 82.0% vs Claude's 69.4%, 1M context, omnimodal, bundled in ChatGPT Pro/Plus), Grok Build (xAI, grok-build-0.1 70.8% SWE-Bench, 256K context — NOT 2M, 8 parallel sub-agents in isolated Git worktrees, $99/mo intro → $299/mo). Carries yellow COI box near top + editorial disclosure at bottom (AIToolGrade uses Claude Code; scored conservatively 8.0). Calls out the $99→$299 Grok pricing trajectory, the June 15 2026 Claude Code metered-credit billing change, and benchmark caveats (vendor-reported, different eval setups). Grok API $0.20/M input = order of magnitude cheaper than the other two. 2,160 words. Links to all three reviews + best-ai-coding-agents-2026. datePublished/dateModified 2026-06-09. NOTE: source spec's Profile 2 limitation called Codex "smallest context window" but its own benchmark table puts Codex at 1M and Grok at 256K — resolved in favor of the table (Codex limitation framed as ecosystem lock-in + depth gap).
- Cursor pricing update ✅ (June 7, 2026) — review/cursor.html. June 1, 2026 Teams restructure: single Teams row split into Teams Standard ($40/seat, split credit pools — Composer/Auto vs third-party frontier models) and NEW Teams Premium ($120/user/mo, $96 annual — higher credit allocation, priority access); Enterprise (custom) row added. Added a "What Changed — June 2026" callout; relabeled the older callout "What Changed — June 2025". dateModified → 2026-06-07, byline → June 2026. Screenshot caption left at May 2026 (image unchanged).
- Grok Build review ✅ (June 7, 2026) — AI Coding, 6.7, AIToolGrade Team. xAI's first terminal-native agentic coding CLI; third lab-backed entry alongside Claude Code and Codex CLI. Standout feature is 8 parallel sub-agents each isolated in its own Git worktree — a genuine architectural first the category lacks. Underlying grok-build-0.1 scores 70.8% SWE-Bench Verified (17 pts below Claude Code's 87.6%); 256K context; MCP-compatible (Claude Code MCPs work unchanged); plan mode; headless -p CI mode. Arena Mode announced but not yet live. Carries the yellow COI box (AIToolGrade uses Claude Code; Grok Build is a direct competitor). Pricing trajectory is the key practical fact: $99/mo SuperHeavy intro reverts to $299/mo after 6 months (most expensive in category); SuperGrok $30 / X Premium+ $40 give basic access; API $0.20/M in, $1.50/M out (cheapest tokens in category). Early-beta score — revisit Q3 2026 when Arena Mode ships. datePublished/dateModified 2026-06-07. NOT added to compare.html (consistent with claude-code/kimi-code/deepseek-v4, which were also left out of that curated subset).
- Kimi Code review ✅ (June 5, 2026) — AI Coding, 7.8, AIToolGrade Team. Moonshot AI's open-source Claude Code competitor powered by Kimi K2.6 (1T-param MoE, 32B active; 80.2% SWE-bench Verified, ties GPT-5.5 on SWE-bench Pro). Leads on the MCP-compatibility migration story (every Claude Code MCP server works unchanged) and Agent Swarms (up to 300 parallel agents). Carries the yellow COI disclosure box (AIToolGrade uses Claude; Kimi Code is a direct competitor) plus the same Chinese-company data-residency treatment as DeepSeek V4. Pricing $0.60/M input (~25x cheaper than Opus 4.7). datePublished/dateModified 2026-06-05.
- "Best Free AI Tools for Students 2026" blog post ✅ (June 4, 2026) — Guide, AIToolGrade Team. Organized by job (studying/research/writing/coding/visual/notes) rather than ranking, with an honest free-tier rule stating each tool's exact limits upfront. Covers NotebookLM, Perplexity, ChatGPT, Grammarly, GitHub Copilot, Leonardo AI (not yet reviewed), Notion AI. Includes the "$0 with a .edu email" student stack table and a non-preachy academic-integrity note. datePublished/dateModified 2026-06-04.
- NotebookLM review ✅ (June 3, 2026) — Productivity, 8.7, AIToolGrade Team. Google's source-grounded research assistant (answers only from uploaded sources, no open-web hallucination). Audio Overviews given prominent coverage as the most-loved community feature; carries the NotebookLM vs Perplexity vs ChatGPT table and the explicit "use both" (NotebookLM + Perplexity) recommendation. Free tier scored 10/10 on value. datePublished/dateModified 2026-06-03.
- HeyGen review ✅ (June 3, 2026) — AI Video, 8.1, AIToolGrade Team. Realism leader (Avatar IV), photo-to-avatar, 175+ language translation, used by 40,000+ businesses. Carries the HeyGen vs Synthesia comparison table and an honest treatment of the credit-opacity issue (the #1 community complaint, partially addressed by the Feb 2026 upfront-estimate feature). datePublished/dateModified 2026-06-02.
- "Claude Code vs Cursor vs GitHub Copilot 2026" blog post ✅ (June 2, 2026) — Comparison, AIToolGrade Team. Leads with the 46% / 19% / 9% developer love-rating stat. Three-scenario head-to-head, full comparison table, team-pricing reality check ($190 / $400 / $1,250 for 10 devs), and a "use two tools" (Cursor + Claude Code) conclusion. Carries the COI yellow box near the top + editorial disclosure at the bottom (AIToolGrade uses Claude Code; scored conservatively at 8.0).
- Claude Code review ✅ (June 1, 2026) — AI Coding, 8.0, Anthropic's coding agent (1M context, Opus 4.7 87.6% SWE-bench, Agent Teams). Carries a prominent conflict-of-interest disclosure: AIToolGrade is built and maintained with Claude Code — the most significant COI on the site, placed immediately after the methodology callout, before the score. Score deliberately conservative (community evidence supports 8.5–9.0).
- DeepSeek V4 review ✅ (May 31, 2026) — AI Coding, 8.1, open-weight cost-disruptor
- Perplexity Computer review ✅ (May 31, 2026) — Productivity, 7.4, multi-agent / Cowork competitor
- "ChatGPT Pro $100 vs $200" blog post ✅ (May 2026)
- Thin review sweep — writesonic, windsurf, zapier, synthesia, n8n, github-copilot all 2,000+ words ✅ (May 29, 2026)
- "Best AI Coding Agents 2026" blog post ✅ (May 28, 2026)
- Google Antigravity 2.0 review ✅ (May 28, 2026)
- Lovable review ✅ (May 26, 2026)
- Best AI App Builders comparison post (Lovable vs Bolt vs Replit) ✅ (May 26, 2026)
- Cursor pricing blog post ✅
- ChatGPT Go vs Plus blog post ✅
- ChatGPT, Cursor, Grammarly, Perplexity, Jasper, Notion AI pricing all updated ✅

## Search Console Optimization

### June 28, 2026 — Claude Code review frontier refresh (Opus 4.8) + C2 sweep COMPLETE
Refreshed `review/claude-code.html` to the current flagship (commit 35a95bd, deployed, live HTTP 200),
the 10th and final page of the C2 coding-cluster frontier sweep. Verified at source (claude-api
reference): **Opus 4.8 = Claude Code's current flagship, 88.6% SWE-bench Verified, $5/$25, 1M context**.
Three E-E-A-T moves: (1) **accuracy/freshness** — the review of Anthropic's own coding agent no longer
cites a year-old model (Opus 4.7 87.6% → 4.8 88.6% across meta, verdict, pros, features, pricing,
benchmark table, sidebar, COI), and the dated "1M context GA with Opus 4.6" milestone is reframed as a
standard current feature; dateModified + sitemap lastmod 2026-06-24. (2) **Reviews-system integrity —
score discipline** — ran the documented score checkpoint and **held the score at 8.0** because only the
underlying model improved at the same price (the product experience is unchanged); the model getting
better on paper did NOT inflate the tool score, which is exactly the non-promotional posture the Reviews
system rewards. (3) **site-consistency** — card-synced the canonical 88.6%/Opus 4.8 across category/coding,
reviews, and review/grok-build (commit f076a75; also corrected Codex/GPT-5.5 88.7→~82.6 there to match the
sibling blog), removing the last cross-surface frontier drift. **The entire C2 / coding-cluster
frontier-baseline sweep is now CLOSED** (10/10 pages: 1d7a58b + 35a95bd + f076a75).
**Site-wide consistency audit fully closed:** C1 (FAQ-schema copy) clean, C2 (frontier baseline) DONE,
C3 (Windsurf→Devin Desktop) DONE, C4 (score-ghost sync) DONE, homepage Cursor 9.5→8.8 stray DONE. Only
remaining flagged item is the *separate, non-coding* ChatGPT/Perplexity GPT-4o product-model refresh
(re-verify against OpenAI before editing — fast-drift fact).

### June 28, 2026 — C2 frontier-baseline refresh (9 pages → Opus 4.8 / GPT-5.5 / Gemini 3.1 Pro)
Freshness + accuracy pass across the AI-coding/model cluster (commit 1d7a58b, deployed, live HTTP 200).
Stale frontier model names + benchmark numbers in copy were brought to verified June-2026 figures —
**Opus 4.8 = 88.6% SWE-bench Verified ($5/$25, 1M ctx), GPT-5.5 = ~82.6% (wins Terminal-Bench 2.1),
Gemini 3.1 Pro = 80.6%** — so the cluster no longer cites a year-old frontier (Opus 4.6/4.7, GPT-5.4,
GPT-4o, Gemini 1.5 Pro). **No AIToolGrade review scores changed** (copy/data update only; all
ratingValues intact). Three E-E-A-T moves: (1) **accuracy/Helpful-Content** — the headline benchmark
shifts (Claude Code 80.8%/87.6% → 88.6%; GPT-5.5's stale 88.7% → ~82.6%, which correctly flips the
grok-build SWE-bench winner to Opus 4.8) and the chatgpt-vs-claude "closer than ever" claim was
recalibrated to an honest **use-case split** (Opus 4.8 leads SWE-bench Verified, GPT-5.5 wins
Terminal-Bench 2.1), keeping no-universal-winner discipline; (2) **internal-consistency** — the Opus
input price dropping $15→$5 collapsed the open-weight cost story, so Kimi/MiniMax multiples were
recomputed (25x/12x → ~8x) and synced to their reviews.html + category/coding.html cards, removing
cross-surface drift; (3) **freshness signals** — dateModified + visible "June 2026" + sitemap lastmod
2026-06-24 on all edited pages. Pages: chatgpt-vs-claude-vs-perplexity, grok-build-vs-codex,
best-ai-coding-agents-2026, claude-code-vs-cursor-vs-github-copilot, kimi-code, minimax-m3,
claude-cowork, opencode, bolt (model menu made version-agnostic — source verification was declined).
**review/claude-code.html deferred** (10th page; needs a score checkpoint, its own sub-pass).

### June 28, 2026 — Consistency audit fixes deployed (C4 score-sync + C3 Windsurf/Devin Desktop)
Mechanical fix pass off the site-wide consistency audit (display-sync only — NO re-scores, NO
review/blog count changes; canonical review-page ratingValues untouched). Committed a6f2978, pushed,
SSH force-pulled to Hostinger; live HTTP 200 verified on category/image.html, review/github-copilot.html,
compare.html, reviews.html.
- **C4 — score-ghost sync (6 tools → canonical):** Copy.ai **7.3** (was 8.4 on reviews/compare/
  category-writing + 8.7 on the homepage hero bar/featured card/compare table), Writesonic **8.0**
  (was 8.1), Midjourney **7.8** (was 9.3), Zapier **8.1** (was 8.2), n8n **8.3** (was 8.7, and 8.2 in
  one spot), Synthesia **8.0** (was 8.3). Surfaces synced: index.html (hero score-bars incl. width%,
  featured card, comparison table), compare.html, reviews.html, the four category pages, **plus two
  blog listicles the audit's surface list missed** — best-free-ai-tools-2026 (Copy.ai/n8n/Zapier/
  Synthesia badges) and best-ai-tools-for-seo-2026 (n8n). Score bars/widths updated to match numbers.
  Site-wide OLD-score re-grep came back **clean** (zero stray instances; the lone `9.1→8.2`/`8.3→8.0`
  hits are harmless changelog comments on the canonical review pages). CLAUDE.md File Structure tree
  was already correct (not touched).
- **C4 de-crowning (Midjourney, the big drop 9.3→7.8):** on category/image.html and reviews.html
  Midjourney was top-listed and crowned ("the best AI image generator… leads every benchmark" /
  "remains the benchmark"). Reordered **below** Adobe Firefly (8.7) and Leonardo AI (8.7) on both
  surfaces and stripped the unsupported crown — without crowning a replacement (Firefly/Leonardo
  language softened from "clear choice / most generous / strongest" to neutral). Lighter de-crowns:
  Copy.ai "the best free AI writing tool" → "a beginner-friendly AI writer…" (writing.html); Synthesia
  "The best AI avatar video platform" → "A leading…" (video.html). Automation needed no reorder
  (n8n 8.3 still > Zapier 8.1; intro crowns by use-case, not score).
- **C3 — stale Windsurf/Cascade refs updated for the June 2, 2026 Devin Desktop rebrand** (11 hits /
  7 files): the **ownership error fixed** (best-ai-coding-agents-2026 said "Google bought Windsurf…
  now has Google's resources" → corrected to Cognition's ~$250M product acquisition; Google only
  poached the team); Cascade reframed as **being retired (~July 1)** with Agent Command Center/ACP/
  Devin Local where it was presented as the current differentiator; stale pricing/domain fixed
  (windsurf.com/$15 + codeium.com → devin.ai, Free/$20/$200) in cursor-pricing-2026, best-free-ai-tools-2026
  (also Windsurf score 9.1→8.2 there), review/cursor; review/github-copilot comparison table (header
  "Windsurf (Devin Desktop)", "Cascade sessions/day"→"agent sessions/day", "Cascade (strong)"→"Devin
  Local (strong)") + two prose lines; review/google-antigravity ("Windsurf's Cascade"→"Windsurf, now
  Devin Desktop"); review/claude-code link text dropped the stale "Flow State" tagline. Historical
  "Windsurf" kept legible for search throughout. Left as-is (audit-confirmed fine): review/windsurf.html,
  the cursor-vs-windsurf comparison, the 3 already-synced cards, and generic post-title/nav mentions.
- **Still OPEN (separate deliberate pass): C2 frontier-baseline sweep** — ~10 pages still anchor on a
  stale frontier (Opus 4.7/4.6, GPT-5.4) incl. review/claude-code.html, kimi-code, minimax-m3,
  claude-cowork, opencode, bolt + the coding comparison blogs + chatgpt-vs-claude-vs-perplexity.
  Folds into the existing "coding-cluster frontier-baseline sweep" OPEN item. NOT touched this pass.
- Prohibited-language + superlative scan clean across all 15 edited files; all JSON-LD blocks valid.

### June 28, 2026 — New analysis post (GitHub Copilot Token Billing 2026)
New URL `blog/github-copilot-token-billing-2026.html` (sitemap lastmod 2026-06-24, weekly/0.7).
Target KW "github copilot pricing 2026"; secondary "github copilot token billing", "github copilot
ai credits", "github copilot alternatives 2026". **Timely-wave play:** the June 1, 2026 metering
change is generating fresh high-intent search ("did Copilot raise prices", "why did my Copilot bill
jump", "Copilot alternatives") — this catches it while the topic is hot. **AEO posture:** built
answer-first (a "short answer" box up top: June 1 / base prices unchanged / the meter is the
difference) and carries a **FAQPage schema** with 6 buyer questions mirrored by a visible FAQ section —
the format Google's AI Overviews and featured snippets pull from. **Helpful-Content / Reviews-system
edge:** the differentiating take is the honest, research-framed one the rage-posts lack — base prices
did NOT change (the meter did), the extreme bill figures are attributed AND qualified (not the norm),
GitHub's mitigations are noted, and "alternatives" is reframed as "pick your metering model" rather
than "flee to an unlimited plan" (none exists). **Topical-cluster play for AI Coding:** internal-links
the coding cluster as alternatives — Cursor (8.8), OpenCode + aider (open-source BYOK), Claude Code
(metered Max tiers) — plus the cursor-pricing-2026 post, cursor-vs-windsurf comparison, best-ai-coding
-agents-2026, and the AI Coding category, with a reciprocal link added back from cursor-pricing-2026.
COI disclosed (site built with Claude Code; and honestly, Claude Code is token-metered too — not sold
as an unlimited escape). No review-count change (blog post).

### June 24, 2026 — Windsurf → Devin Desktop review refresh + card-copy sync
Existing URL `review/windsurf.html` refreshed in place (sitemap lastmod 2026-06-24, monthly/0.8;
no new URL — the slug holds the "windsurf review" search value). Three SEO/E-E-A-T moves: (1)
**freshness + accuracy on a high-intent rebrand** — title/H1 now "Windsurf (Now Devin Desktop)
Review 2026," with the rebrand stated up top and throughout while keeping the historical "Windsurf"
string legible for searchers still using the old name. This captures both the legacy "windsurf
review" query and the new "devin desktop review" query in one canonical page rather than ceding the
rebrand to fresher competitors. (2) **Helpful-Content / Reviews-system posture** — current Devin
Desktop pricing (Free/Pro $20/Max $200/Teams $80+$40, quota-based) verified at devin.ai/pricing;
new Agent Command Center/ACP section and a Cascade end-of-life (July 1) section give the recalibrated,
non-promotional analysis the listicles don't carry; verdict reframed to "a product in transition."
(3) **Site-consistency** — card-copy synced across category/coding.html + compare.html + reviews.html
(stale "Cascade / windsurf.com" → "Windsurf (Devin Desktop) / devin.ai/desktop"), removing the
cross-surface drift a careful reader or crawler would catch (scores already 8.2). COI box added
(competes with Claude Code, can run Claude Agent via ACP). Score held at 8.2 (no drift to sync).
Prohibited-language + superlative scan clean. Remaining (Content Queue OPEN): broader AI-Coding
sweep for other stray "Windsurf/Cascade" references beyond the three cards (cursor-pricing-2026,
best-ai-coding-agents-2026, nav.js label) + the coding-cluster frontier-baseline sweep.

### June 24, 2026 — cursor-vs-windsurf comparison re-eval (rebrand + pricing + score reconcile)
Existing URL `blog/cursor-vs-windsurf-vs-github-copilot.html` refreshed in place (sitemap lastmod
2026-06-24, monthly/0.7; no new URL — the slug holds the "cursor vs windsurf" search value).
Three SEO/E-E-A-T moves: (1) **freshness + accuracy on a high-intent rebrand** — the post now states
the **Windsurf → Devin Desktop** change (Cognition, June 2, 2026) up top and throughout while keeping
the historical "Windsurf" string legible for searchers still using the old name; title/meta updated to
"Cursor vs Windsurf (Now Devin Desktop) vs GitHub Copilot 2026." This captures both the legacy query
and the new-name query in one canonical page rather than ceding the rebrand to fresher competitors.
(2) **Helpful-Content posture** — current June 2026 pricing folded in (Cursor Teams Standard/Premium
seat restructure, Copilot usage-based flex billing + $100 Max with the developer backlash attributed
neutrally, Devin Desktop Free/Pro/Max), and the verdict re-eval routes by use case with **no single
universal winner** and no stale crown — the kind of recalibrated, non-promotional analysis the
listicles don't carry. (3) **Reviews-system / site-consistency** — score reconcile to canonical review
pages (GitHub Copilot **8.9**, Windsurf **8.2**) synced across the comparison + category/coding.html +
compare.html + reviews.html, removing the cross-surface drift a careful reader (or crawler) would catch.
Prohibited-language + superlative scan clean. Two follow-ups logged (Content Queue OPEN):
review/windsurf.html name-level refresh for the rebrand + a coding-cluster stale-"Windsurf" sweep, and
a coding-cluster frontier-baseline sweep.

### June 24, 2026 — DeepSeek V4 review refresh (permanent pricing + frontier recalibration)
Existing URL `review/deepseek-v4.html` refreshed in place (sitemap lastmod 2026-06-24, monthly/0.8;
no new URL, no cannibalization). Target keyword unchanged. Two SEO/E-E-A-T moves: (1) **freshness +
accuracy** — title/H1 retargeted from the now-overclaiming "Frontier Coding Benchmarks at 1/30th the
Cost" to "The Open-Weight Cost Leader for AI Coding," which matches the honest current position and
the open-weight/cost-leader query intent; pricing restated as the **permanent standing rate** (not a
promo) and the cost comparison moved to an output-token basis (~28x vs Opus 4.8) since the input-token
edge collapsed when Opus 4.8 dropped to $5/M. (2) **Reviews-system / Helpful-Content posture** — the
"matches the frontier" framing was replaced with the defensible "top open-weight result, but Opus 4.8
(~88.6%) and Fable 5 (~95.0%) lead" — the kind of non-promotional, recalibrated analysis the listicles
don't carry, and the differentiation that earns trust. Topical-cluster play: added reciprocal-style
internal links to the OpenCode review (open-weight CLI peer) and the AI Coding category page,
strengthening PageRank flow across the open-weight coding cluster. COI box kept + updated (Opus 4.7 →
4.8). Score held at 8.1 (no drift to sync across listicles/category/compare). Prohibited-language +
superlative scan clean (incl. "unmatched").

### June 23, 2026 — Homepage hero-stat reconcile (display copy)
`index.html` hero stat "Tools researched" was frozen at **19** while the real review count is now
**37** — it undersold the site to every visitor and every crawler hitting the homepage. Fixed 19 → 37
(deliberate copy correction, not silent drift). Tied to the canonical **Category Review Counts**
(4 Writing + 15 Coding + 3 Image + 3 Automation + 5 Video + 7 Productivity = 37); hardcoded rather
than scripted (static vanilla page, hand-maintained like the cat-counts — a correct fixed number beats
a fragile DOM-sum). Surrounding hero copy untouched. **Audit of all static/decorative counts on the
homepage + key landing pages (reviews, about, how-we-review, resources, compare, blog index, contribute):**
the hero "19" was the ONLY stale one. "Categories covered: 6" is correct; the six homepage `cat-count`
values (4/15/3/3/5/7) are canonical and already correct; blog index's "10 Tools" is a legitimate post
title ("Best Free AI Tools in 2026 — 10 Tools Actually Worth Using"), not a site stat. NO canonical
review-count or score change (display only). Prohibited-language + superlative scan clean; Organization
schema still valid. Committed 9884522, pushed, SSH force-pulled; live HTTP 200 confirmed (homepage shows 37).

### June 23, 2026 — New review (aider, AI Coding, 7.8)
New URL `review/aider.html` (sitemap lastmod 2026-06-23, monthly/0.8). Target KW "aider review";
secondary "aider ai coding", "aider vs opencode", "aider pricing". Topical-cluster play for the
AI Coding category: aider pairs directly with the OpenCode review (the open-source CLI coding-agent
cluster) and interlinks Claude Code, the AI Coding category page, and the best-ai-coding-agents-2026
post — with a **reciprocal link added back from the OpenCode review** (strengthens internal PageRank
flow across both reviews and the category). E-E-A-T / Reviews-system posture held: the **momentum
caveat is foregrounded, not buried** — a dedicated "The Momentum Question" section states the slowed
development (last repo push May 22, 2026) and stale model guidance as factual, attributed signals,
and the 7.8 is scored INDEPENDENT of GitHub stars and benchmark leaderboards (third-party signals,
not proof). COI disclosed (open-source competitor to Claude Code, which builds this site). The honest
"still excellent, now being outpaced" framing is the differentiation the listicles don't carry — the
kind of original, non-promotional analysis the Helpful Content + Reviews systems reward. Pricing
stated accurately (FREE / open-source, no paid tiers, BYOK) — corrects the false "Pro/Business plans"
that one aggregator template-errors into the SERP.

### June 21, 2026 — New comparison post (Grok Imagine Video vs Runway vs Sora 2026)
New URL `blog/grok-imagine-video-vs-runway-vs-sora-2026.html` (sitemap lastmod 2026-06-21,
weekly/0.7). Target KW "grok imagine video vs runway"; secondary "grok vs runway vs sora",
"best ai video generator 2026". Timely hook: ranks for post-Sora-exit AI-video comparison
queries while Sora's discontinuation is fresh. Topical-cluster play for the AI Video category —
interlinks the Grok (7.5) and Runway (8.9) reviews plus the category page, with a reciprocal link
back from the Grok review (strengthens internal PageRank flow into both review pages and the new
post). De-crowning + safety discipline carried in: no universal winner (use-case routing), and
Grok's documented moderation record is in the verdict and a head-to-head trust row, not a footnote
— consistent with the Reviews-system E-E-A-T posture (honest, attributed, non-promotional) that the
Grok review established. Leaderboards framed as a contested third-party signal, not proof.

### June 21, 2026 — Safety-section update (Grok Imagine Video 1.5)
review/grok-imagine-video.html — content correction to the live page (same URL/slug; dateModified
stays 2026-06-21). Tightened "The safety record" section with fuller, current, better-sourced facts,
same handling rules (factual, attributed by name, ZERO operational/bypass detail, no lurid language).
Reframed from a contained Dec-2025/Jan-2026 incident to a **documented ongoing pattern**: NBC News
(April 2026, misuse continued as users evaded safeguards), WIRED investigation (June 2026, Grok still
hosting non-consensual deepfakes), and a California federal class action (March 2026, alleges
manipulation targeting images of apparent minors). Added one-sentence origin context (launched with a
permissive "Spicy Mode" — built permissive, not simply failed). For balance, stated xAI's remediation
(paid-only image generation Jan 9, anti-editing measures Jan 14, reports suspected CSAM to NCMEC,
monitoring/prompt filters) AND paired it with the inadequacy finding (Canada's privacy commissioner:
failed to implement appropriate safeguards from the outset, unconvinced of effectiveness; NBC/WIRED
failures postdate the fixes). Noted active regulatory scrutiny (EU Digital Services Act, UK Ofcom) +
the class action, framed as ongoing/unsettled. **NO re-score** — Trust &amp; Maturity stays 4.0,
composite stays 7.5 (the fuller picture supports the existing low score). Prohibited-language +
superlative scan clean; Review + Article + BreadcrumbList schema re-validated. Committed c90d256,
pushed, SSH-deployed; live HTTP 200 confirmed with all new sourced facts present and 7.5/Trust-40%
unchanged. Perplexity editorial check: still pending user's manual run (now with the stronger,
multi-source safety framing to confirm).

### June 21, 2026 — New review (Grok Imagine Video 1.5)
review/grok-imagine-video.html — AI Video, **7.5**, AIToolGrade Team; datePublished/dateModified 2026-06-21.
xAI's image-to-video model (Aurora engine, native synced audio, up to 15s at 480p/720p, image-to-video
only — NOT text-to-video). Target KW "grok imagine video review" (secondary: "grok imagine video 1.5",
"grok imagine video pricing"). **The documented content-moderation failure was foregrounded** — handled
as a dedicated, sober "The safety record" section AND scored: the rubric's Trust &amp; Maturity dimension
was set to 4.0 to reflect the late-Dec-2025/early-Jan-2026 reporting (e.g. TechTimes) that the Grok Imagine
image feature was misused at scale to generate non-consensual sexualized content, including content appearing
to depict minors. Attributed, zero operational detail, no lurid language. Rubric (equal-weight mean):
Output 8.5 / Ease 8.5 / Value 9.0 / Features &amp; Integrations 7.5 / Trust &amp; Maturity 4.0 → **7.5**,
matching the ~7.5 provisional (NOT the brief's pre-safety 8.5–9.0 estimate). Scored INDEPENDENT of the #1
Image-to-Video Arena ranking (framed as a third-party signal, not a rubric input). Verdict foregrounds the
safety caveat so the composite doesn't read as an endorsement. No COI box (xAI's video model is not a Claude
substitute). Pricing: free web (~5/day) / SuperGrok $30/mo / API $0.08/sec 480p, $0.14/sec 720p (~86% below
Sora 2 Pro), audio included — qualified as a June 2026 snapshot (verify docs.x.ai / grok.com). Added: nav.js
AI Video entry, category/video.html card + count 4→5 (also fixed a pre-existing prohibited word "unmatched"
in that page's Runway card → "strong"), reviews.html card, homepage AI Video cat-count 4→5, sitemap URL
lastmod 2026-06-21. NOT added to compare.html (consistent with the recent-review curated-subset convention).
Review + Article + BreadcrumbList schema all valid; 8 TOC anchors resolve; prohibited-language + superlative
scan clean; no hands-on claims. Committed 0625b08, pushed, SSH-deployed; live HTTP 200 confirmed (7.5,
safety-record section, Trust bar, category count all present). Perplexity editorial check: pending user's
manual run (safety-record framing is the priority to confirm — factual, attributed, no sensationalism).

### June 19, 2026 — Bolt score-drift reconcile (best-ai-app-builders-2026)
blog/best-ai-app-builders-2026.html — display-drift fix, NOT a re-score. The listicle showed Bolt at a
stale **8.6** with a "highest of the three" claim; review/bolt.html (canonical) is **8.3** — the value used
everywhere else, incl. the v0-vs-Lovable-vs-Bolt comparison and all other surfaces. Corrected Bolt 8.6 → 8.3.
At 8.3 Bolt ties Replit (8.3) above Lovable (8.1), so the "highest of the three" framing no longer held —
reframed to "level with Replit at the top," acknowledging the tie from opposite strengths (Bolt speed/control,
Replit production-capability) rather than crowning a single winner (same playbook as the cursor-vs-windsurf
de-crowning). Site-wide grep confirmed this was the ONLY stray Bolt 8.6 (the 8.6 in minimax-m3/grammarly/
kimi-code are unrelated benchmark/stat numbers, not Bolt scores). No other surface needed syncing; no
review-count change. dateModified + sitemap lastmod → 2026-06-19. Prohibited-language + superlative scan clean;
Article + BreadcrumbList schema re-validated. Committed 26957c2, pushed, SSH-deployed; live HTTP 200 confirmed
(8.6 gone, reframe live). Closes the Bolt-discrepancy flag raised during the June 19 Notion AI review re-score.

### June 19, 2026 — Review refresh + re-score (Notion AI)
review/notion-ai.html — refreshed in place (same URL/slug), AIToolGrade Team; dateModified 2026-06-19.
Pricing-model correction to match the same-day pricing-blog refresh: standalone $10 add-on retired
for new users; full Notion AI now Business ($20/seat annual, $24 monthly) + Enterprise only; Free/Plus
= limited AI trial (corrected the stale "Plus includes AI" claim); Plus $12/$16 → $10/$12; Custom Agents
credit detail (Feb 24 launch, May 4 paid billing, $10/1,000 pooled monthly, only agent runs burn credits);
added link to blog/notion-ai-pricing-2026.html; schema offer 12→20. **Re-score 8.6 → 8.4** (user-gated
checkpoint): rubric moved Value 8.0 → 7.5 only (capabilities unchanged) for the loss of the cheap AI-only
path; −0.2 crossed the 0.2 threshold → paused for approval → user chose 8.4. Synced across review
verdict/sidebar/schema + Value bar, reviews.html, category/productivity.html, compare.html, and two
best-free-AI blog score citations. No review-count change. Prohibited-language + superlative scan clean;
schema re-validated. Committed 6aa73ea, pushed, SSH-deployed, live HTTP 200 confirmed. GSC note: this page
was on the June 19 watch list (was 66.5 → 36.2 after the May 24 rewrite) — the refresh keeps pricing
accurate for that tracking. Flag: Bolt shows 8.6 in best-ai-app-builders-2026 vs 8.3 elsewhere (reconcile later).

### June 19, 2026 — Post refresh (Notion AI Pricing 2026)
blog/notion-ai-pricing-2026.html — refreshed in place (same URL/slug/KW "notion ai pricing 2026"), AIToolGrade Team.
Pricing-model correction refresh, not a rewrite. Brought current on the post-add-on reality: the standalone
$10/user/mo Notion AI add-on is retired for new users (existing subscribers grandfathered); full Notion AI is
now bundled into Business ($20/seat annual, $24 monthly) + Enterprise only; Free/Plus carry a limited AI trial
only (the old post wrongly implied Plus included usable AI). Stale monthly prices corrected (Plus $16→$12,
Business $25→$24; Plus annual $12→$10). NEW dedicated section on the Custom Agents credit system: feature
launched Feb 24 2026, paid Notion Credits billing began May 4 2026 ($10/1,000, pooled monthly, no rollover,
Business/Enterprise only; only Custom Agent runs burn credits — routine writing/Notion Agent/AI search don't).
Reader angle reframed — cheap AI-only path gone; standalone ChatGPT/Claude/Perplexity (~$20/mo) noted as the
cheaper AI-only route. Verified at notion.com/pricing. dateModified + sitemap lastmod 2026-06-18 (weekly/0.7);
byline "Last verified June 2026." Article + BreadcrumbList schema re-validated; all TOC anchors resolve.
Prohibited-language + superlative scan clean; no hands-on claims. NO nav.js / compare.html / review-count change.
Committed fa25e55, pushed, SSH-deployed; live HTTP 200 confirmed with refreshed content present. Follow-up:
review/notion-ai.html pricing is now stale (deliberately not refreshed this pass — see Content Queue OPEN).
Perplexity editorial check pending manual run (final gate).

### June 16, 2026 — New comparison post (Perplexity Max vs Pro)
blog/perplexity-max-vs-pro-2026.html — AIToolGrade Team, ~1,950 words.
Target KW: "perplexity max pricing" (secondary: "perplexity max vs pro", "is perplexity max worth it").
Decision-shaped comparison answering "is $200/mo worth it?" honestly — the whole post steers most
readers to Pro ($20) and treats Max ($200) as a specialist 10x upgrade justified only by named
workflows (unlimited Labs, Model Council, Perplexity Computer, unlimited advanced models). Pricing
ladder table (Free/Pro/Max + Education/Enterprise rows), Pro→Max delta section, "pick your tier"
decision table, neutral competitive section (ChatGPT Pro $200 / Claude Max $100 — no pro-Claude bias),
verdict. Pricing/quotas/model availability qualified as a June 2026 snapshot. Internal links to
review/perplexity.html + the chatgpt-vs-claude-vs-perplexity and two ChatGPT pricing posts (cross-cluster).
Card added to blog/index.html (top). Article + BreadcrumbList schema; datePublished/dateModified 2026-06-16;
sitemap weekly/0.7, lastmod 2026-06-16. Prohibited-language + superlative scan clean; no hands-on claims.
NO nav.js / compare.html / review-count change (blog post). Live HTTP 200 confirmed. Editorial check:
independent adversarial agent returned PASS; 3 tightening fixes applied (snapshot disclaimer widened to
quotas + model availability; softened one value word). Manual Perplexity run pending. Note: review/perplexity.html
pricing was already current (Max $200 + Enterprise Max $325) — no stale-pricing refresh/flag was needed.

### June 16, 2026 — Cursor review refresh + re-score (page dateModified set 2026-06-12)
review/cursor.html — refreshed in place (same URL/slug), AIToolGrade Team. On-page dateModified/sitemap
lastmod set to 2026-06-12 to sit with the cursor-pricing refresh batch.
- **Re-score 9.4 → 8.8.** Re-ran the 5-dimension rubric on Cursor 3 + usage-based pricing:
  Output 9.3 / Ease 9.0 / Value 7.5 / Features 9.5 / Support 8.5 → mean 8.8. Driver: **Value
  corrected 9.2 → 7.5** for the usage-based credit reality (pool drains on frontier models,
  overage at API rates, lingering 2025 backlash). Old 9.4 headline was already above its own
  on-page bars (avg 9.16). Synced headline + schema ratingValue + 5 bars + reviews.html +
  compare.html + category/coding.html (intro de-claimed "leads the category").
- **Content refresh:** reframed to the agent-first **Cursor 3** rebuild (Composer 2.5, multi-repo,
  parallel local+cloud agents, integrated browser, plugin marketplace, commit-to-merged-PR,
  multi-surface agent launch, JetBrains, Bugbot — spot-checked at cursor.com). Removed the
  "Hands-on tested" badge (research framing); scoped superlatives ("Best in Class"/"most capable"/
  "most impressive"/"genuine leap forward"). Pricing aligned to the refreshed blog: Business $40 /
  Premium ~$120 (renamed from Teams Standard/Premium — note cursor.com still labels the $40 tier
  "Teams"), added the ~$20 Pro credit pool + Pro+ ~3x / Ultra ~20x framing, replaced the dated
  GPT-4o example with Opus 4.8 / GPT-5.5 / Gemini 3.1 Pro, and added a contextual link to
  blog/cursor-pricing-2026.html. Fixed the local font-CSS path back to the standard Google Fonts link.
- **cursor-vs-windsurf-vs-github-copilot.html:** updated Cursor's table number to 8.8 and
  **neutralized the "winner" framing** (no new winner crowned) — reframed to "score closely, choose
  by use case" with links to the three reviews. Also fixed that post's own "Hands-on tested" badge.
  dateModified/sitemap lastmod → 2026-06-12.
- **Follow-up queued (NOT done this pass):** deliberate re-eval of the cursor-vs-windsurf comparison
  verdict, which must re-verify Windsurf (9.1) and GitHub Copilot (8.9 in CLAUDE.md / displayed 8.8 on
  category page — reconcile) are still current before flipping the comparison's verdict. See Content Queue.
- Prohibited-language + superlative scan clean across all 6 edited files; schema re-validated;
  live HTTP 200 confirmed on both pages. No review-count change (existing pages).

### June 12, 2026 — New comparison post (v0 vs Lovable vs Bolt)
blog/v0-vs-lovable-vs-bolt-2026.html — AIToolGrade Team, ~2,175 words.
Target KW: "v0 vs lovable" (secondary: "v0 vs bolt vs lovable", "best ai app builder 2026", "lovable vs bolt").
Three-way AI app builder comparison built from on-site review scores (v0 8.4 / Bolt 8.3 / Lovable 8.1)
to stay consistent with the reviews. Angle: no universal winner — a use-case mapping (frontend dev → v0,
non-technical founder → Lovable, full-stack flexibility / hackathon → Bolt). Leads scoped per-dimension
("best UI quality of the three", never "best builder"); ARR/traction figures attributed as reported
(Lovable ~$20M ARR ~2 mo, Bolt ~$40M ARR ~5–6 mo); pricing qualified as a June 2026 snapshot.
At-a-glance scorecard, decision matrix, shared-limitations section. In-post links to all three reviews +
best-ai-app-builders-2026; reciprocal contextual links added UP from review/v0, review/bolt, review/lovable.
Card added to blog/index.html (top). Article + BreadcrumbList schema. Sitemap weekly/0.7, lastmod 2026-06-12.
Prohibited-language + superlative scan clean; no hands-on claims. NO nav.js / compare.html / review-count
change. Live HTTP 200 confirmed. Editorial check: independent adversarial agent run at build returned PASS
(no required fixes; two optional micro-edits applied). Completes the HIGH-priority items from the June 12 brief.

### June 12, 2026 — Post refresh (cursor-pricing-2026)
blog/cursor-pricing-2026.html — refreshed in place (same URL/slug), AIToolGrade Team.
Target KW unchanged: "cursor pricing 2026" (deliberately a REFRESH, not a competing URL).
Retitled keyword-forward toward the "what changed / what it costs" angle. Brought current on the
2026 six-tier pricing (Pro $20 w/ $20 credit pool, Pro+ $60 ~3x, Ultra $200 ~20x, Business $40 /
Premium ~$120, Enterprise) verified at cursor.com/pricing. Core new value: a plain-English
credit-mechanic explainer (Auto mode unlimited and pool-free; manual frontier models draw the pool;
overage at API rate in arrears) — the angle being that the plan table is only half the story.
Strengthened the June 2025 change + lingering-backlash narrative (apology/refunds/Aug Teams shift),
with "nagware" sentiment ATTRIBUTED as a representative community quote, never the site's verdict.
Added OpenCode (BYOK escape hatch) + best-ai-coding-agents-2026 interlinks. dateModified/sitemap
lastmod 2026-06-12. Prohibited-language + superlative scan clean; live HTTP 200 confirmed. No count
changes (existing post). Perplexity editorial check: independent adversarial editorial agent run at
build (manual Perplexity run pending).

### June 12, 2026 — New review published (OpenCode)
review/opencode.html — 8.4/10, AIToolGrade Team, AI Coding
Target: "opencode review" (secondary: "opencode vs claude code", "open source ai coding agent", "opencode air-gapped")
News hook: entered LogRocket's June 2026 dev-tool power rankings at #1, displacing Cursor — framed as
news/context, scored INDEPENDENT of the ranking. Model-agnostic (75+ providers), MIT-licensed free core +
BYOK, LSP diagnostics in the agent loop, viable air-gapped use (with the documented session-title caveat,
GitHub issue #16117). All adoption metrics attributed (~160K stars, ~7.5M MAU). Carries the yellow COI box
(competes with Claude Code, which builds this site, and can run on Claude models). Review + Article +
BreadcrumbList schema. compare.html intentionally skipped (curated subset). Prohibited-language grep clean;
post-publish editorial pass softened two category-wide superlatives; live HTTP 200 confirmed.
Perplexity editorial check: pending manual run (independent adversarial editorial agent run at build — clean
on COI, air-gap caveat, attributed metrics, no hands-on claims).

### June 12, 2026 — New review published (v0 by Vercel)
review/v0.html — 8.4/10, AIToolGrade Team, AI Coding
Target: "v0 review" (secondary: "v0 by vercel review", "v0 pricing", "v0 vs lovable")
News hook: the February 4, 2026 rebuild (Git, editor, sandbox runtime, GitHub import, Snowflake/AWS
database connectivity, server-side/API routes, agentic workflows) — pricing unchanged. Framed
strictly as frontend-first / not full-stack parity with Bolt/Lovable. Unverified "6M+ users" omitted.
Review + Article + BreadcrumbList schema. No COI box. compare.html intentionally skipped (curated
subset; Lovable peer also absent). Prohibited-language grep clean; live HTTP 200 confirmed.
Perplexity editorial check: pending manual run.

### June 12, 2026 — New review published
review/zoommate.html — 7.2/10, AIToolGrade Team, Productivity
Target: "zoommate review" (secondary: "zoom ai agent", "zoommate pricing", "what is zoommate")
Zoom's agentic AI add-on ($20/user/mo) that turns meeting conversations into completed work
across Salesforce/Jira/Slack. Review + Article + BreadcrumbList schema. No COI box (not a Claude
substitute). Scored conservatively for maturity (GA ~2 weeks, NA-only, unproven at scale).
compare.html intentionally skipped (agentic productivity agents were excluded from the curated subset).
Prohibited-language grep clean; live HTTP 200 confirmed. Perplexity editorial check: pending manual run.

### June 11, 2026 — New comparison post + cluster model-version correction
- Published blog/chatgpt-go-vs-plus-vs-pro-2026.html (AIToolGrade Team, 2,267 words,
  target "chatgpt go vs plus vs pro"). Reciprocal-linked to review/chatgpt.html and
  both sibling pricing posts.
- Correction pass (triggered by Perplexity editorial flag): GPT-5.5 Instant became
  the DEFAULT model across ALL tiers — incl. Go and Free — in early May 2026,
  replacing GPT-5.3. Fixed stale GPT-5.3/GPT-5.2 refs across the cluster.
  - go-vs-plus-vs-pro: table + body reframed (Go runs GPT-5.5 Instant, same base as
    Plus; real gap = features + no GPT-5.5 Pro). Removed stale o1 Pro mode.
  - go-vs-plus: base-model-gap thesis pillar removed (Free/Go/Plus share GPT-5.5
    Instant base); reframed around features + fuller Thinking access on Plus.
    Byline → June 2026.
  - pro-100-vs-200: no change needed (already accurate).
- GPT-5.5 Pro is the real model gate: Pro/Business/Enterprise/Edu only.

### June 10, 2026 — New review published
review/minimax-m3.html — 7.9/10, AIToolGrade Team, AI Coding
Target: "minimax m3 review 2026"
COI disclosure included — Claude is a direct competitor
Perplexity editorial check applied — 5 fixes: data-access framing, superlative claim, pricing clarity, open weights timing, benchmark qualifiers

### June 9, 2026 — New comparison post
blog/grok-build-vs-codex-vs-claude-code-2026.html
Target: "grok build vs codex vs claude code 2026"
Author: AIToolGrade Team — COI disclosure included
Editorial fixes applied post-Perplexity check (billing framing, benchmark caveats, Terminal-Bench sourcing, xAI pricing caveat)

### June 7, 2026 — Search Console-driven rewrites
- review/bolt.html — 252 impressions, position 11.6 → deep rewrite June 5
- review/adobe-firefly.html — 96 impressions, position 20.7 → deep rewrite June 5
Reminder: check both June 19, 2026.

### June 5, 2026 — Search Console-driven rewrites
Based on GSC data (3-month period ending June 5):
- review/bolt.html — 252 impressions, position 11.6 → deep rewrite (2,808 words)
  New title: "Bolt.new Review 2026: WebContainers, Figma Import, and the Token Problem"
  Added: Bolt Cloud V2, multi-model, Figma import, Discussion Mode, token problem section
- review/adobe-firefly.html — 96 impressions, position 20.7 → deep rewrite (2,446 words)
  New title: "Adobe Firefly Review 2026: Runway Video, FLUX.2, and the Model Marketplace Strategy"
  Added: Runway Gen-4.5 partnership, FLUX.2, model marketplace strategy, updated pricing

Both authored by AIToolGrade Team. "Hands-on tested" → "Research verified" on both. Scores corrected and synced across reviews.html, compare.html, and category pages: bolt 8.6 → 8.3, adobe-firefly 8.4 → 8.7. dateModified 2026-06-05.

Reminders set:
- June 19, 2026 — check bolt.html and adobe-firefly.html for position movement
- Also check: notion-ai (was 66.5→36.2), copyai (80), midjourney (77)

Next Search Console candidates (not yet rewritten):
- review/n8n.html — 123 impressions, position 67.2
- review/writesonic.html — 160 impressions, position 77.7

### July 20, 2026 — New review published: ElevenLabs (DONE)
- **review/elevenlabs.html — 8.3/10, AIToolGrade Team, placed in AI Video.** Built, deployed (commit dbede93),
  live HTTP 200 confirmed. Review + Article + BreadcrumbList + FAQPage schema all valid; prohibited-language
  + superlative scans clean. No COI box (not a Claude Code competitor). No affiliate link (no ElevenLabs
  program live — neutral "Official site" CTA). compare.html deliberately SKIPPED (curated-subset convention).
  Per-dimension: Voice Quality 9.5 · Features 9.0 · Ease of Use 8.5 · Integration & API 8.0 · Value 6.5.
  Score tempered to 8.3, BELOW the brief's suggested 8.5–9.0 (Value pressured by premium pricing +
  credit-system unpredictability; real capability gap = no real-time on flagship v3).
- **Byline = AIToolGrade Team** (originally assigned a persona byline; relabeled Nov 22, 2026).
- **Honest angle held:** v3 framed as GA since **March 14, 2026 (~4 months old), NOT a new launch**;
  quality-vs-latency tradeoff foregrounded (v3 not real-time → use Flash v2.5, ~75ms, per ElevenLabs docs);
  credit-system cost risk foregrounded (variable burn by model, non-rolling overages, steep tier jumps).
- **AI VOICE / AI AUDIO CATEGORY DECISION (logged, NOT yet created):** site has no Voice/TTS category.
  Placed ElevenLabs in **AI Video as the closest existing fit** (audio/voice cluster already lives there:
  Descript, Synthesia, HeyGen); incremented AI Video 5→6. **Flagged as warranted:** a dedicated "AI Voice /
  AI Audio" category — ElevenLabs is the FIRST voice-native entry, **Descript is adjacent**, and **WhisperX**
  (from the earlier verified list) could seed the cluster. Left for Rich's call — not created unilaterally.
- **Perplexity editorial gate: PASSED.** No factual errors; central quality-vs-latency framing confirmed
  credible; not overselling as a new launch; pricing current; claims attributed. **One open nit DEFERRED:**
  the "competitors narrowing the gap" claim is editorial synthesis — attribute or soften it the next time the
  page is touched.
- **Remaining brief items:** social posts NOT drafted (pending — @aitoolgrade only now; creator/voice
  angle); AI Voice/Audio category creation pending Rich's decision.

### June 3, 2026 — New reviews published
- review/heygen.html — 8.1/10, AIToolGrade Team, AI Video
- review/notebooklm.html — 8.7/10, AIToolGrade Team, Productivity
- blog/claude-code-vs-cursor-vs-github-copilot-2026.html — AIToolGrade Team, Comparison

### June 2, 2026 — New comparison post
blog/claude-code-vs-cursor-vs-github-copilot-2026.html published
Target: "claude code vs cursor vs github copilot 2026"
Author: AIToolGrade Team
COI disclosure included — AIToolGrade uses Claude Code

### Last audit: May 24, 2026
Data source: Google Search Console — 3-month performance report

### Deep rewrites completed (position improvement goal)
| Page | Query | Position before | Action taken | Date |
|---|---|---|---|---|
| review/notion-ai.html | notion ai review | 66.5 | Deep rewrite — 2,594 words, Custom Agents, AI paywall controversy, Notion vs ChatGPT table | May 2026 |
| review/copyai.html | copy ai review | 80-81 | Deep rewrite — 2,076 words, Fullcast acquisition Oct 2025, GTM pivot, Trustpilot 1.9/5 | May 2026 |
| review/midjourney.html | midjourney review | 77.2 | Deep rewrite — 2,051 words, V8 Alpha March 2026, Trustpilot 1.5/5, model lineup | May 2026 |

### CTR optimizations completed (click improvement goal — already ranking)
| Page | Query | Position | Action taken | Date |
|---|---|---|---|---|
| review/bolt.html | bolt design to code | 8.4 | New title with Figma-to-code angle, 70% wall section added | May 2026 |
| blog/chatgpt-vs-claude-vs-perplexity.html | chatgpt vs claude | 5.3 | New title with benchmark data, verdict up front, benchmark table added | May 2026 |

### May 29, 2026 — Thin review sweep
All 6 remaining thin reviews rewritten to 2,000+ words ahead of May 2026 Google Core Update rollout (completing ~June 4, 2026).
- Do not analyze Search Console data until after June 4
- Check all 9 rewritten reviews for position movement week of June 7

### May 30, 2026 — Jasper deep rewrite
review/jasper.html — ~1,300 words → 2,106 words
Score corrected 9.2 → 8.2
Added: Jasper IQ section, 100+ agents, Content Pipelines, "The Jasper IQ Question", comparison table
Removed: "Hands-on tested" badge → "Research verified"

### How to prioritize future rewrites
1. Export queries from Search Console sorted by impressions descending
2. Identify pages with position 15-80 and 5+ impressions — these are rewrite candidates
3. Identify pages with position 5-15 and impressions but 0 clicks — these are CTR candidates
4. Check what top-ranking competitors cover that our review does not
5. Deep rewrite target: 2,000+ words, specific sections competitors rank on, updated pricing/features

### Rewrite checklist per page
- New SEO title including year and most-searched angle
- Updated meta description with specific hook (stat, controversy, verdict)
- Add sections covering topics top-ranking competitors include
- Update pricing to current
- Update dateModified in schema
- Run prohibited language check

## Thin Reviews — Rewrite Priority (COMPLETED May 29, 2026)

All reviews now 2,000+ words. Zero thin pages remaining.

### Completed rewrites
| Review | Before | After | Date |
|---|---|---|---|
| writesonic.html | 1,554 words | 2,124 words | May 29, 2026 |
| windsurf.html | 1,681 words | 2,000+ words | May 29, 2026 |
| zapier.html | 1,683 words | 2,000+ words | May 29, 2026 |
| synthesia.html | 1,654 words | 2,067 words | May 29, 2026 |
| n8n.html | 1,720 words | 2,082 words | May 29, 2026 |
| github-copilot.html | 1,786 words | 2,000+ words | May 29, 2026 |

### Earlier deep rewrites (Search Console data — May 24, 2026)
| Review | Before | After | Date |
|---|---|---|---|
| notion-ai.html | ~1,000 words | 2,594 words | May 24, 2026 |
| copyai.html | ~700 words | 2,963 words | May 24, 2026 |
| midjourney.html | ~900 words | 2,989 words | May 24, 2026 |

### Protected list (all 2,000+ words)
writesonic, windsurf, zapier, synthesia, n8n, github-copilot,
notion-ai, copyai, midjourney, replit, lovable, descript,
claude-cowork, microsoft-agent-365, chatgpt, grammarly,
perplexity, cursor, bolt, google-antigravity, jasper

Rewrite process:
1. Web search top-ranking competitors for "[tool] review 2026"
2. Identify sections they cover that we don't
3. Update pricing, add comparison table, expand community sentiment
4. Target 2,000+ words
5. Update dateModified in schema and byline

## Google AI Optimization (Updated May 2026)
Source: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide

Traditional SEO still governs AI Overviews and AI Mode — no separate AEO/GEO strategy needed.
Google's generative AI features pull from the same core ranking systems as regular Search.

### What matters most
- **Non-commodity content**: This is the priority. Generic listicles ("7 Best AI Writing Tools")
  are commodity content — content that could be produced by a generative AI model. AIToolGrade must
  go deeper: specific observations, documented evidence, unique scoring rationale.
- **Unique POV and methodology transparency**: Key differentiators vs G2, TechRadar, PCMag.
  Research-based framing is fine but must add genuine insight beyond what competitors offer.
  Our scoring methodology and community sentiment analysis are the differentiators — lean into them.
- **Structured, human-readable content**: Headings, clear sections, well-organized prose.
  Already doing this — maintain it.
- **Images and screenshots**: Create additional AI surface area beyond web links. Already have
  pricing screenshots — expand this across more reviews.

### What to ignore (Google confirmed these don't matter for AI search)
- llms.txt files — not needed
- "Chunking" content into small pieces — not needed
- Rewriting content specifically for AI phrasing — not needed
- Seeking inauthentic mentions — actively penalized
- Structured data is NOT required for AI features (still worth keeping for rich results)

### Tension point to watch
AIToolGrade's research-based positioning conflicts with Google's preference for first-hand reviews
with unique personal experience. Mitigation: lean harder on methodology transparency, community
sentiment, and scoring specificity to differentiate from pure AI-generated summaries. Consider
adding a "What users are saying" section to reviews sourced from Reddit/community to add a layer
of real-world perspective.

## Affiliate Programs

Tracker file: ~/Desktop/ClaudeWork/aitoolgrade/affiliate-tracker.md
**Status verified at source July 6, 2026** (supersedes the older May-2026 "confirmed-active" list, which was stale — several programs since closed).

**LESSON:** affiliate is the volatile, low-control revenue layer — **verify status at source before trusting any listicle or old note.** Reviews route to whatever's currently live; when a program dies, swap a link, not a strategy.

**LIVE (link inserted):**
- **Synthesia** — direct program; link live on `review/synthesia.html` (first monetized page, July 6, 2026).

**APPLIED — awaiting approval:**
- **Otterly.AI** — otterly.ai/referral (applied)

**NOT APPROVED — official-site links only:**
- **Writesonic** — **no approved affiliate relationship.** Program itself EXISTS and is live (writesonic.com/affiliate, "Earn 20% Recurring for 12 Months" — checked Nov 22, 2026; this supersedes the May 16 tracker note calling it pulled/dead). Application status UNCONFIRMED: the July 6, 2026 note recorded it as "applied," but no submission confirmation or approval is on record — **Rich to confirm in the partner dashboard** (may simply be unapplied). Until approved, every Writesonic link on the site is an official-site label: `href="https://writesonic.com"`, "Visit Writesonic (official site)", `rel="noopener"` (NOT sponsored), note "Official site — not an affiliate link." (deployed Nov 22, 2026). `affiliate-tracker.md` still carries the stale "pulled/paused" line — update it when status is confirmed.
- **WHEN APPROVED:** insert links using the locked `rel="sponsored nofollow noopener"` + FTC disclosure pattern (identical to Synthesia).

**CLOSED / friction (verified July 6, 2026):**
- **Notion** — closed to new affiliates
- **Copy.ai** — program TERMINATED (per notice)
- **Peec AI / Profound** — no public affiliate program
- **HeyGen** — email-only (partnerships@heygen.com)
- **Jasper** — ambiguous / likely closed

**Networks (older, re-verify before relying):**
- Impact.com — applied May 19, 2026 (Adobe Firefly / Grammarly / Semrush live there if approval stands — re-verify).
- PartnerStack — rejected May 2026 (early-stage traffic); reapply window ~90 days.

**No program exists:** Cursor, GitHub Copilot, Midjourney, ChatGPT.

**Adjacent (resources.html):** Hostinger, NordVPN, Shopify, HubSpot — placeholders live, awaiting URLs. resources.html live at aitoolgrade.com/resources.html.

## Blog Posts Published

_22 blog posts deployed in `blog/` (excluding index.html) as of July 14, 2026 — verified against
`ls blog/*.html`. Descript and Lovable are **review** pages (`review/`), not blog posts — they are
tracked in the File Structure review list, not here._

| Post | Author | Date | Target Keyword |
|---|---|---|---|
| Cursor vs Windsurf vs GitHub Copilot | AIToolGrade Team | April 2026 | cursor vs windsurf |
| Best Free AI Tools 2026 | AIToolGrade Team | April 2026 | best free ai tools 2026 |
| Best AI Tools for SEO 2026 | AIToolGrade Team | April 2026 | best ai tools seo |
| ChatGPT vs Claude vs Perplexity | AIToolGrade Team | April 2026 | chatgpt vs claude vs perplexity |
| How to Automate Your Business with n8n | AIToolGrade Team | April 2026 | how to automate business n8n |
| Cursor Pricing Explained | AIToolGrade Team | May 2026 | cursor pricing 2026 |
| Notion AI Pricing 2026 | AIToolGrade Team | May 2026 | notion ai pricing 2026 |
| Best AI Agents for Non-Developers 2026 | AIToolGrade Team | May 2026 | best ai agents 2026 |
| ChatGPT Go vs Plus 2026 | AIToolGrade Team | May 2026 | chatgpt go vs plus |
| Best AI App Builders 2026: Lovable vs Bolt vs Replit | AIToolGrade Team | May 2026 | best ai app builders 2026 |
| Best AI Coding Agents 2026 | AIToolGrade Team | May 2026 | best ai coding agents 2026 |
| ChatGPT Pro $100 vs $200 | AIToolGrade Team | May 2026 | chatgpt pro $100 vs $200 |
| Claude Code vs Cursor vs GitHub Copilot 2026 | AIToolGrade Team | June 2026 | claude code vs cursor vs github copilot 2026 |
| Best Free AI Tools for Students 2026 | AIToolGrade Team | June 2026 | best free ai tools for students 2026 |
| Grok Build vs Codex vs Claude Code 2026 | AIToolGrade Team | June 2026 | grok build vs codex vs claude code 2026 |
| ChatGPT Go vs Plus vs Pro 2026 | AIToolGrade Team | June 2026 | chatgpt go vs plus vs pro |
| v0 vs Lovable vs Bolt 2026 | AIToolGrade Team | June 2026 | v0 vs lovable |
| Perplexity Max vs Pro 2026 | AIToolGrade Team | June 2026 | perplexity max pricing |
| Grok Imagine Video vs Runway vs Sora 2026 | AIToolGrade Team | June 2026 | grok imagine video vs runway |
| GitHub Copilot Token Billing 2026 | AIToolGrade Team | June 2026 | github copilot pricing 2026 |
| Claude Sonnet 5 vs Opus 4.8 vs GPT-5.5 2026 | AIToolGrade Team | July 2026 | claude sonnet 5 vs opus 4.8 |
| SpaceX's Cursor Acquisition 2026 | AIToolGrade Team | July 2026 | spacex cursor acquisition |

## Research Agent

A weekly automated research agent that runs every Sunday at 7am via launchd on Rich's Mac.
Emails a structured brief to richn33@gmail.com every Sunday morning.

> Schedule note: the weekly brief moved to Sunday 7am (was Monday 8am) — updated May/June 2026
> in both the plist (`com.aitoolgrade.research.plist`) and the research repo's CLAUDE.md.

Purpose: Tells Rich what to work on for AIToolGrade that week — new tools to review, 
pricing updates needed, blog post opportunities, and what competitors are covering.

What the brief covers:
1. New tools worth reviewing - 3-5 tools not yet on site with estimated scores
2. Pricing changes - flags if any of the 35 reviewed tools have updated pricing
3. Trending search queries - high-opportunity keywords to target with new content
4. Competitor activity - topics G2/TechRadar/PCMag are covering that we are not
5. Community sentiment - Reddit discussions about tools getting significant attention

How to act on it:
- New tool recommendation → run the Claude Code review template to build and deploy
- Pricing change flagged → update the relevant review page pricing section
- Trending query → write a new blog post targeting that keyword
- Competitor topic → add to content backlog

Location: ~/Desktop/ClaudeWork/aitoolgrade_research/
CLAUDE.md: ~/Desktop/ClaudeWork/aitoolgrade_research/CLAUDE.md
Manual trigger: python3 ~/Desktop/ClaudeWork/aitoolgrade_research/research_agent.py
Schedule: Every Sunday 7am via ~/Library/LaunchAgents/com.aitoolgrade.research.plist

### Agent tuning (Last upgraded May 25, 2026)
- max_tokens reduced to 1000 — Gmail clips emails over ~102KB, so the brief must stay compact
- Conciseness instruction updated: bullet points only, max 1 sentence per item, max 3 items per section, under 300 words total
- API key updated May 25, 2026

## Site Architecture

### Nav — single source of truth (implemented May 30, 2026)
File: nav.js (project root)
All 61 HTML pages reference nav.js — zero hardcoded nav blocks remain.
To add a new review to nav: edit nav.js only — one line, updates all pages.
To add a new category: edit nav.js only.
4,292 lines of duplicated nav HTML removed.
Note: depth detection is server-relative — test via HTTP server not file://

### Mobile nav
Hamburger menu implemented May 30, 2026 — all 61 pages.
Toggle logic embedded in nav.js (not per-file inline scripts).

### Table of Contents
Added to all 24 review pages May 30, 2026.
Numbered TOC, var(--bg2) card, mono label, accent links.
Placed after intro section, before first H2.
"What Users Are Saying" excluded from TOC.

## Site Maintenance

### What Users Are Saying sections
Added to all 24 reviews (May 2026). Sources: Reddit + G2/Trustpilot per tool.
Update community sentiment quotes when research agent briefs surface significant new feedback.

### Nav
Standardized across all pages May 2026, then converted to a single source of truth (`nav.js`)
May 30, 2026 — now rendered from `nav.js` on all 61 pages (see Site Architecture). No per-page
nav markup remains.
Dropdown hover fix applied May 2026 — uses .nav-dropdown::after pseudo-element bridge (now in nav.js).
When adding new reviews: edit `nav.js` only (one line); depth/relative paths are handled
automatically by server-relative detection — no per-page path adjustments.

### Pricing updates
Run pricing check on all tools monthly — use research agent brief as trigger.
Always update: pricing table, What Changed callout box, byline "Last verified [Month Year]", schema dateModified.

### Conflict of interest disclosure
Claude Cowork review includes editorial disclosure — AIToolGrade uses Claude for content production.
Apply similar disclosure to any future Anthropic product reviews.

### Pending Cleanup
- [ ] Audit images/reviews/<tool>/ directory for orphaned feature.png files not referenced in any review page. Flagged May 31, 2026 during Jasper screenshot fix. Check each tool folder and remove any unreferenced images.
- [ ] Re-verify blog/chatgpt-pro-100-vs-200-2026.html o3-pro reference (~line 182)
  by mid-to-late August 2026 — OpenAI retiring o3 from ChatGPT Aug 26, 2026 (90-day sunset).

## Sitemap

File: sitemap.xml (root level)
Last updated: May 30, 2026

Rules:
- Reviews: changefreq="monthly", priority=0.8
- Blog posts: changefreq="weekly", priority=0.7
- Static pages (about, how-we-review, etc.): changefreq="yearly", priority=0.5
- Update lastmod date every time a page is added or significantly updated
- Run sitemap audit whenever new reviews or blog posts are added
- Submit updated sitemap to Google Search Console after significant additions

Current page count: 75 URLs (as of June 16, 2026) — one per HTML page.
(June 16, 2026: added `blog/perplexity-max-vs-pro-2026.html` — Comparison, lastmod 2026-06-16.)
(June 12, 2026: added `blog/v0-vs-lovable-vs-bolt-2026.html` — Comparison, lastmod 2026-06-12.)
(June 12, 2026: added `review/opencode.html` — AI Coding, lastmod 2026-06-12.)
(June 12, 2026: added `review/v0.html` — AI Coding, lastmod 2026-06-12.)
(July 20, 2026: added `review/elevenlabs.html` — AI Video (AI Voice/TTS), lastmod 2026-07-20.)
(June 12, 2026: added `review/zoommate.html` — Productivity, lastmod 2026-06-12.)
(June 11, 2026: added `blog/chatgpt-go-vs-plus-vs-pro-2026.html` — Comparison, lastmod 2026-06-11.)
(June 10, 2026: added `review/minimax-m3.html` — AI Coding, lastmod 2026-06-10.)
(June 9, 2026: added `blog/grok-build-vs-codex-vs-claude-code-2026.html` — Comparison, lastmod 2026-06-09.)
(June 7, 2026: added `review/grok-build.html` — AI Coding, lastmod 2026-06-07.)
(June 5, 2026: added `review/kimi-code.html` — AI Coding, lastmod 2026-06-05.)
(June 4, 2026: added `blog/best-free-ai-tools-students-2026.html` — Guide, lastmod 2026-06-04.)
(June 3, 2026: added `review/notebooklm.html` — Productivity, lastmod 2026-06-03.)
(June 3, 2026: added `review/heygen.html` — AI Video, lastmod 2026-06-02.)
(June 2, 2026: added `blog/claude-code-vs-cursor-vs-github-copilot-2026.html`.)
(June 1, 2026: added `review/claude-code.html`.)
(May 31, 2026: added `review/deepseek-v4.html`.)
(May 31, 2026: added `review/perplexity-computer.html`.)
(May 30, 2026: added the previously-missing `blog/best-ai-agents-non-developers-2026.html` entry.)

## Technical Fixes Applied (May 2026)

### Duplicate indexing fix
- index.html canonical points to https://aitoolgrade.com/
- .htaccess 301 redirect: /index.html → /
- Sitemap uses https://aitoolgrade.com/ not /index.html

### Canonical tags
- All pages audited and canonical tags verified/added May 2026 — coverage now 61/61 pages (June 1, 2026)
- Format: <link rel="canonical" href="https://aitoolgrade.com/[path]" />
- blog/index.html canonical: https://aitoolgrade.com/blog/

### Internal links
- 267 index.html href instances replaced with clean root URLs May 2026
- All homepage links now use / not index.html
- blog/index.html links now use /blog/

### Nav dropdown hover fix
- Bridge pseudo-element moved to .nav-dropdown::after (May 2026)
- Previous fix (.dropdown-menu::before) failed because pointer-events:none on hidden dropdown killed the bridge
- Current fix is always interactive regardless of dropdown state
