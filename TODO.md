# TODO — verron.pro superproject

Status: 2026-12-30. This is the single intake point for open work across the repositories.
Open items only: completed records live in git history and session memories; `blog/todo.md` holds
editorial state. Detail for finished work stays in the commits named in the session histories.

## Blocked on Joseph

- [ ] **Ahrefs Site Audit for all five hosts.** Create five *Domain*-mode projects
  (`verron.pro`, `office-stamper.verron.pro`, `asciidoc.verron.pro`, `imageio.verron.pro`,
  `maven-skin.verron.pro`), connect Google Search Console or supply the four
  `ahrefs_<token>.html` verification files, then start the first crawls. The repository side is
  done (`robots.txt` + sitemaps live on all five hosts). Once files are supplied, the agent adds
  them, deploys and verifies HTTP 200. Record baseline health scores and set monthly-first,
  weekly-later schedules.
  **Measurement rhythm (same block):** a simple rank/impressions/clicks dashboard (Ahrefs can
  supply it), Search Console verification of traffic between `verron.pro` and
  `office-stamper.verron.pro`, and a weekly 30-minute maintenance slot.
- [ ] **Supply CTO-scale facts** (line management above 8–10, P&L/budget/hiring authority, security
  certification or incident outcome, third-party references, and whether to state executive intent)
  for capability-map items 3.6 and 3.12 in `blog/todo.md`. The capability map itself is parked
  until these exist (`blog/todo.md` §3 is headed DEFERRED; §3.1–3.12 stay there).
- [ ] **Off-site outreach (opt-in, needs Joseph's accounts/voice):** three expert Stack Overflow
  answers, one value-first r/java case study, a DZone/InfoQ pitch, and a canonical Medium
  cross-post.

## Agent-doable now

- [ ] **Docs-site footer line:** "Handcrafted with care by Joseph Verron. Read the stories behind
      the code on verron.pro." on every Maven-site page (skin template or `<custom>`), and a
      "Documented with Care at verron.pro" badge in `office-stamper/README.adoc`. Neither exists yet.
      The skin change ships with the next maven-skin release (1.0.18); see the post-reset release
      batch below for the pin bumps.
- [ ] **Content + demo (one item, decide or drop):** whether to draft the AI-crossover pillar post
      and the Caring Coder manifesto (neither exists in `_drafts/`; the old `action-plan.md`
      proposal is in git history), and the walking-skeleton `demo.html` showing "Prompt in →
      JSON → office-stamper → validated .docx out" with deep links to `office-stamper.verron.pro`.
- [ ] **Write the "Apache POI alternative" comparison post.** Recorded as the one content gap in
      the 2026-12-27 keyword research (`blog/todo.md` §13); no existing post mentions POI.
- [ ] **Refresh `blog/todo.md` §2.** It still says the Dec 28 gates post is "prepared, uncommitted";
      `_posts/2026-12-28-a-gate-for-every-cheap-move.md` is committed and the tree is clean. Update
      the draft count and the calendar.
- [ ] **Collect CrUX field data** for the four audited URLs (`verron.pro`, two posts,
      `office-stamper.verron.pro`) when the PageSpeed Insights API is reachable — it returned
      HTTP 504 on 2026-12-27, so only lab metrics were recorded.
- [ ] **Re-measure both sites with the design-taste `review_site.py`** to verify the post-redesign
      estimates (~87 `verron.pro`, ~85 office-stamper) against the 2026-12-24 baseline (75.5 / 73.0).
- [ ] **Delete leftover scratch Ruby installs** `blog/target/ruby40` (and `ruby41` if still present)
      from the Ruby 4.1 feasibility test; earlier removal hit access-denied. Both are gitignored.
- [ ] **Monthly release-workflow rehearsal:** dispatch `release.yml` with `test_release_only=true`
      for the five release projects (maven-skin, office-stamper, asciidoc, imageio,
      attribution-maven-plugin) — snapshot deploy plus local bundle staging, zero release quota.

## Blocked upstream

- [ ] **Revisit Ruby 4.1** once `protocolbuffers/protobuf#30941` ships (the `rb_len_t` ABI fix for
      `google-protobuf`, which `sass-embedded` needs); checked 2026-12-30: PR still closed
      unmerged and google-protobuf 4.37.1 is the latest stable. Then bump CI `ruby-version` from
      `'4.0'` and drop the workaround comment in `blog/.github/workflows/jekyll.yml`.

## Parked until triggered

- [ ] **Explore a traceable Maven skill** — record the Maven site/javadoc failure modes (reportSet
      union merge, module path for test-javadoc, CodeRay `<asciidoc>` wrapper) with the exact
      commits. Joseph is open to it only after the docs-build article, which does not exist yet.

## Release and dependency work

- [ ] **office-stamper 4.1 release — deferred 2026-12-12 until more features land.** When picked
      up: add docx4j17 17.3.8 to the v4.1 release notes (PR #823 merged 2026-12-10; the notes
      still say 17.0.2), dispatch `release.yml`, build the portable EXE and create the GitHub
      Release on a **new** tag `v4.1.0` (immutable-release rule).
- [ ] **Post-reset release batch (after 2027-01-01).** Org Verron hit the Maven Central monthly
      release-count limit in December 2026 (resets 2027-01-01). Then: release office-stamper 4.1,
      release maven-skin 1.0.18 carrying the docs-site footer line, and bump the consumer skin
      pins (office-stamper, asciidoc, imageio, blog).

## Maven Central ops notes

- Deployment state: `POST /api/v1/publisher/status?id=<deployment>` (a GET returns HTTP 500 even
  for published deployments); `GET /api/v1/publisher/deployments` lists states.
- Monthly release-count limit (in force since 2026-10-01): when exceeded, publishing stays in
  `PUBLISHING` and the workflow can time out after its release commit. Then finish by pushing the
  annotated tag at the release commit and running
  `mvn org.codehaus.mojo:versions-maven-plugin:2.25.1:set -DnextSnapshot=true
  -DnextSnapshotIndexToIncrement=3 -DgenerateBackupPoms=false` plus a signed bump commit.
- `test_release_only=true` exercises `release.yml` without consuming release quota.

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

## Retained tooling (do not remove)

- `scripts/main-contributors.sh` and `scripts/original-version.sh` were used to update the
  contributor and original-version attributions in the office-stamper Javadoc. They are legacy
  tools, not dead code. Both assume `./src` relative to the current directory, so run them from
  the relevant `office-stamper` module; `original-version.sh` also needs `xmlstarlet`, which is
  not currently on PATH. If attribution regeneration becomes necessary, document the exact
  invocation in `scripts/` before relying on them again.

## Open decision

- [ ] Archive or delete `IMPROVEMENT-PLAN.adoc` now that all phases are closed and its only open
      item is captured above. It is currently kept as the historical evidence record.

## Dropped 2026-12-30

- CISO checklist PDF and 3-minute video: heavy production, no movement since proposal.
- Raw interview anchors: `blog/backfill-plan-2026.md` is deleted; anchors survive in git history.
- Completed records previously listed here (Ahrefs prerequisites, editorial review, standing
  authorization, Core Web Vitals audit, SEO refresh, keyword research, skill policy fix, blog
  Jekyll 4 follow-ups, the 2026-12-24 design/UX round, Renovate triage, asciidoc split, imageio
  bump, blog Ruby 4 migration, maven-skin 1.0.17 release, Central SNAPSHOTs, skin cleanup): all
  live in git history and session memories.
