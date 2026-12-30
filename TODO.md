# TODO — verron.pro superproject

Status: 2026-12-30. This is the single intake point for open work across the seven repositories.
Sources: `IMPROVEMENT-PLAN.adoc` (closed implementation plan), `blog/todo.md`,
`blog/repo-source-analysis.md`, the retired `blog/action-plan.md` and
`blog/backfill-plan-2026.md`, and the session memories. Closed history stays in those documents;
only actionable items are listed here.

## Blocked on Joseph

- [ ] **Ahrefs Site Audit for all five hosts.** Create five *Domain*-mode projects
  (`verron.pro`, `office-stamper.verron.pro`, `asciidoc.verron.pro`, `imageio.verron.pro`,
  `maven-skin.verron.pro`), connect Google Search Console or supply the four
  `ahrefs_<token>.html` verification files, then start the first crawls. The repository side is
  done (`robots.txt` + sitemaps live on all five hosts). Once files are supplied, the agent adds
  them, deploys and verifies HTTP 200. Record baseline health scores and set monthly-first,
  weekly-later schedules. Source: `IMPROVEMENT-PLAN.adoc` P6-2.
- [x] **Published the Vermail threading post on 2026-12-14** (`2026-12-14-deriving-conversations-from-broken-chains.md`, commit `6df4f82`).
- [x] **Draft review completed 2026-12-13.** Joseph answered every question in the eight surviving
  question-bearing drafts. The two stale June drafts were retired (deleted, uncommitted). Answers
  were applied in place and each "Questions for Joseph" section removed. Schedule: purchase Dec 28,
  installable texts before it, share cards after the Dec 7 mosaic post, Surefire Dec 21, GC sleep
  as Dec 21 backup, Vermail after the Dec 14 threading post; coverage gate and docs-build stay in the
  pool. Key content decisions: refund-uninstall got its own section; the share-card post names the
  rejected options and carries a short `shareImage.ts` excerpt with rounded jank figures; the texts
  post now leads with content-derived versioning and states the id/version rules precisely; the GC
  post drops the nonexistent prequel and ends with the real pool-clearing fix.
- [x] **Standing authorization decided 2026-12-13:** Ember字 posts are authorised for publication
  without per-post approval. Jing Joes partnership posts still require explicit authorisation. Both
  rules are recorded in the `blog-weekly-update` skill policy.
- [ ] **Supply CTO-scale facts** (line management above 8–10, P&L/budget/hiring authority, security
  certification or incident outcome, third-party references, and whether to state executive intent)
  for capability-map items 3.6 and 3.12 in `blog/todo.md`.

## Agent-doable now

- [x] **Core Web Vitals / performance audit (2026-12-27):** PageSpeed Insights API returned HTTP 504
      from this network, so measured lab metrics instead with headless Chrome + PerformanceObserver
      (mobile 390×844 at 4× CPU throttle, desktop 1440×900) on `verron.pro`, two posts and
      `office-stamper.verron.pro`. All in "good" range: LCP 0.70–1.98 s mobile, CLS ≤ 0.0126,
      TBT ≤ 69 ms. Full table in `blog/todo.md` §13. CrUX field data still pending.
- [x] **SEO refresh (2026-12-27):** refreshed 5 posts (compliant AI generation, secure document
      automation, CLI DOCX debugging, docx4j-free Java DOCX library, 4.0 migration): keyword-aligned
      titles/H1/H2 and descriptions, 3 descriptive internal links each plus docs deep links. All
      rendered `<title>` values ≤ 70 chars, all internal links resolve in `_site`. Details in
      `blog/todo.md` §13.
- [x] **Keyword research (2026-12-27):** 10 long-tail query hypotheses mapped to specific posts in
      `blog/todo.md` §13, across "java docx library", "apache poi alternative", "secure document
      automation" and "compliant AI generation". "Apache POI alternative" is recorded as a content
      gap (no existing post mentions POI) rather than a misleading retitle; validate with Search
      Console / Ahrefs once available.
- [ ] **Content decisions:** draft or retire the AI-crossover pillar post and the Caring Coder
      manifesto proposed in `action-plan.md`; include the prompt → JSON → office-stamper → validated
      `.docx` demo and deep links to `office-stamper.verron.pro`.
- [ ] **Docs-site footer line:** "Handcrafted with care by Joseph Verron. Read the stories behind
      the code on verron.pro." on every Maven-site page (skin template or `<custom>`), and a
      "Documented with Care at verron.pro" badge in `office-stamper/README.adoc`. Neither exists yet.
- [ ] **Walking-skeleton demo:** a static `demo.html` showing "Prompt in → .docx out".
- [ ] **Off-site outreach (opt-in):** three expert Stack Overflow answers, one value-first r/java
      case study, a DZone/InfoQ pitch, and a canonical Medium cross-post.
- [ ] **Downloadable "CISO's Checklist for Secure AI Document Generation" PDF and a 3-minute
      video** for LinkedIn/YouTube; email gating needs an external service.
- [ ] **Measurement rhythm:** a simple rank/impressions/clicks dashboard (Ahrefs can supply this),
      a weekly 30-minute maintenance slot, and Search Console verification of traffic between
      `verron.pro` and `office-stamper.verron.pro`.
- [x] **Fixed the stale skill policy (2026-12-13):** `policies.md` now records that employer names
      are public since 2026-12-08 and that Ember字 is standing-authorised.
- [x] **Refresh `blog/todo.md` §2 (2026-12-27):** updated to 9 drafts after the pruning pass and
      lists the Dec 7/14/21 posts plus the Dec 28 gates post prepared in `_posts/`. Now 15 drafts,
      including six `gate-*.md` deep dives organised by gate type rather than by stack. This root
      file stays the intake point.
- [ ] **Capability map:** execute `blog/todo.md` §3 items 3.1–3.12, publish `capabilities.md`, add it
      to `llms.txt`, add inbound links from `about.md`/`/career/`, and add `knowsAbout` references.
      Deferred endpoints `skills.json`/`projects.json` (§4.1) stay deferred unless requested.

- [ ] **Explore a traceable Maven skill.** Joseph is open to it after the docs-build article; the
      skill would record the Maven site/javadoc failure modes (reportSet union merge, module path
      for test-javadoc, CodeRay `<asciidoc>` wrapper) with the exact commits so they can be looked
      up again. Scope and format not yet decided.

## Blog follow-ups (Jekyll 4.4 / Ruby 4.0, unlocked 2026-12-30)

All items below were blocked by the `github-pages` gem's Jekyll 3.10 pin / plugin whitelist until
`blog` commit `0e8023a`. None are scheduled; pick as worthwhile.

- [x] **Build-speed baseline and incremental loop (2026-12-30).** Measured on Ruby 3.4.8 with
      the lockfile gems: full build 9.1s, warm `--incremental` 3.4s (~2.7× faster); profile shows
      `sitemap.xml` (3.0s) and `feed.xml` (0.5s) dominate incremental render. `_config.yml` keeps
      incremental off so CI always produces a complete site; use `--incremental --profile` locally.
      `liquid-c` skipped (native extension not worth the risk on Ruby 4.0).
- [x] **Per-tag / category landing pages (2026-12-30).** Added a custom Jekyll generator
      `_plugins/topic_archives.rb` (no gem: `jekyll-archives` would also emit ~130 single-post tag
      pages) generating 60 tag pages (≥2 posts), 17 category pages, plus `/tags/` and
      `/categories/` indexes with two new layouts (`_layouts/topic.html`, `_layouts/topics.html`).
      79 new pages, all in `sitemap.xml`; `/archive.html` links to both indexes. Built and link
      checked.
- [x] **Diagram-as-code fences (2026-12-30, already implemented).** The blog already renders
      ` ```mermaid `, ` ```plantuml ` and ` ```dot ` fences client-side through the shared
      `assets/js/diagrams.js` (with lazily loaded Mermaid/PlantUML/Viz assets); verified the
      rendered pages emit `language-mermaid`/`language-plantuml` blocks and load the scripts. No
      build-time plugin needed.
- [x] **JSON/LLM data files (2026-12-30, already generated).** `profile.json`, `career.json`,
      `resume.json`, `cv.json` are Liquid-rendered from `_data/career.yml` via
      `_includes/profile-json.liquid`; `search.json` is a Liquid template over `site.posts`;
      `llms.txt` is a curated index. No plugin needed.
- [x] **Link checking (2026-12-30).** `career-timeline.html` is included only once, so
      `jekyll-include-cache` was skipped. Added stdlib-only `scripts/check_links.rb` (ignores
      external URLs and `<script>`/`<style>` bodies, resolves pretty URLs and anchors) and wired it
      into `.github/workflows/jekyll.yml` after the build; passes on 184 HTML pages, 0 broken
      internal links.
- [x] **Template hygiene (2026-12-30).** Enabled `liquid.strict_filters` in `_config.yml`; full
      `strict_variables` fails on optional `_data/career.yml` keys and would require rewriting
      several conditionals, so it was left off. Added front matter defaults (`title`,
      `description`, `image`, `toc`, `aside.toc`) and a 404 title; the first strict run caught a
      real bug: `about.md` used `{{ site.base_url }}` (undefined) instead of `{{ site.url }}`.
- [x] **PR preview builds (2026-12-30).** `.github/workflows/jekyll.yml` now also triggers on
      `pull_request`: the build job runs Jekyll + link check on PRs (deploy and IndexNow are
      skipped on PRs), with per-ref concurrency groups so PR builds don't block the main deploy.
      No preview URL deployment (would need extra hosting).
- [x] **Independent gem upgrades (2026-12-30).** Bumped Rouge 3.30.0 → 4.7.0 (`Gemfile.lock`) and
      verified build + link check; `BUNDLED WITH` kept at 4.0.20 for CI. Renovate can now upgrade
      kramdown extensions, `jekyll-feed` and `jekyll-sitemap` independently.
- [ ] **Revisit Ruby 4.1** once `protocolbuffers/protobuf#30941` ships (the `rb_len_t` ABI fix for
      `google-protobuf`, which `sass-embedded` needs); checked 2026-12-30: PR still closed
      unmerged and google-protobuf 4.37.1 is the latest stable. Then bump CI `ruby-version` from
      `'4.0'` and drop the workaround comment in `.github/workflows/jekyll.yml`.

## Site design & UX improvements (2026-12-24 review)

Baseline for later sessions — measured live in Chromium at 1440×900 (dark theme is the OS default;
light theme also checked), plus mobile at 390×844 and 599×849, using the `design-taste` site-review
metric formula and its 147-site `benchmarks.csv`. No files were changed by the review.

| | `verron.pro` | `office-stamper.verron.pro` | Target |
|---|---|---|---|
| Metric score (45%) | **94.4** | **88.8** dark / 92.5 light | — |
| Sub-scores: colour / type / consistency / hierarchy / accessibility | 100 / 100 / 100 / **62.5** / 100 | 85 / 88 / 100 / **70** / 100 | — |
| Visual score (55%, judgment) | **60** | **60** | — |
| Total (≈ rank /147) | **75.5** (#31) | **73.0** (#45) | Software/Cloud mean 61.6 |
| Colours (text+bg+border) | 7 | 15 dark / 13 light | ≤15 ✅ |
| Font families / sizes ≥2× / weights | 2 / 6 / 2 | 3 (monospace functional) / 4 / 3 | ≤2 / ≤7 / ≤3 |
| Radii / shadows / gradients | 2 / 0 / 0 | 2 / 0 / 0 | ≤3 / ≤1 / ≤1 |
| Hero headline / body / ratio | **24px** / 16px / **1.5** | **32px** / 16px / **2.0** | ≥56px / ≥16px / ≥3.5 ⚠️ |
| Body contrast / text below AA | 12.68 / 0% | 14.04 dark, 10.95 light / 0% | ≥12 / 0% ✅ |
| Container width | 1152px (`80vw`) | 1200px | ~1200px |

**Rationale for the whole effort:** token discipline is already #1/#2 in the 147-site benchmark set
(IBM 81.7 has 17 colours and a 53.6px hero; Robinhood 85.7 has 12 colours and a 72px hero; SpaceX
89.1 has 9 colours and a 60px hero). The entire visual gap is hierarchy and focal point, not palette
hygiene. Keep the shared `tokens.css` (`maven-skin/src/main/resources/css/tokens.css`, unpacked into
`blog/assets/css/generated/css/tokens.css`): CRT green `--cc-primary` on Solarized cream/dark,
AA-verified contrast (lowest body pair 4.65:1), zero shadows/gradients, light/dark toggle, skip
links, print styles, code-copy buttons, diagram zoom. **Do not add colours, gradients, shadows, or a
second display font.**

### P0 — usability / correctness

- [x] **Docs-site navigation is unreachable on mobile.** *(Done 2026-12-24 in maven-skin
      1.0.17-SNAPSHOT; goes live once 1.0.17 is released and consumer skin pins bump from 1.0.16.)*
      Wrapped the sidebar contents in `<details class="sidebar-drawer">` in
      `maven-skin/src/main/resources/META-INF/maven/site.vm` with summary "Documentation menu".
      Desktop keeps the old layout via `display: contents` + hidden summary; at `≤800px`
      `.home-sidebar { order: -1 }` puts a 44px+ collapse toggle above the article, collapsed by
      default, and a delegated click handler closes it after tapping a link/TOC entry. Verified on
      the locally rendered maven-skin site (390×844: toggle at y=57, article at y=119, TOC/menus/
      search inside; 1440×900: summary hidden, sidebar right column unchanged).
      *Original finding:* at 599px `.home-sidebar` started at `y=3179`, below 3,134px of README;
      `.site-header__nav` had only `Blog` and `GitHub`.
- [x] **Fix stale and contradictory onboarding content on `office-stamper.verron.pro`.**
      *(Done 2026-12-24; deploys with the next Pages run.)* Rewrote "Add the dependency" in
      `office-stamper/src/site/asciidoc/getting-started.adoc` to
      `pro.verron.office-stamper:officestamper-docx4j11:4.0` with the `officestamper-docx4j17`
      alternative and no manual docx4j coordinates. Replaced the 404 `{docs}/asciidoc` bullet in
      `office-stamper/README.adoc` with a "Related project" entry pointing at
      `https://asciidoc.verron.pro`. Verified by `mvn -N clean site`: no `11.5.13`/`3.5` coordinates
      remain and `index.html` links the new host.
      *Original finding:* getting-started still said `engine` 3.5 + `docx4j 11.5.13`; AsciiDoc link
      returned 404.
- [x] **Make the `verron.pro` analytics-consent overlay less intrusive.** *(Done 2026-12-24 in
      maven-skin 1.0.17-SNAPSHOT + blog `assets/css/stylesheet.css`; the blog's generated consent
      CSS/JS are unpacked from the pinned skin at build time, so the visible change lands with the
      maven-skin 1.0.17 release + `blog/pom.xml` `maven-skin.version` bump to 1.0.17.)* Reworked
      `maven-skin/src/main/resources/css/analytics-consent.css` (mirrored to
      `blog/assets/css/generated/css/analytics-consent.css` for local testing): zero radius/shadow,
      compact padding, desktop single-row flex layout (measured 61px tall), mobile stacked layout
      (measured 95px at 390×844, still lifted above the 64px bottom nav via blog stylesheet), primary
      button changed from solid `--cc-primary` to a quiet `--cc-primary-10` tint with
      `--cc-primary-text`, and the mobile "Privacy settings" trigger moved into page flow
      (`position: static`) so it no longer floats over prose. Shortened the banner copy in
      `maven-skin/src/main/resources/js/analytics-consent.js` ("Help us see which pages are useful.
      No script loads until you choose.") and synced the blog generated copy. Verified local blog at
      390×844 and 1440×900: banner 95px/61px, accept → `{"ga":false,"ahrefs":false}` stored, shell
      hidden, trigger in flow at the page bottom.
      *Original finding:* banner covered ~⅓ of the mobile fold, loud `#00D100` primary button
      (`analytics-consent.css:65-68`), trigger floated at 72px over prose
      (`blog/assets/css/stylesheet.css:341-344`).

### P1 — hierarchy and polish

- [x] **Add an editorial masthead to the `verron.pro` homepage.** *(Done 2026-12-24 in
      `blog/_layouts/home.html` + `blog/assets/css/stylesheet.css`.)* Replaced the hidden `h1`
      with a visible, left-aligned, boxless `.masthead`: `h1` 56px/700, `-0.02em` (32px/700 at
      ≤800px), an 18px `--cc-muted` lead ("Engineering practices, docs-as-code, and maintainable
      tooling.") capped at 68ch, and a 14px link row to GitHub / Projects / About (links use
      `--cc-primary-text` with a `--cc-primary` underline). Measured at 1440×900: masthead 194px
      tall starting y=44, `h1` 56px/700, lead 18px, one font family (`system-ui`), hero/body
      ratio 3.5. Deliberately did **not** restore the removed `hero.html` + three service cards.
      *Original finding:* `blog/_layouts/home.html:4` had only a visually hidden `h1`, first
      visible heading `h2 Latest posts` 24px, ratio 1.5.
- [x] **Give the `verron.pro` post list rhythm.** *(Done 2026-12-24 in `home.html` +
      `stylesheet.css`.)* First post is `.post-card--featured`: 2px `--cc-primary` top rule,
      transparent background, 32px/700 title, 40px top space. The remaining nine are borderless
      rows with a 1px `--cc-border` top rule and 24px/650 titles (titles in `--cc-text`, hover
      `--cc-primary-text` underlined); excerpts capped at 68ch; visible tags capped at 3 per card
      (`.post-card .tag:nth-of-type(n+4) { display: none }`, measured 3 of 5 on the first post);
      sidebar tag cloud unchanged. Title size is 24px rather than the originally proposed 20px so
      the page stays on the consolidated 6-tier scale (see next item).
- [x] **Consolidate the type scale and restrain the accent.** *(Done 2026-12-24 across
      `tokens.css`, `maven-skin/src/main/resources/css/stylesheet.css`, `analytics-consent.css`,
      blog `stylesheet.css`.)* Named tokens `--cc-type--1/-0/1..5` = 12/14/16/18/24/32/56px and
      `--cc-space-1..5`; unified headings to `font-family: inherit` with the body stack (blog
      measured family count = **1**, `system-ui`); `h1/h2/h3` mapped to 32/24/18px (docs `h1`
      56px on landing), sidebar `.card h3` 18px/650, consent trigger `.875rem`; blog text now
      resolves to exactly **7 sizes** (12/14/16/18/24/32/56) with zero off-scale culprits.
      Accent reserved: post titles use `--cc-text` (hover `--cc-primary-text`), tags keep the
      text-safe `--cc-primary-text` on `--cc-primary-10`, docs badges are grayscale at 12px meta
      size. *Note:* blog generated tokens/consent are unpacked from the pinned skin, so the
      visible token polish lands with maven-skin 1.0.17 + blog pin bump; fallbacks keep the blog
      type scale working under 1.0.16 already.
- [x] **Give `office-stamper.verron.pro` a real landing page.** *(Done 2026-12-24.)* Rewrote
      `office-stamper/src/site/asciidoc/index.adoc`: `h1` 56px/700 (32px on mobile), one 18px
      muted value proposition (5.45:1 light / 7.43:1 dark), "Get started" primary button
      (solid `--cc-primary`, 5.28:1 light / 9.03:1 dark) and "4.0 release notes" secondary link
      (44px targets, stacked full-width at 390×844), three badges demoted to an 18px-tall
      grayscale row below (12px meta, 75% opacity, colour on hover/focus), then "What it does"
      and an "Explore the documentation" link list. Self-referential README sections moved to new
      `office-stamper/src/site/asciidoc/about.adoc` (modules, what's new, sample code, who uses
      it, author, contributing, MIT license) with an "About" item added to the Office-stamper
      menu in `src/site/site.xml`. Because Doxia drops raw-HTML passthrough blocks and AsciiDoc
      role classes, styling is scoped by a `layout-landing` body class emitted from `site.vm`
      only for `$project.artifactId == "office-stamper"` and the root
      `src/site/asciidoc/index.adoc`, with structural selectors in the skin stylesheet. Measured:
      single `h1`, no horizontal overflow, sidebar drawer closed above the hero on mobile.
      *Note:* the body class and landing CSS ship in maven-skin 1.0.17; office-stamper pins stay
      at 1.0.16 until release (temporary 1.0.17-SNAPSHOT build was used for verification).
- [x] **Polish the `verron.pro` mobile bottom navigation bar.** *(Done 2026-12-24 in
      `blog/_layouts/default.html` + `stylesheet.css`.)* Replaced the emoji with five inline
      24×24 monochrome SVGs (`fill="none" stroke="currentColor" stroke-width="1.75"`,
      `aria-hidden="true"`); added `aria-current="page"` on the active item; labels 12px
      (`--cc-type--1`); active state `background: --cc-primary-10; box-shadow: inset 0 2px 0
      --cc-primary; color: --cc-primary-text`; added `:focus-visible { outline: 3px solid
      --cc-primary; outline-offset: -3px }` and `:active { background: --cc-primary-10 }`.
      Measured 390×844: bar 65px fixed at y=779, 5 items 78×64px, icons 24×24 with
      `currentColor` stroke, labels 12px, zero emoji, "Home" carries `aria-current="page"` and
      the tint/inset rule; no horizontal overflow, body padding-bottom 64px. Accessibility
      rationale unchanged from the finding below.
- [x] **Unify container width across the two sites.** *(Done 2026-12-24.)* Added
      `--cc-container: min(1200px, 100% - 3rem)` to shared `tokens.css`; blog
      `.container-wide` and skin `.container-wide` both use `var(--cc-container, min(1200px,
      100% - 3rem))`. Measured at 1440×900: both sites resolve to a 1200px container (blog was
      1152px).

### P2 — refinement

- [x] **Touch targets and focus states on the docs skin.** *(Done 2026-12-24 in
      `maven-skin/src/main/resources/css/stylesheet.css`.)* Added a global
      `a:focus-visible { outline: 3px solid var(--cc-primary); outline-offset: 2px }` plus a
      nav-link focus ring, and moved a `@media (pointer: coarse)` block to the end of the
      stylesheet so it overrides component `min-height` (the original `.toc-link { min-height:
      24px }` base rule was winning on source order): `.site-header__nav a, .theme-toggle,
      .copy-code, .sidebar-nav a, .toc-link` get `display: inline-flex` with `min-width/height:
      44px`, and `.search-card input[type='search']` gets `min-height: 44px`. Measured under
      `Emulation.setTouchEmulationEnabled` at 390×844 (`pointer: coarse` true): header nav links
      44×44, theme toggle 44×44, copy button 44×44, sidebar nav links 51×44, TOC links 90×44;
      desktop hover/focus unchanged. *Original finding:* `.site-header__nav a` 29px tall,
      `.copy-code` ~24px tall; WCAG 2.2 target size and the 44px touch floor.
- [x] **Clean the docs sidebar heading outline.** *(Done 2026-12-24 in `site-macros.vm`,
      `toc-macros.vm`, `toc-generator.js`.)* Every sidebar menu title (main menu, ecosystem card,
      search-card label, "Project" meta card, TOC title, and both JS-generated TOC titles) is now
      `<p class="sidebar-menu__title">` (or `<p class="toc-title sidebar-menu__title">`), styled
      with the same `.card h3, .sidebar-menu__title` typography instead of `.sidebar-menu h3`.
      Measured: sidebar `h3` count 0 on the root landing, module landing, engine docs and
      maven-skin docs pages; `.sidebar-menu__title` count 5–7; article `<h3>` headings untouched.
      *Original finding:* menu `<h3>`s preceded the article `<h2>` in DOM order, so screen-reader
      heading navigation started with sidebar labels.
- [x] **Use the existing table tokens in the blog stylesheet.** *(Done 2026-12-24 in
      `blog/assets/css/stylesheet.css`.)* `thead th` now uses
      `background: var(--cc-table-header-bg)` and `tbody tr:nth-child(even)` uses
      `background: var(--cc-table-stripe-bg)`; the hardcoded `rgba(17,24,39,.04/.02)` values and
      the `prefers-color-scheme: dark` override block (which referenced the removed
      `--cc-tbl-header-bg` / `--cc-tbl-even-bg` names) are gone. One token source of truth for
      light and dark tables. Also removed the dead `--cc-tbl-header-bg` / `--cc-tbl-even-bg`
      declarations from `tokens.css`.
- [x] **Theme the browser surfaces.** *(Done 2026-12-24 across both skins.)* Added `::selection {
      `background: var(--cc-primary-10); color: inherit; }` and `a:focus-visible` rings to
      `maven-skin` and blog stylesheets. `meta[name="theme-color"]` is emitted from the skin's
      existing `openGraph()` macro with its light default changed from brand green `#007800` to
      the light background token `#fdf6e3` (still overridable via `<themeColor>` in `site.xml`,
      documented in `installation.adoc`); a post-meta script records the light value in
      `data-light` and switches to the dark background `#121212` when dark is active, and both
      theme toggles keep the meta in sync. The blog's `default.html` has the same meta default +
      toggle sync. Measured: light `#fdf6e3` / dark `#121212` on office-stamper, maven-skin and
      blog; toggling flips the meta; computed `::selection` background
      `rgba(0,120,0,.1)` light / `rgba(0,209,0,.1)` dark. *Original finding:* unstyled browser
      chrome is a visible craft tell.
- [x] **`toc-styles.css` unlinked / removed.** *(Done 2026-12-24 in the 1.0.17 line.)* Deleted
      `maven-skin/src/main/resources/css/toc-styles.css`; `toc.adoc` and `toc-example.html` now
      reference `stylesheet.css`; the bundle-size table row was dropped. Verified the installed
      jar and every built `target/site/css/` contain no `toc-styles.css`. Tracked with the
      "Optional skin cleanup" decision above.
- [x] **Optional signature element.** *(Done 2026-12-24.)* Added a 2px `--cc-primary` top rule on
      `.site-header` in both the Maven skin and blog stylesheets, `text-wrap: balance` on the
      landing/masthead `h1`; no new colours, gradients or shadows. Measured: header computes a
      2px solid primary top border (appears as 1.714px under the preview browser's zoom), green
      in both light (`rgb(0,120,0)`) and dark (`rgb(0,209,0)`) themes.

### Shared token plan (no new colours)

```css
:root {
  --cc-type--1: .875rem;   /* 14px meta */
  --cc-type-0:  1rem;      /* 16px body */
  --cc-type-1:  1.125rem;  /* 18px lead */
  --cc-type-2:  1.5rem;    /* 24px h2 */
  --cc-type-3:  2rem;      /* 32px featured / h3 */
  --cc-type-4:  3.5rem;    /* 56px masthead */
  --cc-container: min(1200px, 100% - 3rem);
  --cc-measure: 68ch;
  --cc-space-1: .5rem; --cc-space-2: 1rem; --cc-space-3: 1.5rem;
  --cc-space-4: 2.5rem; --cc-space-5: 4rem;
}
::selection { background: var(--cc-primary-10); color: inherit; }
```

| Area | Now | Proposal |
|---|---|---|
| Blog masthead | hidden `h1`; 24px "Latest posts" | visible `56px/700, -0.02em` + `18px` muted lead |
| First post | 17.6px title in bordered card | `32px/700`, 2px green top rule, no box |
| Other posts | 10 identical bordered cards | borderless rows, 1px rules, 20px titles, ≤3 tags |
| Docs hero | 32px + 3 CI badges | `56px/700` + 18px lead + "Get started" CTA; badges demoted |
| Mobile bottom nav | 64px bar, 5 × 78×64px targets, emoji with tofu Contact icon, no active state, 11.2px labels | same layout/tokens, 5 monochrome 24px SVGs, `aria-current` + 2px green top rule, 12px labels, consent trigger moved out of prose |
| Mobile docs nav | sidebar at y=3179 | top-of-`#main` `<details>` drawer |
| Consent | ~⅓ mobile fold, loud green CTA | ≤96px bar, equal-weight token-styled buttons |

**Expected gain (estimates):** `verron.pro` hierarchy 62.5→100 ⇒ metric 94.4→100; visual
60→~77 ⇒ total **~87** (top ~10/147). `office-stamper` hierarchy 70→100, typography 88→100 ⇒
metric ~96; visual 60→~75 ⇒ total **~85** (top ~15/147).

**Recommended order (return on effort):** (1) P0 docs mobile nav + stale 3.5 coordinates + 404
link; (2) shared tokens/type scale + unified container; (3) blog editorial masthead + featured first
post; (4) real `index.adoc` landing; (5) bottom-nav SVG/active-state patch + consent polish; (6)
P2 items. Re-measure with the same `design-taste` `review_site.py` formula after step 2 and step 5.

## Vermail (`mail` submodule)

`mail/docs/discussions/open-questions.md` is the authoritative backlog; `next-steps.md` is the
handoff. Recovered 2026-12-12 from the 2026-11-29–12-06 `D:\mail` session.

- [ ] **Persist split/merge overrides.** `ConversationOverrides` is in-memory only; store local,
  reversible pins beside (never inside) the mail store and load them at derivation time.
- [ ] **Add split/merge override UI** after persistence; feed decisions through
  `ConversationPreviewModel`.
- [ ] **Probe `X-GM-THRID` precedence** on Gmail and record the ruling; the provider-thread-id rule
  stays tagged until then.
- [ ] **Build the richer conversation view**: thread structure, participant state, audience
  dividers, quote collapse and forward cards.

## Release and dependency work

- [ ] **office-stamper 4.1 release — deferred 2026-12-12 until more features land.** When it is
      picked up: add docx4j17 17.3.8 to the v4.1 release notes (PR #823 merged 2026-12-10; the notes
      still say 17.0.2), dispatch `release.yml`, build the portable EXE and create the GitHub Release
      on a **new** tag `v4.1.0` (immutable-release rule).
- [x] **Renovate triage (2026-12-12):** 38 PRs initially open across all seven repos (plus 4 more
      opened mid-session); 39 merged (33 via GitHub merge commits, 6 via signed local merges to
      bypass the OAuth `workflow`-scope limit),
      2 onboarding PRs handled (attribution merged, superproject closed), and 4 majors/stale PRs
      decided. `asciidoc#13` closed → split already implemented under ADR 002 (see below); `imageio#24`
      closed → replaced by engine 4.0 PR `imageio#35`; `blog#37` security fix merged with regenerated
      lockfile; `blog#25` Ruby 4 analysed → close (infeasible on Jekyll 3; see Ruby 4 note below).
- [x] **asciidoc docx4j 11/17 provider split:** already implemented under ADR 002 (accepted
      2026-11-27): converter sources live in `asciidoc-docx-sources` and are compiled into
      `asciidoc-docx` (docx4j 11) and `asciidoc-docx17` (docx4j 17). `asciidoc#13` (raw 11→17 pin
      bump) was closed because this split is the correct design; the docx4j17 bump to 17.3.8
      shipped in PR #39 (merged 2026-12-12, merge commit `6162a6a`, both CI legs green).
- [x] **imageio engine 4.0 bump:** `imageio#24` (3.6→3.9) closed as obsolete; replaced by PR
      `imageio#35` bumping engine 3.6→4.0. Required real test-source migration: add
      `officestamper-docx4j11` provider, `docxPackageStamper`→`docxStamper`, wrap/unwrap via
      `DocxDocument`, and switch `standard()` to the provider's config so image resolvers register.
      Full `mvn test` green, 16 tests across 4 modules.
- [x] **blog Ruby 4 migration (2026-12-30):** dropped the `github-pages` gem (which pinned Jekyll
      3.10 / Liquid 4.0.4) and declared Jekyll 4.4.1 directly; CI moved from Ruby 3.4.13 to Ruby
      4.0 (`blog` commit `0e8023a`, signed, deploy run 52669511514 green). `bigdecimal` and
      `logger` are explicit Gemfile deps because Liquid 4.0.4 requires `bigdecimal` without
      declaring it and Ruby 4 demoted them from default gems; `BUNDLED WITH` is 4.0.20. Jekyll 4
      changes handled: `{{ site.baseurl }}{% post_url %}` in
      `_posts/2026-04-05-office-stamper-v3-3-svg-support.md` lost its redundant prefix, and
      `_config.yml`'s exclude note now reflects Jekyll 4's merge with default excludes. Ruby **4.1**
      is still blocked: `google-protobuf 4.37.1` (via `sass-embedded`) fails to compile against
      `rb_len_t` — revisit when `protocolbuffers/protobuf#30941` ships.
- [x] **maven-skin 1.0.17 released 2026-12-24.** Release commit `e492851` (from the release
      workflow) is tagged `v1.0.17` and pushed; signed `bb5926e` bumped main to
      `1.0.18-SNAPSHOT`. Release friction: the workflow's publish run timed out after 30 min while
      Central kept deployment `5a3264c7-81d9-43e6-a773-2a81fd2a9a54` in `PUBLISHING` (~45 min) with
      the warning *"Your organization Verron has exceeded its monthly Release Count publishing
      limit. Publishing is blocked until your usage resets on January 1, 2027."* (Maven Central
      Publishing Limits, in effect since 2026-10-01; December counted 6 releases: office-stamper 4.0,
      maven-skin 1.0.13–1.0.16, attribution-maven-plugin 1.0.0.) The deployment still published at
      ~09:08Z (`repo1` jar/pom/asc HTTP 200; `maven-metadata.xml` latest/release 1.0.17). Gotchas
      learned: the status API is `POST /api/v1/publisher/status?id=` (a GET returns HTTP 500
      "Internal Server Error" even for already-published deployments); use
      `GET /api/v1/publisher/deployments` to inspect states; when the workflow fails after commit,
      no tag or next-SNAPSHOT bump is pushed, so finish with
      `git tag -a v1.0.17 -m "Release v1.0.17" e492851 && git push origin v1.0.17`, then
      `mvn org.codehaus.mojo:versions-maven-plugin:2.25.1:set -DnextSnapshot=true
      -DnextSnapshotIndexToIncrement=3 -DgenerateBackupPoms=false` + signed
      `chore: bump to 1.0.18-SNAPSHOT`. Org Verron is over the monthly release-count limit: keep
      new releases minimal until the 2027-01-01 reset (or request an exemption at
      `central-support@sonatype.com`).
- [x] **Central Portal SNAPSHOTs enabled and verified (2026-12-27).** Joseph enabled SNAPSHOTs
      and Insights for all four namespaces (`pro.verron`, `pro.verron.asciidoc`,
      `pro.verron.imageio`, `pro.verron.maven`) in Central Portal. CI publishes `-SNAPSHOT`
      builds to `https://central.sonatype.com/repository/maven-snapshots/` on every main push,
      and `release.yml` has a `test_release_only` switch (snapshot deploy + local
      `-DskipUpload=true` release-bundle staging, zero quota) in maven-skin, office-stamper
      (PR #844), asciidoc, imageio and attribution-maven-plugin. Verified 2026-12-27: all five
      `test_release_only=true` runs green (`bundle-check` + `snapshot` success, `publish`
      skipped), fresh `<timestamp>` in each snapshot `maven-metadata.xml`, and `repo1` still
      reports `<latest>1.0.17</latest>` — zero release quota consumed. Routine: dispatch
      `release.yml` with `test_release_only=true` before a release, then unchecked once a month
      per project.
- [x] **Optional skin cleanup:** *(Done 2026-12-24 in the 1.0.17 line.)*
      `maven-skin/src/main/resources/css/toc-styles.css` is deleted from the jar; all
      references (`toc.adoc`, `toc-example.html`) point at `stylesheet.css` and the bundle-size
      row is removed. Consumer pins bumped to 1.0.17: office-stamper 6 descriptors merged in PR
      #843 (`f3541202`), asciidoc 7 (`1d3c301`), imageio 5 (`ecdb239`), blog 1 (`c2e2230`). All
      Pages/CI deploys green; live verified: office-stamper root `layout-doc layout-landing`, module
      pages (`engine/`, `cli/`, `excel-context/`, `utils/`) `layout-landing--module`, docs sites
      serve the updated skin CSS (coarse-pointer/selection/table tokens, no `toc-styles.css`),
      `theme-color` `#fdf6e3`.
- [x] ~~**Renovate triage: 34 open PRs**~~ — superseded by the completed 2026-12-12 triage above.

## Retained tooling (do not remove)

- `scripts/main-contributors.sh` and `scripts/original-version.sh` were used to update the
  contributor and original-version attributions in the office-stamper Javadoc. They are legacy
  tools, not dead code. Both assume `./src` relative to the current directory, so run them from
  the relevant `office-stamper` module; `original-version.sh` also needs `xmlstarlet`, which is
  not currently on PATH. If attribution regeneration becomes necessary, document the exact
  invocation in `scripts/` before relying on them again.

## Proposals awaiting approval (not done)

- [ ] Archive or delete `IMPROVEMENT-PLAN.adoc` now that all phases are closed and its only open
      item is captured above. It is currently kept as the historical evidence record.
- [ ] If the raw interview anchors formerly in `backfill-plan-2026.md` are still wanted, move them
      to a private note; the published posts are now the source of truth.

## Removed as redundant (2026-12-10)

- `blog/action-plan.md` — undated 4-week marketing sprint; every live item is represented above and
  the rest is superseded by `blog/todo.md` and `blog/repo-source-analysis.md`.
- `blog/backfill-plan-2026.md` — the 24-slot backfill is complete and its employer-anonymisation
  decision was reversed on 2026-12-08. Published posts carry the decisions.
