# TODO — verron.pro superproject

Status: 2026-12-10. This is the single intake point for open work across the six repositories.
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
- [ ] **Fix the future-dated Vermail post.** `_posts/2026-12-14-deriving-conversations-from-broken-chains.md`
  has `date: 2026-12-14 09:00:00`; Jekyll 3 skips zone-less datetimes and future dates. Choose a
  past `YYYY-MM-DD` date and fix the front matter.
- [ ] **Answer the "Questions for Joseph" sections** in the 10 queued `_drafts/` posts (8 files
  still contain the heading). Delete each section before publishing.
- [ ] **Decide standing authorization for Ember/jing-joes posts.** The existing Emberzi posts are
  public, but the skill policy requires explicit per-post authorization; record a standing decision
  or keep holding the four Ember drafts.
- [ ] **Supply CTO-scale facts** (line management above 8–10, P&L/budget/hiring authority, security
  certification or incident outcome, third-party references, and whether to state executive intent)
  for capability-map items 3.6 and 3.12 in `blog/todo.md`.

## Agent-doable now

- [ ] **Core Web Vitals / performance audit** with PageSpeed Insights. Lighthouse accessibility is
      already 100 on all 7 audited URLs; performance has not been measured.
- [ ] **SEO refresh:** pick 3–5 posts, align `<title>`/H1/H2 with a primary long-tail keyword and add
      2–3 descriptive internal links. Tie this to the 17 stale posts in `blog/todo.md` §1.
- [ ] **Keyword research:** identify 5–10 long-tail queries around "java docx library", "apache poi
      alternative", "secure document automation" and "compliant AI generation"; map each to a post.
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
- [ ] **Fix the stale skill policy:** `~/.codebuddy/skills/blog-weekly-update/references/policies.md`
      still says "never name the employer" and forbids EDF/TotalEnergies. Joseph decided on
      2026-12-08 that employer names are public; update the reference before using the skill again.
- [ ] **Refresh `blog/todo.md` §2:** 10 drafts, not 11; the Dec 7/14/21/28 slots have passed. Keep
      this root file as the intake point.
- [ ] **Capability map:** execute `blog/todo.md` §3 items 3.1–3.12, publish `capabilities.md`, add it
      to `llms.txt`, add inbound links from `about.md`/`/career/`, and add `knowsAbout` references.
      Deferred endpoints `skills.json`/`projects.json` (§4.1) stay deferred unless requested.

## Release and dependency work

- [ ] **office-stamper 4.1 release:** add docx4j17 17.3.8 to the v4.1 release notes (PR #823 merged
      2026-12-10; the notes still say 17.0.2), dispatch `release.yml`, build the portable EXE and
      create the GitHub Release on a **new** tag `v4.1.0` (immutable-release rule).
- [ ] **Renovate triage: 34 open PRs** — maven-skin 8, blog 6, asciidoc 10, imageio 10,
      office-stamper 0. Review majors/stale ones rather than bulk-merging: blog Ruby 4, asciidoc
      docx4j 17, imageio engine 3.9 (older than the 4.x line), maven-skin central-publishing 0.12.0.
- [ ] **Optional skin cleanup:** `maven-skin/src/main/resources/css/toc-styles.css` is unlinked
      after decision D2. Removing it from the JAR means a 1.0.17 release and another 16-descriptor
      pin bump; do it only if that churn is acceptable.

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
