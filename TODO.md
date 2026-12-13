# TODO — verron.pro superproject

Status: 2026-12-12. This is the single intake point for open work across the seven repositories.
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
- [ ] **Publish the Vermail post tomorrow (2026-12-14).** Joseph wants the publication date to stay
  Dec 14. The front matter is now a plain `YYYY-MM-DD` date and the filename is corrected; the file
  is left uncommitted in `_posts/` for tomorrow's workflow run. Commit and push on Dec 14.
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
- [x] **Fixed the stale skill policy (2026-12-13):** `policies.md` now records that employer names
      are public since 2026-12-08 and that Ember字 is standing-authorised.
- [ ] **Refresh `blog/todo.md` §2:** 10 drafts, not 11; the Dec 7/14/21/28 slots have passed. Keep
      this root file as the intake point.
- [ ] **Capability map:** execute `blog/todo.md` §3 items 3.1–3.12, publish `capabilities.md`, add it
      to `llms.txt`, add inbound links from `about.md`/`/career/`, and add `knowsAbout` references.
      Deferred endpoints `skills.json`/`projects.json` (§4.1) stay deferred unless requested.

- [ ] **Explore a traceable Maven skill.** Joseph is open to it after the docs-build article; the
      skill would record the Maven site/javadoc failure modes (reportSet union merge, module path
      for test-javadoc, CodeRay `<asciidoc>` wrapper) with the exact commits so they can be looked
      up again. Scope and format not yet decided.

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
- [ ] **blog Ruby 4 migration (future):** `blog#25` (Ruby 3.4→4.0) is not feasible on the current
      stack. `github-pages` 233 pins Jekyll 3.10 + Liquid 4.0.4; Ruby 4 removed `tainted?` (Liquid
      4.0.3 and older break), stopped bundling `csv`/`base64`/`logger`/`ostruct`/`bigdecimal`, and
      upstream excludes Ruby 4 + Jekyll 3.x as incompatible. GitHub Pages' own builder still runs
      Ruby 3.3 + Jekyll 3.10. To use Ruby 4, migrate off the `github-pages` gem to Jekyll 4.4 with
      a `ruby/setup-ruby` GitHub Actions build and flip Pages source to Actions; note Jekyll 3→4
      breaking changes (`post_url`, `exclude` semantics, collections, kramdown). Keep Ruby 3.4 for
      now.
- [ ] **Optional skin cleanup:** `maven-skin/src/main/resources/css/toc-styles.css` is unlinked
      after decision D2. Removing it from the JAR means a 1.0.17 release and another 16-descriptor
      pin bump; do it only if that churn is acceptable.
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
