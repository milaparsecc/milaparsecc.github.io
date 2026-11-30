# Mila Parsec — portfolio site

Static portfolio site built with Astro, rebuilt from the original Framer project.
The owner edits the site only by chatting with Claude, so keep changes simple,
explain them in plain language (she writes in Russian), and never leave the build broken.

## Where things live

| What to change | File |
| --- | --- |
| Name, role, location, About me texts and photo, contacts, socials, footer | `src/data/site.json` |
| Projects (Works): titles, descriptions, client, year, images, homepage selection | `src/data/works.json` |
| Services (cards on the homepage and filters on /works) | `src/data/services.json` |
| Archives page items | `src/data/archives.json` |
| Colors, fonts, sizes, spacing | `src/styles/global.css` (variables at the top) |
| Page layouts | `src/pages/*.astro`, `src/layouts/Layout.astro` |

### works.json fields
- `slug` — URL part: `/works/<slug>`. Lowercase, latin letters, hyphens.
- `tagline` — one sentence shown on the card hover (bottom, full width). Keep it short (~100 chars).
- `showOnHomepage` — unused. Homepage "Selected Works" is curated in `site.json` → `homeWorks`
  ({category slug: [project slugs]}); opens on Visual Identity (`homeCategory` in index.astro).
  /works still filters by each project's `services`.
- `services` — list of service `slug`s from `services.json` (used for filters).
- `description` — plain text; `**bold**`, blank line = new paragraph.
- Project page intro (grid 1/3 + 2/3), reading order: row 1 = name | lead (Inter 26px, lh 1.35; `lead`, else `task`,
  else `tagline`); row 2 = "project passport" (sticky): Role/Client/Year/Location as label|value rows with hairlines,
  Services as outlined pill links to /works?work=<slug>, Deliverables split on commas into grey-outlined pills | Context (`description`), Task, Solution: 18px, line-height 1.5,
  max 760px, hairline + label above each, 32px between (owner found more air too much scrolling). All open, no toggle.
- `role` — the owner's role on the project (shown first in the meta row), e.g. "In-house designer", "Freelance designer".
  Owner's case text template: Tagline / Lead / Meta / Context / Task / Solution (Mynds is the reference).
- `concept` — shown in More information after Task; if the gallery has a concept block, it fills that block instead.
- `deliverables` — optional, shown full-width in the meta row.
- `task`, `solution` — same text format as description. Empty fields are hidden.
- `thumbnail` — image for cards; `cover` — big image on the project page (falls back to thumbnail).
  Cover sits 20px under the fixed 58px menu (padding-top 78px) always full width, 16:9 (owner disliked the old 160px gap; she
  REJECTED narrowing the cover to fit short screens — never change its width).
- `coverVideo` — optional 16:9 MP4 (no audio, ~1280×720) used instead of the image on the card and the project
  cover; `thumbnail`/`cover` then serve as poster (use its first frame).
- `gallery` — images/videos in order (`.mp4` plays as video). An item can also be a list of 2–3 paths →
  a row side by side (crop them to the same aspect ratio). Galleries with rows get 20px gaps; flat ones stay seamless.
  `seamless: true` on a work forces no gaps anywhere, rows included (Rubin and Mynds — owner wants them gapless).
- Gallery item `{ "type": "concept", "image", "title", "text" }` → logo image left, white text block right
  (50/50 like the hero). Used instead of flat "KONCEPCE" slides (Iris, Alla Vakker).
- Client photo cards ("about" blocks) were tried and removed at the owner's request (Nov 2026) — don't add them back.
- Gallery item `{ "type": "feature", "image", "label", "title", "text", "detail" }` → two equal squares (visual 1:1 left, text right), right: small label,
  serif title, English text, optional small dark "detail" image (formula, highlights, sub-logo). Optional `circles`: list of square photos shown as a row of 80px round thumbnails (Rubin and Rubin Catering Instagram highlights). Replaces old slides with
  baked-in Czech text (Rubin: concept, Instagram, Rubin Catering). Crops live in /media/rubin/.
- Gallery item `{ "type": "site", "image", "address", "url", "button" }` → dark Rubin block (owner's textured background /media/rubin/site-bg-*.jpg, dark browser bar) with a browser window whose
  live site in an iframe (`url?embed=1`, scrollable in place; loaded lazily, desktop ≥810px only;
  embed hides the prototype badge) + hint + pill button opening `url` in a new tab. Phones: the self-scrolling screenshot instead.
- `public/rubin-site/` — live HTML prototype of the owner's Rubin Production homepage (desktop), rebuilt from Figma
  file fD2eQpiDJRQ1bz3flg6Deu, Frame 35 (node 3006:17). Static HTML, sizes in design px × --u, self-hosted Montserrat +
  Permanent Marker. Grunges lettering ("the best", "our", "about your project"), the grey heading and CLICK are
  outlines/rasters exported from the owner's RubinMain.svg (positions = SVG coords − 10px offset). Menu: no language switch.
  Motion (owner chose "camera / recording" style, Nov 2026): headings type letter by letter with a red blinking caret
  ([data-type] text; [data-typeimg] outlined lettering uncovered in letter steps, data-clip/data-end/data-n), in order per
  section (data-order); no viewfinder/REC overlay (owner removed it); everything else
  only fades in (.rv). No wipes, slide-ups, spins or parallax — she disliked them. Old site, company has since rebranded → present as a past website.
  Showreel section: click plays assets/showreel.mp4 in place (fills the section, with sound), click again pauses,
  back to the cover when it ends. No popup player, no typing on the lockup.
  Hover style is the same everywhere on these pages: text links (menu, social, contacts, footer) get a 1px accent line
  growing from the left, colour unchanged; buttons fill with the accent and the arrow slides; photos zoom slightly.
  Footer has z-index 3 (it was hidden under the portfolio section).
- `public/rubin-site/scooty/` — Scooty case page of that site (from the owner's Scooty.svg, 1440×7625). Background = the
  design rendered at 2x without the animated parts (a/bg0-7.jpg, edges trimmed); animated parts are transparent WebP
  layers placed in design px (positions in scooty/meta.json, generated by a Playwright export of the SVG). Same motion
  rules: lettering headings type in (INSTAGRAM GRID, LANDING, LET'S TALK…; logos never animate), the rest fades in,
  photos zoom slightly on hover, two grey Grunges lines run as marquees along the -3.44° slant, live lime form.
  Homepage card Scooty (c1) links to scooty/. Embedded detection = window.top check (badge hidden in the case iframe).
- `public/rubin-site/elite-voyage/` — Elite Voyage case page (owner's Elite.svg, 1440×8689), built the same way as Scooty
  (gold #b9965a accent; RUS/GER removed from its menu, nav shifted to align like Scooty). Homepage card c3 links to it.
- `public/rubin-site/gamechanger/` — GameChanger case page (owner's GameChanger.svg, 1440×7689), same build (purple #7055ec;
  per-marquee angle in meta.json). Homepage card c2 links to it. All 3 portfolio cards now open case pages.
  Still to do: mobile version (Figma MCP Starter plan hit its call limit, Nov 2026).
  Preview screenshot: /media/rubin/site-home-*.jpg (re-shoot full page at 1440 after changes).
- Gallery item `{ "type": "ads", "label", "handle", "avatar", "rows": [[{ "src" }, …], …] }` → dark textured Rubin
  background like the other Rubin blocks (owner removed film strips, tabs, texts and format captions as "too much"): small label + a row of 4
  just the ad images with 12px corners (owner removed frames, then the handle/"Sponsored" captions as noise); 2 per row below 1024px.
  Rubin: row 1 = 4 recruitment ads (4:5), row 2 = 4 service ads (1:1, cut from the owner's 2-up images), after the Instagram feature.
- Gallery item `{ "type": "stories", "label"?, "items": [9:16 images] }` → laid out like the First Class sets (owner asked):
  dark Rubin background, small label left ("Instagram stories"), round arrows right of it, 4 stories in view (2 on phones),
  12px corners, rest scrolls sideways (arrows, drag, swipe, keys). Auto-scrolls one story every 4 s while ≥50% in view
  (pauses only while pressed, waits 6 s after manual scrolling, loops). Used for Rubin Catering (7 stories, 720×1280).
- Gallery item `{ "type": "thumbs", "channel": { name, handle, meta, avatar }, "items": [{ "src" (16:9), "duration", "title" }] }`
  → minimal YouTube channel page: avatar (cropped from the owner's Děkuji thumbnail), name, handle · real counts,
  outlined Subscribe pill, tabs with "Videos" active; grid 3 per row (owner asked), titles "X - TOMAS ARSOV" under each
  (no views/dates — not known for all), 2 below 1024px, 1 on phones, 12px corners, dark duration badge bottom-right, red "watched" bar grows on
  hover. Tomas Arsov: 16 thumbnails (hair → skin → supplements → Děkuji). Cover: mustard #f0a92b (brand tape colour), Tomas
  cut out on the left, three thumbnails as a staircase tucked behind his shoulder, logo bottom right (owner rejected tilted grids and huge-logo versions as noisy).
- Gallery item `{ "type": "palette", "colors": [{ "name", "hex", "mark", "title", "text" }] }` → full-width colour bands
  (owner's colour sheet): icon + wordmark left: the 7 stream icons are inline SVG
  (src/data/mynds-icons.json, paths from the owner's "mynds · иконки" artifact) that animate while the band is hovered
  and finish their loop on leave; the mynds "m" is inline SVG too (a calm "breath" stretch — owner found a hop too childish; path from her colour SVG); wordmarks /media/mynds/word-*.png cut from her SVG, colour name in
  Bricolage Grotesque Bold 26px + description in Atkinson Hyperlegible 18px at 54% (hidden below 1024px), HEX right;
  band grows on hover (owner removed the Copy hint / click-to-copy). Both fonts loaded via the Google Fonts link in Layout.astro.
  Mynds: 8 colours (Mint, Lime, Lemon, Electric Blue, Sky, Peach, Bubblegum, Violet), then two rows of 4:5 photos
  (flags + caps stack, cap with pins + keychain).
- Mynds case (Nov 2026 draft) is told in chapters ("01 Name & logo", "02 Brand system", "03 Print", "04 Festival",
  "05 Merch") with `heading` items. Extra block types built for it:
  `{ "type": "tiles", "ratio", "items": [{ "bg", "image", "w", "text"? }] }` — coloured blocks with a centred logo (opener, finale);
  `{ "type": "wordcycle", "words": [{ "word", "bg", "icon" }] }` — "my + stream" wordmark cycler (code kept, REMOVED from the case:
  owner didn't see the point); logo construction drawing /media/mynds/construction-*.svg (black anchors/handles/guides on mint,
  outlines refitted with nodes at extremes; owner picked black over white lines) follows the opener; `{ "type": "swatches", "colors": [{ "name", "hex", "ink"? }] }` — core colours row;
  `{ "type": "mosaic", "tiles": [{ "icon", "bg" }] }` — 4×2 pictogram pattern (m first, all centred one size), icons animate automatically while in view, staggered start;
  `{ "type": "typespec" }` exists but is unused. Logos /media/mynds/logo-*.png and wordmarks wm-*.png are cut from the
  owner's guideline (MyndsGuideline_curves.ai). Owner REJECTED: three plain logo-version tiles and a type specimen
  ("boring"), a logo split with a cursor window and a "Different minds meet." type poster ("horrible"), and the idea
  list (poster generator, wristband switcher, live programme, map, cap with pins, badge…). She wants the identity shown
  in use — strong mockups/visualisations and interactive ideas on the level of the palette — to be found together.
  Print/wayfinding/merch chapters wait for her files. Merch opens with a square row: totes-*.mp4 (her 7 tote designs, 1440² — sizes must be multiples of 16, plus a hairline fix: in seamless rows a
  video is 2px wider with the extra clipped (clip-path) — owner saw a dark line at the video/photo seam that vanished in screenshots — 0.5 s each,
  hard cuts, mynds first, then body→soul; no mind tote) | tote-model-*.jpg (her photo: girl with totes on mint).
  Then a square row: cardbox-*.jpg ("Otázky pro lepší život" question-card box) | cards-*.jpg (card designs on mint, top square crop).
- Gallery item `{ "type": "set", "title", "items": [...] }` → small label + a row (e.g. one ad campaign per book;
  4 per row on desktop, 2 on phones). Used in First Class Social Ads. Items may be .mp4 (silent autoplay loop),
  mixed with images (never two videos side by side; videos within the first 4, i.e. visible without scrolling:
  photo, video, photo, video…). More than 4 items → horizontal scroller: 4 in view (2 on phones),
  round arrows next to the label, drag, swipe (Mozek v menopauze, Kuchařka).
- Gallery item `{ "type": "heading", "title" }` → small chapter label inside a gallery (Space Karlín: "Wayfinding & signage" / "Menus").
  Space Karlín Menus chapter: bar photo (full width), then a row of 3 squares: menu wall close-up, printed CZ/EN
  menus mockup, Christmas menus mockup (owner's AI mockups, Nov 2026). Window photo closes the gallery.
- Gallery item `{ "type": "row", "ratio"?, "items": [{ "src", "pos"? }] }` → side-by-side row that fits the screen height: boxes (ratio, default 4:5; Mynds totes 1:1) capped at
  100svh − 98px, object-fit cover with per-photo focus `pos` (built for Mynds totes, now unused: owner preferred full-width uncropped squares over fitting the screen;
  she rejected side margins). Mynds totes row = plain [square tote, square girl] row.
- `public/sites/ugc-reklamy/`, `public/sites/improovio/` — SingleFile copies of two of her client landing pages built in Lovable
  (projects live in her ex-boss's Lovable account and may vanish). Behaviour restored by an inline <script id=sf-live> (source kept in each file; data part = SF_DATA with FAQ answers,
  creator FAQ/reviews and Improovio Psycholog/AI chat tables taken from the live sites): accordions, tabs (matched by the key after
  "-content-" — saved trigger/panel ids differ), carousels (arrows, swipe, 4 s autoplay, pause on hover), scroll reveal, number counters.
  Creator review avatars = initial letters (real photos weren't saved). Category filter buttons on Improovio are not wired.
  Cleaned: empty script removed, links to *.lovable.app/dev → "#", Lovable badge hidden, noindex. Not linked from the site yet —
  case pages (site-in-browser block) wait for her client/year/role. Screenshots of both also sent to her as a zip.
- `hiddenGallery` — gallery items kept in the data but not shown (First Class: Sebepřijetí set, hidden Nov 2026 until the
  owner adds more design; move it back into `gallery` to show it).
- `titleScript` — optional word after the title in Adobe Handwriting (e.g. la FORMULA + "Christmas").
- `nextProjects` — "You might also like": 3 hand-picked slugs per project, chosen by theme and mood (set for all
  10 in Nov 2026 — update when adding a project). If fewer than 3, it's topped up with the next projects in the list.
- Order of projects in the file = order on the site.

## Links & sharing
- Custom domain: milaparsec.com (Namecheap DNS: 4 A records @ → 185.199.108–111.153, CNAME www → milaparsecc.github.io;
  set in repo Settings → Pages, Nov 30 2026; was Adobe Portfolio before). SITE comes from configure-pages, so redeploy after domain changes.
- `?work=<service slug or its start>` opens that tab on the homepage or /works (e.g. `/?work=social`, `/works?work=packaging`).
- Link previews (Open Graph): `site.json` → `seo.image` (1200×630) for most pages; project pages use `cover`/`thumbnail` (non-GIF) and `tagline`.

## Images
- New images: put files in `public/media/` and reference them as `/media/file.jpg`.
  Compress large photos first (max ~2400px wide, JPEG/WebP).
- Any remote `framerusercontent.com` URL in `src/data` is downloaded into `public/media`
  and committed automatically by the deploy workflow (`scripts/localize-images.mjs`).
  After a deploy, run `git pull` before editing the JSON files.

- When replacing an image, ALWAYS use a new file name (e.g. add a short hash): browsers and GitHub Pages
  cache files by name for a while, so reusing a name makes the change invisible to the owner.

- `site.json` → `cv.enabled: false` hides the CV everywhere (nav, About row, Contact); also remove the PDF if asked to hide it.
  It was hidden 20–24 Nov 2026 and restored; the PDF can always be recovered with `git checkout 281e0d9 -- public/cv/...`.
- CV: `public/cv/Mila-Parsec-Brand-Designer-CV.pdf` (`site.json` → `cv`). Linked in nav (opens new tab), About
  (last row) and Contact. To update: replace the file keep the same name so shared links keep working (GitHub Pages may cache it ~10 min) and bump the date in `cv.label`.

## Workflow
1. Edit files, run `npm run build` to check it builds.
2. Commit to `main` with a short message → GitHub Actions deploys to GitHub Pages automatically (~1–2 min).
3. Tell the owner what changed and where to look.

## Design consistency (check before every change)
- Type scale is defined at the top of `src/styles/global.css` — never introduce new sizes.
  Body text 18px everywhere (incl. hero intro), uppercase UI 16px, labels 14px, project lead 26px Inter.
  Serif (Instrument Serif) only for headings/names — never for running text.
- Spacing: multiples of 4/8; card gaps 20px; page margins 40px (20px on phones).
- Typography: no short words (a, and, of, to, the, I…) hanging at line ends. `scripts/typography.mjs` glues them
  to the next word with &nbsp; in every built page — keep it enabled; check line breaks in screenshots.
- After a change, compare the edited block with the rest of the site (sizes, spacing, colors).
- Running text everywhere: line-height 1.5 + text-wrap: pretty (rule at the end of global.css) — same as the case
  texts; add new text classes there. Headings/labels keep their tighter line-height.

## Hero
- `hero.availability` — "Open to …" text shown as a running line (white strip with hairlines, uppercase 16px, navy accent dot;
  owner dislikes black blocks — keep it light)
  across the bottom of the first screen; links to /contact, pauses on hover; empty string hides it. under the intro (small label with an accent dot). Keep it to one line on phones.
- Homepage section "Expertise" (nav label too) shows `services.json`; its anchor stays `#services`.
- Left half (desktop) / top block (mobile): `hero.video` (+ `videoMobile`, `videoPoster`) if set, else `hero.image`.
  Current reel: 11 works × 0.6 s, 4:5, 1080×1350 (desktop) / 720×900 (mobile), H.264 no audio, built with ffmpeg
  (center 4:5 crops; poster = first frame). Keep desktop under ~4 MB, mobile under ~1.5 MB.

- `hero.intro`: `\n` = forced line break (first sentence on its own line).

## Analytics
- Google Analytics 4: `site.json` → `analytics.gaId` (G-EHQ1K4ZLZ2). Loaded only after the visitor clicks Accept in the
  cookie banner (Layout.astro; choice in localStorage `mp-cookie-consent`; owner wanted it less noticeable → small light pill
  bottom-left, short text, outlined "OK" + faint "No, thanks", no black button); "Cookies" button in the footer reopens it.

## Fonts
- Google Fonts: Instrument Serif, Inter (loaded in `src/layouts/Layout.astro`).
- Adobe Fonts (Adobe Handwriting Ernie for the hero signature): set `fonts.adobeKitId` in `site.json`
  to the owner's Adobe Fonts web project ID. Adobe's terms forbid self-hosting these files —
  always load them via the kit. While the ID is empty, the hero shows the signature PNG instead.
