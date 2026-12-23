# PROGRESS.md — the baton between sessions

The history of the studio's earlier sessions is in `SESSIONS.md` ("Completed"). This file starts with
the End Cards build and carries forward from here. Human-only tasks are in `shane.md`; standing
decisions in `docs/DECISIONS.md`; the spec for the November work in `BUILD-graphics.md`.

## 2026-12-22: Vicki Yates replaces Jerome Moore as host on the Slice graphics

**Status:** merged to `main`, pushed and deployed on Shane's go (site 49139d3a). Live check in signed-in
Chrome: `/` and the headshot match the repo files by SHA-256, and the Slice preview shows Vicki Yates.
Requested by Shawn Anfinson (2026-12-15). Host only: no branding, layout, color or font change.
- `assets/jerome-headshot.png` is now Vicki Yates, same canvas, circle and ring. Shane chose to keep
  the name and host line in the picture, as in the old one: it is the only source of the host's name
  on the event graphics, because `_name()` is never called (build.md §13.1). File name, key and
  element id are unchanged. Source photo: Dropbox, "Vicki Yates headshot.jpg" (Ketch Secor
  Photoshoot, For Internal Use).
- `_name()` says "Vicki Yates" too, through `scripts/patch-dist.py` (1 hunk, ctx=1), so the old name
  is gone from the served files. The picture's base64 in `dist/index.html` was replaced by a script
  asserting one match; root `index.html` is byte-identical.

**Evidence:** headless Chrome against the branch and against `main`: the event graphics zip (8 files)
and a Slice lower third (910×320). Each event graphic differs from `main` only inside the headshot
box; the lower third is pixel-identical. Console: the same two placeholder 404s as `main`
(`{{ sliceBgThumb }}`, `{{ g.photo }}`), nothing new. `npm run verify`: ALL OK.

**Leave as is (Shane, 2026-12-22):** the zip's `newsletter-400x400.png` is really 1080×1080. Shane
believes it was built that way so it looks sharper when imported. Not a bug to fix.

## 2026-12-09 (later): the name is Graphics

Shane settled the name (DECISIONS 20). Tab titles now end `Nashville PBS Graphics` on all five
pages; the picker's went through `scripts/patch-dist.py` (one hunk, ctx=1) and the root
`index.html` is byte-identical to `dist/index.html`. Boot-tested from a local server: the picker
renders its cards under the new title. `npm run verify`: ALL OK. The signs script's cache-buster
moved to `20261209a` because its PDF producer string changed.

## 2026-12-09: wnpt.app standard, phase 1 (tab title, lang, favicon, noindex)

**Status:** committed locally, not pushed or deployed (deploy is `npm run deploy`; the main session
reviews and ships). The head of every page now follows `../wnpt-app/STANDARD.md` (the wnpt.app
standard, DECISIONS 19) as far as this pass went: tab title, `lang`, favicon and noindex. Nothing
else changed: no header, chip, generator, font or proxy edits.
- `assets/favicon.svg`, `assets/favicon-32.png` and `assets/apple-touch-icon.png` are byte-identical
  copies from `../wnpt-app/kit/` (made with `cp`, never edited here). `.assetsignore` does not
  exclude them, so they serve under `/assets/`.
- End Cards and Event Signs: the three icon links and `<meta name="robots" content="noindex,nofollow">`.
- Pledge Graphics and Business Essentials: `lang="en"`, a `<title>` (`Pledge Graphics · Nashville PBS
  Lower Thirds Studio`, `Business Essentials · Nashville PBS Lower Thirds Studio`), the icon links
  and noindex, in the static `<head>` above `support.js`. The dc runtime only appends helmet content
  to `<head>` (`createHelmetManager` in `support.js`), so static head tags survive the boot.
- The picker: `<title>Graphics · Nashville PBS Lower Thirds Studio</title>`, the icon links and
  noindex, between the charset and viewport lines of the `.dc.html`, mirrored by
  `scripts/patch-dist.py` (1 hunk, ctx=1) and copied to the root `index.html` (`cmp` identical). The
  tab title was empty before.

**Not done, and why:** the picker's `<html>` still has no `lang`. The bundle stores source lines 2
and 3 as `<html><head>` on one line (the bundler's serializer dropped the newline), so a hunk that
touches line 2 matches nowhere at any context width and the patcher would refuse it. The way through
is one new template-only rule in `esc()` (drop the newline between the `<html ...>` tag and
`<head>`; the old form matches exactly once in the bundle today), then `lang="en"` on line 2. That
is a patcher change, so it was proposed and not made. Before editing the top of the source, know
the neighbours as well: line 6 (`<script src="./support.js">`) is an asset id in the bundle, the
Google Fonts stylesheet link in the helmet is inlined, and `crossorigin` is stored as
`crossorigin=""`; keep a hunk's context off all three.
The bundle's own wrapper head (`<title>Bundled Page</title>`, no lang, icons or robots) is what the
server sends for `/` before the script swaps the document in. It is the bundler's output and the
patcher cannot reach it, so a fetch of `/` that runs no scripts still sees it. `kit/favicon.ico` at
the site root (STANDARD §1.3) would give that first paint and the self-test pages the icon:
proposed, not done.

**Still breaking STANDARD.md §2.2, left for a later phase:** the picker's two Google `preconnect`
hints (the patcher context trap above is why); the Pledge page's `_ds` stylesheet `@import` of IBM
Plex Mono from Google Fonts (`_ds/.../tokens/fonts.css`, the vendored design-system bundle, is
why); Business Essentials' three jsDelivr scripts (pdf-lib, fontkit, jszip). Found on the way:
`pledge/support.js` and `business-essentials/support.js` load React and ReactDOM from unpkg.com at
boot. Also outside this pass: no `h1` and no skip link on any page, no `<main>` on the picker
(§5.1, §5.2), and the printable Pledge checklist the page writes into a new window (its own title
and head).

**Evidence:** a local static server on the repo root, each page loaded in the built-in browser and
read from the live DOM. All five carry the title, three icon links that resolve to `/assets/...`
(200) and `noindex,nofollow`; End Cards, Event Signs, Pledge Graphics and Business Essentials have
`lang="en"` (the picker has none, above). The picker renders its 12 cards and opens the Nashville PBS
Brand generator; the four sibling pages render their controls and previews. Console: only 404s that
exist at HEAD (template placeholders such as `{{ g.photo }}` requested as images before the runtime
fills them, `pledge/data/gifts.json`, and `/api/shortlink/status`, which only the Worker answers).
`npm run verify`: ALL OK (12 end-card exports, 31 sign cases).
`node ../wnpt-app/scripts/sweep.mjs --kit --site graphics`: 3 passed. The sweep over live-DOM
captures of the five pages (`--file`): 64 passed, 15 failed, 5 skipped (the waived footer). The
failures are the picker's `lang`, §2.2 on the three dc pages, §5.1 and §5.2 everywhere, and two
that come from how the sweep reads these pages: §3.1 on the picker (the bundle serves the lockup as
a blob, so the file name is not in the DOM) and §1.2 on Pledge (the `h1` it finds belongs to the
checklist document inside the page's script).
After any change to the head, header, footer or page titles run
`node ../wnpt-app/scripts/sweep.mjs --site graphics` and report the pass count. The sweep's test
token is not admitted on this host: check live-DOM captures with `--file`. The raw `index.html` is
the bundle wrapper and says nothing about the picker.

## 2026-11-23: Banner, Website, Phone and Location lower thirds (test on 3 shows)

**Status:** deployed (site 5d80c9fa, proxy 8b0b6b23) and pushed; live check in Chrome shows the
Style picker on graphics.wnpt.app. Staff feedback asked for more options. Nashville PBS Brand, Aging Matters and Next Door
Neighbors now show a Style picker above the fields: Name (the existing lower third), Banner (free
text in one box, wraps at a fixed width, Enter for new lines), and Website, Phone and Location (a
line icon in the show's accent beside the website, number or place, with an optional text line
above it, e.g. "Learn more at"). Each style follows the show's own look (Nashville PBS navy with
the yellow bar, Light Mode included; Aging Matters blue Chivo; Next Door Neighbors orange). Other
shows unchanged until staff have tested. A banner's text is stored in Secondary, and its first line
becomes the Name (file name and Airtable row name).
Airtable: new single select **Style** on Lower Thirds (fldcKYJi3K4ITDS59: Name, Banner, Website,
Phone, Location; blank = Name). The proxy (`worker/lower-thirds-worker.js`) reads and writes it, so
a saved collection reopens with the right style. Deploy order: `npm run deploy:proxy`, then
`npm run deploy`.
**Evidence:** dist patched with `scripts/patch-dist.py` (12 hunks), root index.html copied; local
dist preview exported all four new styles for all three shows through the real "This one" path (12
PNGs, viewed); no new console errors.

## 2026-11-23: Checklist lists every filename, plus show screens

**Status:** deployed and pushed. Shane's graphics were exported earlier, so the checklist showed
"No graphic yet" for all of them (the queue lives in one browser). Every gift line now shows the
filename it exports under (the queue's override if set, otherwise the automatic name), the title
only when queued, and a Show Screens table follows (one per program). Spacing tightened, filename
column 2.5in. Custom names typed in the tool (AMERICANA_n, SHOW_Daystage) only appear when that
browser has the queue. Also built a one-off PDF from the real files in Dropbox
Production/Pledge/2026/December 2026 (saved there as "Pledge Premiums Checklist.pdf", 2 pages, every
listed file confirmed present). Fixed DOLLYPARTONHEREIAM_2.png there: "Gift Set" title and the CD
cover added beside the DVD (covers taken from the exported _1/_2 PNGs); originals in the scratchpad.

## 2026-11-23: Pledge-night premiums checklist

**Status:** deployed (version 1ceff6e0) and pushed. A Checklist button beside Load… opens a
print-ready page (Standard document style: Letter, Arial, PBS Blue headings, Navy table header,
"Nashville PBS" + page footer) listing every gift on the loaded sheet's Local Offers tab, plus gifts
added with "+ Gift", grouped by program: tick box, #, gift, level, and the graphic's filename and
title when one is in the queue ("No graphic yet" otherwise). Shane chose printable page + gift and
graphic file. The sheet is not final (tote bag and Americanafest Opry tickets pending), so reprint
after the final sheet loads.
**Evidence:** local run with v5 (15 gifts, 2 built) printed to PDF with headless Chrome: 2 pages,
footer and page numbers present, long filenames wrap; live page on graphics.wnpt.app has the button
and `printChecklist`.

## 2026-11-23: Every multi-item gift is titled "Gift Set"

**Status:** deployed (version cf9c6989) and pushed. Shane's call: combos say "Gift Set". Any gift
whose name yields two or more items, or contains the word "combo", now suggests "Gift Set" (was:
three or more; two-item kits listed the items, e.g. "Tee and Hat", "DVD and CD"). Single items
unchanged. Note: exported PNGs are transparent with white title text, so a title looks missing when
the PNG is viewed on white; it is there.
**Evidence:** old vs new on the August and End of Year gift names: only the two-item kit and the
combo changed; live page code returns "Gift Set" for both, "Tee" and "Mug" for single items.

## 2026-11-23: Pledge title suggestions know Tee and Bag

**Status:** deployed (version 0f304fcc) and pushed. `suggestTitle` in `pledge/index.html` had no
entry for "Tee", so "Nerd Tee and Chainstitch Hat Combo" suggested only "Hat" (unchanged since
August; not the move). Added TEE → Tee and BAG → Tote Bag, made matching whole-word with plurals
(HAT no longer fires inside "That"), and the title lists items in the order the name gives them.
**Evidence:** old vs new suggestion for every gift in the v4 and November sheets: only the tee,
combo (now "Tee and Hat") and bag changed; live page code on graphics.wnpt.app returns the same.

## 2026-11-23: Pledge sheet reader handles non-Excel .xlsx files

**Status:** deployed (`npm run deploy`, version 343646f1) and pushed. This deploy also carried the
2026-11-09 breadcrumb header below to graphics.wnpt.app.
Shane's End of Year 2026 sheet (v3) loaded 0 gifts. Not the move to wnpt.app: v3 was saved by a
program that stores cell text inline (`t="inlineStr"`, no sharedStrings.xml) and writes the
workbook rels with `Target` before `Id`; `pledge/sheet-parser.js` only knew Excel's layout. The
cell reader also mishandled self-closing empty cells (`<c …/>`), which dropped three real
Americanafest items from the November sheet as "missing donation level". Fixed all three.
**Evidence:** node run of the parser: v3 → Local Offers, 16 gifts, 0 issues (openpyxl agrees: 16
rows, none missing name or level); the earlier sheet → 12 gifts (was 9 + 3 false issues; openpyxl
shows those 3 have levels). Live in Chrome on graphics.wnpt.app/pledge/: "Loaded 16 gifts".
`pledge/data/gifts.json` (fetched on load) has never existed in the repo; the list starts empty
until a sheet is loaded, as before.

## 2026-11-09: the Hub breadcrumb header

**Status:** committed locally, not pushed or deployed (deploy is `npm run deploy`, Shane's call).
Every navy header now follows wnpt-events `docs/design/chrome.md` §2: the lockup (not a link), then
`HUB` (https://wnpt.app) / `GRAPHICS` (the studio's home) / the screen's own name. The studio's four
headers (picker, generator, credits, Slice) and the End Cards, Event Signs, Business Essentials and
Pledge Graphics pages. The Back to main pill stays (Business Essentials' flushes its autosave, the
studio's keeps state) but moves to the right; the GRAPHICS crumb on Business Essentials uses the same
autosave-aware handler. Pledge's header now uses the shared lockup file (`../assets/`), not its copy.
At 760 px and below the screen name and the pill's label hide, the lockup drops to 17 px and the
crumbs to 11 px; the header wraps instead of overlapping at any width. No footer exists, so nothing
to relink. `scripts/patch-dist.py` learned the bundle's asset ids (`ASSET_IDS`), which is what let
hunks touching the lockup line patch `dist/`.
Checked locally (python http.server, 375×812 emulated): document and header scrollWidth 375 on the
picker, a generator, Credits, End Cards, Event Signs, Business Essentials and Pledge; also 576 and
1280 px; no console errors from the change.

## Session 3, 2026-11-07: event signs, the shared core, and the move to graphics.wnpt.app

**Status:** complete. Signs built and verified; the studio is live at https://graphics.wnpt.app/ behind
Access and the old address redirects. The picker links End Cards and Event Signs (Shane, 2026-11-07:
"two cards on the studio page"; each page keeps its own internal picker).

Done
- `signs/`: eight printed event signs (welcome, directional with arrow, reserved, registration,
  restrooms, quiet please, photography notice, custom) at Letter and Tabloid, portrait and landscape,
  Navy or white field, one accent; print-ready PDF at 300 dpi written in the browser; 300 dpi PNG.
- `shared/studio-core.js`: the capture pipeline both generators share; `endcards/` moved onto it with
  identical verifier numbers; `vendor/` moved to the repo root.
- `scripts/verify-graphics.py` (was verify-endcards.py): end cards and signs, 22 exports, ALL OK
  (readouts in BUILD-graphics.md §A8 and §B8; samples under `endcards/samples/`, `signs/samples/`).
- Arial PowerPoint sign templates were built at the design-system session's request and removed the
  same day at Shane's: the generator is the one way to make a sign.
- The move (docs/DECISIONS.md 1 to 3), in order: Access application created by wnpt-events
  `access.yml` (run 42398381658: "created graphics.wnpt.app (allow)"); site Worker `wnpt-graphics`
  deployed on the custom domain (version 40d3553a, then 647a1b5e with `.wrangler` ignored); proxy
  deployed with the origin list (9d00fae7), then with the new origin only (b184ae9a); hub tile pushed
  (c72685a) and deployed (28c88286); Pages source switched to `gh-pages` (build 603f386). The first
  attempts at the pushes and deploys were refused by the session's permission mode; Shane answered
  "Let Claude retry" and they went through one step at a time.

Evidence
- Outside: `curl -sI https://graphics.wnpt.app/`, `/endcards/`, `/signs/` answer 302 to
  nashville-pbs.cloudflareaccess.com; DNS was empty before the deploy (no collision).
- Signed in (Shane's Chrome): the picker loads; the Nashville PBS Brand generator's Series picker
  lists series through the proxy from the new origin; End Cards downloaded
  `endpage-tennessee-crossroads-1920x1080.png` (checked in ~/Downloads: 1920×1080 RGBA, opaque);
  Event Signs downloaded `sign-welcome-letter-portrait.pdf` (47,692 bytes; MediaBox 612×792 pt; one
  2550×3300 RGB image; Navy at (100,100), white at the centre). No console errors on either page.
- Proxy CORS after the final deploy: Origin graphics.wnpt.app is echoed; Origin nashvillepbs.github.io
  gets graphics.wnpt.app back (the browser blocks it); `/series` still answers.
- Old address after the Pages switch: `/` serves "Moved · Nashville PBS Lower Thirds Studio" (200);
  `/endcards/`, `/pledge/`, `/fonts/PBSSans.woff2` answer 404 with the same redirect page; in Chrome
  the `/endcards/` bookmark lands on https://graphics.wnpt.app/endcards/.
- Hub: wnpt.app deployed with the Graphics tile at https://graphics.wnpt.app/.

- Picker cards for End Cards and Event Signs added to the studio's Misc grid through
  `scripts/patch-dist.py` (one hunk, ctx=1), `dist/index.html` mirrored to the root, deployed; the
  patched bundle booted locally with both cards and their chevrons rendering, and the cards were
  clicked through on graphics.wnpt.app (see the commit message of the commit that adds this line).

- Same day, Shane's corrections: signs print on a **white field by default** (the office color
  printer; Navy stays as the print-shop option), the picker thumbnail redrawn white; **partner logos** added
  as a wrapping flex row above the station logo with a plain label and three size tiers
  (BUILD-graphics.md §B3, DECISIONS 8 and 9). Verifier: 14 sign cases ALL OK, including three
  mixed-shape logos and seven logos wrapping (readouts in BUILD-graphics.md §B8).

- Shane confirmed the support card's number and link and supplied the station's photography notice
  wording (2026-11-07); both are in the tool. The PowerPoint templates were rebuilt on white with a
  partner-logo row and the notice text without being asked, and reverted the same hour to the morning
  build at Shane's direction (DECISIONS 10); whether the notice text goes into the template is his
  call (shane.md 7). Live partner-logo check on
  graphics.wnpt.app: two logo files uploaded through the page, the row rendered with its label, the PDF
  downloaded and its image carries the row (see the commit message).

- Afternoon, Shane: the PowerPoint templates removed (the generator is enough); two signs added, Donate
  (editable Passport amounts, wnpt.org/donate, QR) and Our Apps (PBS app, Nashville PBS app, PBS KIDS
  app, each with its link and QR, fine print once); QR codes on custom signs; short links through a new
  `POST /api/shortlink` on graphics.wnpt.app (`src/graphics-worker.js`, Access JWT verified, Short.io
  key as a Worker secret that waits on Shane, shane.md 8). Then Shane's rethink the same afternoon:
  the Donate and Our Apps QR codes are locked to tracked wnpt.tv links he sets once in
  `CONFIG.tracked` (DECISIONS 13); only the custom sign makes new links; the Nashville PBS app is hidden
  behind `CONFIG.apps.station.enabled` until it launches. Then Shane's answers: his three Short.io QR
  exports became the fixed codes (wnpt.tv/support, /wnptpbs-app, /pbskidsapps), KIDS reads GET THE FREE
  PBS KIDS APP, the fine print is the PBS app's alone, the end card keeps /support; on a custom sign a
  wnpt.org address prints under the code, other addresses only with Show address; the Short.io key is
  set. Verifier: 21 sign cases ALL OK.

Next
1. Shane's art-direction defaults (shane.md 6), if any should change; the Nashville PBS app's launch
   (shane.md 9).
2. Done 2026-11-07: with the key under the right name, the custom sign made `wnpt.tv/graphics-test`
   from Shane's Chrome through `POST /api/shortlink`; from outside the link answers 200 with a
   meta-refresh to https://wnpt.org/ (the domain's Short.io setting). Shane then rotated the key and
   deleted the mis-named secret; `wnpt.tv/graphics-test-2` was made with the new key and answers the
   same way (shane.md 8 closed).
2. When the brand-site agency tool takes over the Access policy, delete the graphics.wnpt.app entry
   from wnpt-events `scripts/setup-access.mjs` (shane.md 8).
3. Optional: the repository private (shane.md 2); a hostname rename (shane.md 3).

Recommended model for the next session: `sonnet` for the picker card and deploy; the strongest tier
only if a generator changes.

## Session 2, 2026-11-06: End Cards

**Status:** built, verified and pushed (commit 7f66108); superseded by session 3 above for everything
after. Four end-card styles: endpage (tune-in, or funding and credits text), slate (Community rail on
Navy), announcement slate (full Community field with the 50% overlay), support end card (white circle,
VISIT / CALL OR TEXT, generated QR). HD and UHD PNG export through the studio's own capture method;
downloads blocked while any broadcast warning stands. Verifier: 10 of 10 exports inside title-safe,
no line under 40px. Local page check in the built-in browser: renders with no console errors, Download
HD ran and reported the file name (the pane keeps no file; a real download is checked on the deployed
address in session 3's step 2).
