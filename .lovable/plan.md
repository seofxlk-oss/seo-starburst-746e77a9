# Money-keyword interlinking plan (Semrush, Sri Lanka market)

## What Semrush shows (Sri Lanka database, estimates)

| Keyword | Searches/mo | Difficulty | Where seofx.lk ranks now | Page that should rank |
|---|---|---|---|---|
| best seo company in sri lanka | 1,600 | 20 low | #8 Home | /best-seo-company-sri-lanka + Home |
| seo consultant sri lanka | 1,300 | 23 low | #19 Home, #55 /services/seo-consulting | /seo-consultant-sri-lanka |
| seo specialist sri lanka | 720 | 11 low | #31 Specialist page | /seo-specialist-sri-lanka |
| seo company (in) sri lanka | 720 | 22 low | not in top results | / (Home) |
| seo sri lanka | 720 | 25 low | #9 Home, #63 guide | /seo-sri-lanka |
| seo services sri lanka | 720 | 20 low | not in top results | /services |
| digital marketing sri lanka | 170 | 0 | none | /google-ads-sri-lanka (supporting) |
| seo packages sri lanka | 140 | 0 | none | /seo-packages-sri-lanka |
| seo expert sri lanka | 110 | 0 | none | /seo-specialist-sri-lanka |

Main finding: Google is sending "SEO consultant Sri Lanka" and "SEO Sri Lanka" to the homepage, not to the dedicated pages. The site's own links decide which page Google trusts for each keyword, so the fix is to point the exact keyword links at the right page and stop the homepage from competing.

## 1. One owner page per keyword
- Home: SEO company in Sri Lanka, best SEO company (supporting).
- /seo-consultant-sri-lanka: SEO consultant / consulting Sri Lanka.
- /seo-specialist-sri-lanka: SEO specialist / SEO expert Sri Lanka.
- /seo-sri-lanka: SEO Sri Lanka, search engine optimization Sri Lanka.
- /services: SEO services in Sri Lanka.
- /seo-packages-sri-lanka: SEO packages Sri Lanka.
- /best-seo-company-sri-lanka: best SEO company in Sri Lanka.
- /services/seo-consulting-sri-lanka keeps "SEO Before You Build" wording only.

## 2. Homepage stops competing
- Homepage copy using "SEO consultant Sri Lanka" and "SEO Sri Lanka" becomes a link to those pages (wording stays).
- Add a short "Our main services" link row on Home with exact anchors to Consultant, Specialist, SEO Sri Lanka guide, Services and Packages.

## 3. Blog to money page links (keep every existing link)
- Each of the 49 posts gets 1–2 exact-keyword links to its topic's owner page, using words already in the post, max 3 new links per post.
- Topic groups:
  - Price/cost/package posts -> Packages + SEO price guide.
  - "Choosing an agency" posts -> Best SEO company + Home.
  - Specialist/expert/DIY posts -> Specialist.
  - Planning/new website/consulting posts -> Consultant.
  - General SEO/how-to posts -> SEO Sri Lanka guide + Services.
  - Google Ads posts -> Google Ads Sri Lanka.
  - Industry posts -> their industry page + Consultant.
- Mix anchors: about 50% exact keyword, the rest partial ("SEO consultant in Colombo", "our SEO specialists"), so it looks natural.

## 4. Money pages link to each other
- Each money page gets a small "Related SEO services" row linking to the other 6 owner pages with exact anchors.
- Industry pages (hotel, travel, beauty and others) link "SEO consultant Sri Lanka" and "SEO services in Sri Lanka" to their owners. The Vacation Ceylon link stays as it is.
- Service pages (audit, keyword research, on-page and others) link back to Services and the Consultant page.

## 5. AI search signals
- Each money page opens with a 40–60 word direct answer that uses its keyword ("An SEO consultant in Sri Lanka is...").
- Update `llms.txt` so it lists each money page with its keyword and one-line summary.

## 6. Checks
- A test that fails if any exact money anchor links to the wrong page.
- Report the number of internal links each money page gets before and after.
- Open sample posts and pages in a browser.

## After publishing (your steps)
Publish on Netlify, then request indexing in Search Console for Home, Consultant, Specialist, SEO Sri Lanka, Services, Packages and Best SEO Company. Ranking positions can't be guaranteed. Every keyword above shows low difficulty, which is a good sign.

## Technical details
- Anchor-to-owner map lives in one shared data module, used by the link pass and the test.
- Link insertion is a one-time scripted edit of post TSX files: first match in body text only, not in headings, FAQs or existing links.
