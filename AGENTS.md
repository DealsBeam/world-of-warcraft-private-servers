# Project instructions

## Scope

This repository is an Eleventy static site for a World of Warcraft private server tracker and news archive. Treat every published statement as a claim that must survive a first-party check.

## Content rules

- Publishable evidence is limited to official Blizzard pages, a candidate's own first-party pages or API, and first-party repositories.
- Duskforge, Reddit, Redlib, Arctic Shift, Private Server Hub, directory pages, and similar indexes are lead sources only. Their wording must never become a published fact.
- Never invent prices, dates, counts, populations, or feature details. If a first-party source does not state it, leave it out.
- Each writing batch must contain 6 to 8 mixed items. Include non-Forever Blizzard coverage when available.
- Dedupe against `src/_data/servers.js`, `src/_data/links.js`, `src/news/`, and prior covered-candidate lists before verification.
- Do not repeat an earlier claim unless a new first-party change supports a new dated note.
- Statuses are limited to `playable`, `dev`, and `dead`. Corrections must be dated.
- A population band requires a nameable first-party concurrent count. Otherwise use `unknown`.
- Do not use U+2012, U+2013, or U+2014 in added copy. Use commas, semicolons, or ASCII hyphens instead.
- Do not place direct outbound links to tracked private-server domains in published copy or `src/api/servers.json`. Official Blizzard links and repository links are allowed.
- Keep source notes tied to the exact pages read and the read date.

## Frontend redesign rules

- Use `design-taste-frontend` as the primary redesign skill. Use `impeccable` for the UX, accessibility, responsive, and edge-case pass.
- Preserve Eleventy templates, data file shapes, API projections, and test contracts. Never edit generated `_site` output directly.
- Keep all internal links resolving after template or URL changes.
- Keep pages accessible and usable at narrow viewports. Do not trade clarity for decoration.
- Do not add direct outbound links to tracked private-server domains.
- Leave untracked `.impeccable/` and `PRODUCT.md` untouched unless explicitly asked.

## Verification gate before publish

Run these steps in order after any content or site change:

1. `npm run check:dashes`
2. `npm test`
3. `npm run build`
4. Independent review by a fresh agent, then fix findings and rerun all three checks in order
5. `git add` only intended files, then commit and push
6. `npm run check:deploy`; if stale, push an empty `Redeploy trigger` commit and recheck
7. Confirm HTTP 200 for the new article, new pages, `/api/news.json`, and `/api/servers.json`
8. `node scripts/indexnow.js <url>` for new public URLs

Do not report a batch, redesign, or deployment as finished until these steps pass.

## House style

- Plain language, short sentences, and exact names from first-party sources.
- Use dated notes when correcting or distinguishing prior coverage.
- Prefer specific facts over broad claims.
- When a first-party source is ambiguous, hold the item instead of guessing.
