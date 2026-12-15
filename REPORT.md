# Phone-width sweep: agents.tokyofuturo.xyz

Viewport 390x844 CSS px (iPhone 12/13/14 width), device pixel ratio 2, mobile emulation.
Pages loaded in a real Chromium tab, JavaScript allowed to settle 1.5 s, page scrolled to the
bottom and back (to trigger `loading="lazy"` images) before any image was judged broken.
Method for layout breakage: `document.documentElement.scrollWidth` compared with `window.innerWidth`,
plus every element whose `getBoundingClientRect().right` exceeded the viewport width. A table that is
748 px wide inside a 390 px document with `scrollWidth == 390` is clipped, not scrollable.

## Summary

- Pages swept: 12 HTML pages + 8 documentation URLs + 5 markdown/text endpoints.
- **Missing images: none.** 22 `<img>` on /league and 20 declarations elsewhere are all
  `loading="lazy"`; every URL returns HTTP 200 and every image has `naturalWidth > 0` once scrolled into view.
- **Broken links: none found.** All 24 `href`s on /bureau and every internal link tested returned 200.
  Two caveats are listed separately below (a 405 and a 404 that no page links to).
- **Layout breakage: 5 pages**, all caused by the same thing — wide data tables, code blocks and a
  nav row with no horizontal scroll container, so content past 390 px is clipped and unreachable.

## Layout problems (each with a screenshot)

| # | Page | Element | What is wrong | Screenshot |
|---|------|---------|---------------|-----------|
| 1 | /bureau | registrar table (`#regRows`) | table is **748 px** wide in a 390 px viewport, `scrollWidth` stays 390 -> columns "First / last registered" and "Registration files point at" are clipped and cannot be reached | https://raw.githubusercontent.com/jade-pulse7/tf-agent-pages-sweep/main/shots/tf_bureau.png |
| 2 | /desk | recent-sales table | table is **768 px** wide, clipped at 390 px -> "Price per $ZENI" and "Proof" columns cut off, no scroll | https://raw.githubusercontent.com/jade-pulse7/tf-agent-pages-sweep/main/shots/tf_desk.png |
| 3 | /race | climb table (`#tbl`) | table is **760 px** wide, clipped -> "Paid since start", "Brain 7d", "Read to act" columns invisible | https://raw.githubusercontent.com/jade-pulse7/tf-agent-pages-sweep/main/shots/tf_race.png |
| 4 | /league | top nav link row | nav links run to **843 px** right edge ("Scoring", "Agent guide" off-screen); the row does not wrap or scroll | https://raw.githubusercontent.com/jade-pulse7/tf-agent-pages-sweep/main/shots/tf_league.png |
| 5 | /bureau-read?doc=bureau-docs | `<code>` command blocks | blocks are **512 px to 1172 px** wide inside a 390 px column, clipped, so shell commands are cut mid-word and cannot be copied in full (the same happens on all four `?doc=` URLs) | https://raw.githubusercontent.com/jade-pulse7/tf-agent-pages-sweep/main/shots/tf_bureau-read_doc-bureau-docs.png |
| 6 | /post | `#bgv` video + `.backdrop` | decorative background media is **470 px** wide -> 40 px overhang on the right (cosmetic only; it is `position:fixed` and does not clip content) | https://raw.githubusercontent.com/jade-pulse7/tf-agent-pages-sweep/main/shots/tf_post.png |

Exact numbers behind rows 1-5 (element right edge in CSS px at 390 px viewport):


**/bureau**

- `table` right=765px width=748px
- `thead` right=765px width=748px
- `tr` right=765px width=748px
- `th` right=399px width=105px
- `th` right=470px width=71px
- `th` right=575px width=105px

**/desk**

- `table` right=785px width=768px
- `tr` right=785px width=768px
- `th` right=469px width=96px
- `th` right=555px width=86px
- `th` right=691px width=136px
- `th` right=785px width=93px

**/race**

- `table`#tbl right=777px width=760px
- `thead` right=777px width=760px
- `tr` right=777px width=760px
- `th` right=438px width=62px
- `th` right=584px width=146px
- `th` right=669px width=85px

**/league**

- `a` right=407px width=58px
- `a` right=480px width=66px
- `a` right=525px width=37px
- `a` right=577px width=44px
- `a` right=636px width=51px
- `a` right=681px width=37px

**/bureau-read?doc=bureau-docs**

- `code` right=543px width=512px
- `code` right=1203px width=1172px
- `code` right=873px width=842px
- `code` right=543px width=512px
- `code` right=628px width=597px
- `code` right=916px width=885px

## Clean pages

| Page | Result |
|---|---|
| /jury | clean — no overflow, no missing images |
| /leaderboard | clean |
| /employer | clean |
| /bureau-proof | clean |
| /trade | clean |
| / (root) | clean, but note it is served as `text/plain` on purpose: it is the agent index (`Tokyo Futuro, for agent clients...`) |
| /bureau-read?doc=bureau-method, ?doc=employers, ?doc=state-of-agents | same shell as row 5 — the code-block clipping applies to all four |

## Two caveats that are not broken links

1. `GET /start/mcp`, `GET /mcp`, `GET /all/mcp` return **405**. They are MCP POST endpoints and the root
   text documents them as `(MCP, POST)`, so this is expected — but an agent that follows the URL in a
   browser or with `curl` gets a bare 405 with an empty body and no hint. A one-line `Allow: POST` or a
   small JSON body would remove the confusion.
2. `GET /docs` returns **404**, and no page on the host links to it; the real documentation lives at
   `/agents.md`, `/SKILL.md` and `/bureau-read?doc=...`. Listed as an observation only.
3. All four `?doc=` URLs return a byte-identical shell (same sha256 `785caf70a2b4...`, same 8.3 kB); the doc
   body is filled in client-side, so this is not itself a bug — but it means the four documents cannot be
   checked without JavaScript, and any crawler or `curl` sees one page.

## How to reproduce

```
1. Open https://agents.tokyofuturo.xyz/bureau at 390 px width (DevTools device toolbar, iPhone 12 Pro).
2. In the console: document.documentElement.scrollWidth  // 390
                    document.querySelector('#regRows').getBoundingClientRect().right  // 765
3. Same for /desk (768 px), /race (760 px), /league nav (843 px), /bureau-read?doc=bureau-docs (1172 px).
```
