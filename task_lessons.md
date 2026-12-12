# task_lessons.md
# Self-improvement log — read at the start of every Claude Code session

> Format: date · title · context · what happened · root cause · rule going forward · project tags
> This file is append-only. Never delete entries. Escalate repeated patterns to CLAUDE.md.

---

<!-- TEMPLATE — copy for each new lesson

## [YYYY-MM-DD] — [short title]
**Context:** what we were building
**What happened:** the issue or insight
**Root cause:** why it happened
**Rule going forward:** the generalizable principle
**Applies to:** [rfid-accelerator | alt-meridian | supabase | german-citizenship | other]

-->

## 2026-04-23 — Initial setup
**Context:** CLAUDE.md system initialized
**What happened:** Established the five-rule operating system for all sessions
**Root cause:** N/A — intentional design
**Rule going forward:** Read this file before every session. Apply tagged rules to active project.
**Applies to:** all

## 2026-04-23 — Search-input focus loss on full re-render
**Context:** Building workspace.html home screen. `setState()` replaces `#app.innerHTML`, which destroys the currently-focused search input mid-keystroke — the field loses focus and the user has to click back in to keep typing.
**What happened:** First pass wired the search box through `setState({ homeSearch: val })`. Every keystroke rerendered the full home and dropped focus. Fix: set `state.homeSearch` silently and replace only `.table-wrap` via `outerHTML = renderAnalysisTable(homeRows())`.
**Root cause:** A single `render()` function tied to the whole screen can't preserve DOM identity for an input being typed into. Vanilla-JS re-render pattern ≠ React's reconciliation.
**Rule going forward:** When a render function owns the full screen, live text inputs need targeted DOM updates (replace just the dependent subtree), NOT `setState → render`. Apply the pattern: mutate state, then `node.outerHTML = renderFragment(...)` for the consumers.
**Applies to:** alt-meridian, other single-file SPAs

## 2026-04-23 — 150-line chunk cap forced a cleaner scope cut
**Context:** Chunk 8 (Overview tab) naturally included KPIs, Health, Scenarios-mini, Timeline, Next Actions AND Stakeholders + inline-edit. First pass hit 193 lines of diff.
**What happened:** Rather than breaking the cap, I moved Stakeholders + inline-edit to Chunk 13 (the polish chunk). Chunk 8 landed at 150. Chunk 13 took the deferred work plus Esc/Enter key handling — which grouped cleanly as 'all cross-tab interaction polish.'
**Root cause:** First pass sized work by 'what belongs on this tab,' not 'what belongs in this commit.' The cap forced a commit-boundary view.
**Rule going forward:** Commit-size caps aren't overhead — they surface the right scope cuts. When over budget, ask 'what here is polish vs structure?' and move the polish.
**Applies to:** alt-meridian, all

## 2026-04-23 — `applyPreset` baseline snapshot prevents compounding
**Context:** Inputs tab preset buttons multiply scenario.annualImpact by 0.75/1/1.25. Naïve implementation compounds on repeated clicks.
**What happened:** First sketch multiplied the live `annualImpact` in-place. Clicking Aggressive → Aggressive → Conservative left values at 1.25·1.25·0.75·original, not 0.75·original.
**Root cause:** Forgot to separate baseline from derived state.
**Rule going forward:** Any state that can be rescaled or re-expressed needs an explicit baseline stored on first mutation (`baselineImpact ??= annualImpact`). Derive rendered values from baseline every time; never mutate the baseline.
**Applies to:** alt-meridian, any modeling UI

## 2026-04-24 — Schema-uncertain inserts: stash auxiliary fields in JSON sidecar
**Context:** Rebuild of workspace.html (v2) — user said some columns on `vef_engagements` and `vef_output_snapshots` may not exist yet on every tenant, and SELECTs should read defensively. But INSERTs with unknown columns hard-fail.
**What happened:** The Save Snapshot modal needed to capture stage/phase at time of snapshot per spec, but `stage_at_snapshot` / `phase_at_snapshot` aren't in the documented schema. Similarly the New Analysis modal had an 'Executive Sponsor Email' field with no matching column.
**Root cause:** Reading defensively via `select=*` works because any column order is returned; inserting a non-existent column is a hard PostgREST error.
**Rule going forward:** When a spec requires capturing fields that may not exist as columns: (a) stash them inside an existing JSON column (`input_snapshot._meta`), or (b) serialize into `notes` with a labeled prefix. Never send a speculative column on INSERT — fail-closed beats fail-loud in a demo. Document the location in the commit.
**Applies to:** alt-meridian, supabase

## 2026-04-24 — Direct browser Anthropic API needs the permissive-origin header
**Context:** Meridian AI drawer does direct `fetch` to `api.anthropic.com/v1/messages` from the browser (no backend).
**What happened:** First attempts from a browser silently fail CORS without the explicit opt-in header.
**Root cause:** Anthropic requires `anthropic-dangerous-direct-browser-access: true` for browser-origin calls; without it CORS blocks the preflight.
**Rule going forward:** Browser-direct Anthropic fetches need all four headers: `content-type`, `x-api-key`, `anthropic-version: 2023-06-01`, `anthropic-dangerous-direct-browser-access: true`. Default to prompt-for-key + `localStorage` persistence — never hard-code a key in the HTML.
**Applies to:** alt-meridian, any single-file AI UI

## 2026-04-24 — Full-page re-render breaks scroll and focus for chat drawers
**Context:** Meridian drawer is rendered inside `renderWorkspace`, which is replaced wholesale on every `render()` call. After each message the scroll position reset to top and the input lost focus.
**What happened:** Symptom only showed up once chat had enough messages to scroll. Fix: add an `afterRender()` hook called via `requestAnimationFrame` from the render dispatcher; restores `scrollTop = scrollHeight` on `.mx-body` and refocuses the composer input when not disabled.
**Root cause:** Vanilla full-render pattern loses imperative DOM state (scroll, focus) every frame.
**Rule going forward:** Any SPA that does full-page innerHTML re-renders needs a lightweight `afterRender` hook for imperative state (scroll, focus, intersection observers, etc). Call it via rAF so the new DOM is painted first.
**Applies to:** alt-meridian, single-file SPAs

## 2026-04-24 — Verify 'already done' before re-doing pre-flight fixes
**Context:** VEF Assist build kicked off with three requested pre-flight fixes (is_active rename, input_def dedupe, ARV diagnostic). Git log showed all three already landed on origin/main at 76f0058, d678f5f, 41e25bf before the session started.
**What happened:** Flagged the state + showed the evidence from `grep` + `git show --stat` instead of silently re-doing the work. If I'd run the edits blindly I would have created three duplicate no-op commits (or three near-duplicates with subtly different copy).
**Root cause:** Prompt re-use across sessions. Users describe the same work twice when the prior session's output isn't in their context.
**Rule going forward:** Before starting ANY task that claims to 'fix X at line N', run the sanity triple: (1) `git log --oneline -20`, (2) `grep -n <target> <file>`, (3) `git show --stat <suspect-hash>` on any commits whose subject matches the ask. Report findings before writing code.
**Applies to:** all

## 2026-04-24 — Split chunks on distinct DB shape, not feature boundary
**Context:** VEF Assist Chunk F as originally scoped (create + update + snapshot + prefill + topbar + CSS) projected to 155-170 lines. Over the 150 cap.
**What happened:** Bisected at create/update rather than trimming polish. F1 = create path + helpers + Home trigger; F2 = update path + prefill + snapshot prompt + topbar. Each committed cleanly at ~95 lines. The cut held because create and update have genuinely different DB operations (INSERT + generated id vs PATCH + existing id), different prefill needs (none vs sidecar-unpack), and share only the row-builder and validator — which end up living in F1 and reused from F2.
**Root cause:** The natural fracture line in mixed-op chunks isn't usually "what's polish" — it's "where does the DB shape change." When two halves of a chunk touch different tables or different verbs, that's the split.
**Rule going forward:** When a chunk mixes INSERT + PATCH paths, split by verb. Shared helpers land with the first half; the second half is pure orchestration.
**Applies to:** all

## 2026-04-24 — DOM-injected inline strips beat re-render for confirm affordances
**Context:** VEF Assist Step 3 'Save snapshot before updating?' prompt (Q8 — non-blocking, no nested modal).
**What happened:** First instinct was to add `pendingUpdateConfirm: true` to state and re-render Step 3 to show the strip. That would have wiped focus from the Notes textarea if the user was mid-type. Switched to `vefaUpdateInitiate()` that creates a `<div>` and appends it to `.vefa-body` imperatively. No setState. Idempotent (returns early if `#vefa-update-strip` already exists). Auto-scrolls via `body.scrollTop = body.scrollHeight`.
**Root cause:** Re-rendering a subtree that contains a focused input kills focus regardless of state spread (the DOM node is replaced, not diffed). State-bound React-style thinking is the wrong mental model for vanilla-JS SPAs.
**Rule going forward:** For ephemeral UI that gets added ONCE per user action (confirm strips, flash banners, inline previews) — imperative DOM append is simpler and safer than a state flag + re-render. Idempotency via `document.getElementById` check. Pair with the input-preservation lesson: any time a focused control is in the same subtree you'd otherwise re-render, do it imperatively.
**Applies to:** alt-meridian, single-file SPAs

## 2026-04-24 — Global pool cache for pre-domain fuzzy matcher
**Context:** VEF Assist Step 0 extracts vendor claims and matches them against `vef_value_scenarios` BEFORE the user picks a domain in Step 1. The domain-scoped loader (`loadScenariosForEngagement`) isn't applicable — there's no engagement yet.
**What happened:** First draft put the pool fetch inline in `vefaProcessExtraction` and would re-fetch on every retry. Moved to `state.vefAssist._matchPool`: fetch once per modal session via `sbSelect('vef_value_scenarios')` with no filter; subsequent extracts reuse the cache. Cleared automatically when `makeVEFAssistState()` rebuilds on close.
**Root cause:** Step-0 matching has no domain filter to pin against, so it needs the full table. Repeated extracts (user rephrases their paste) would be wasteful if each re-loaded the pool.
**Rule going forward:** When an operation needs a global table and the user can retry that operation within the same UI session, cache on the session-scoped state object (not on module globals — those leak between sessions). Factory function that rebuilds on close handles lifecycle for free.
**Applies to:** alt-meridian, any session-scoped search UI

## 2026-04-25 — Read-only audit BEFORE editing pays for itself
**Context:** Three known-issue cleanup chunks on workspace.html (class drift, orphaned modal, registry fallback). Pattern: user asked for the audit first, then approved fixes one-shot.
**What happened:** The audit surfaced two facts that would have caused a regression if I'd jumped straight to deletion: (1) the "dead" `STAGES`/`PHASES`/`FU_TRIGGERS` constants inside the orphaned modal section are actually live — referenced by VEF Assist Step 1 and the Deal tab; (2) the existing `evidence_ids` CSV parsing was already correct — what was punted was specifically the *fallback* path, not the parser. Without the audit step I'd have either deleted live constants or rewritten correct code.
**Root cause:** "Orphaned" and "punted" are easy to misread as "delete" and "rewrite." The actual scope is usually narrower.
**Rule going forward:** When a task names "issues to fix," do a structured read-only audit first — for each issue, list (a) what's reachable, (b) what's actually unreachable, (c) shared dependencies. Report findings with line numbers and wait for go. The audit pass also gives you a free verification baseline for the fix.
**Applies to:** all

## 2026-04-25 — Preserve orphan-looking helpers across chunks during rip-and-replace
**Context:** Value Case redesign, six chunks, one file (workspace.html). Chunks 1–4 didn't call `renderScenarioCard` / `renderShadowed` / `evidenceSummary` / `evidenceChip`, but Chunk 5 (collapsible scenario detail) was a plausible reuse site.
**What happened:** Held on retiring the four helpers for four chunks. Chunk 5 ended up building a different compact card (different layout, different per-card state, no Evidence/CFO collapsibles) so the old helpers became truly orphan only at Chunk 5's end. Cleanup at Chunk 6 was −85 / +2. The win was that Chunk 5 plucked `.sc-switch` + `.sc-switch-track` out of the soon-to-be-retired `renderScenarioCard` and reused them — that was trivially obvious only because the parent fn was still in the file.
**Root cause:** "Orphan now" ≠ "orphan for the duration of the rebuild." During active rip-and-replace, anything a future chunk *might* want is conditionally live. Premature deletion turns "obvious to reuse" into "have to re-derive or grep history."
**Rule going forward:** During multi-chunk rebuilds, retire dead helpers in a *terminal QA chunk* — not in the chunk that first orphans them. Two-pass deletion: pass 1 marks "no current callers" (don't act); pass 2 (after the rebuild lands) confirms "no future callers either" and removes.
**Applies to:** alt-meridian, any multi-chunk SPA rebuild

## 2026-04-25 — Audit cleanup-chunk size before scoping; split when the cap forces it
**Context:** The original Chunk 5 was scoped as "Section 4 + Section 5 + QA pass." Once Sections 4+5 were written, the QA cleanup added ~80 lines of orphan-removal — total projected ~190, over the 150-line cap.
**What happened:** Caught the overrun *before* writing the cleanup code by running a pre-implementation grep pass: every orphan helper, every CSS class still referenced, every state field that becomes unused, every dispatch arm whose body is gone. Inventory came in at 4 helpers + 2 state fields + 3 dispatch arms + ~16 dead CSS lines. Splitting cleanup into its own Chunk 6 made both halves clean (Chunk 5 = 112 lines, Chunk 6 = 87 lines).
**Root cause:** "Build + cleanup in one chunk" is the natural mental model, but cleanup is its own kind of work with its own diff cost. That cost is measurable by audit, not by intuition.
**Rule going forward:** Any chunk that includes "remove orphan X" gets preceded by an explicit grep inventory: every token to remove, every CSS class retained, every dispatch arm. If audit + new-feature exceeds the cap, the cleanup gets its own chunk. Don't estimate cleanup cost from memory.
**Applies to:** alt-meridian, all

## 2026-04-25 — Verify branch state before merging — `git fetch` first
**Context:** User asked to merge a feature branch to main. I checked `git branch -a` first and didn't see the named branch — concluded "doesn't exist." Then a later fetch revealed `origin/claude/vef-assist-Qb4q5` did exist on the remote and held exactly the work the user described. I'd also reported `origin/main` was at `62e0e04` when in fact the next fetch updated it to `41e25bf` mid-conversation.
**What happened:** Two false-negative findings reported to the user before any destructive action — caught only because the user pushed back. If I'd just merged `chunk-f3-ZQCdv` (the only feature branch I "saw"), I'd have shipped the wrong work under the wrong commit message.
**Root cause:** `git branch -a` only shows refs you've already fetched. It is not authoritative about what's on the remote. And remote refs change while you're working.
**Rule going forward:** Before any merge / branch-existence claim: `git fetch origin` first, then check. Re-run `git fetch` if more than a few minutes have passed. State the fetch result in the report so the user can sanity-check the timestamp.
**Applies to:** all

## 2026-04-24 — Fuzzy-match token filters: length + stopwords + 'strong' gating
**Context:** Step 0 claim→scenario matcher. Naive token intersection scored every scenario that mentioned common words like "cost" or "time".
**What happened:** Added three filters:
  1. Token length >= 3 (drops "to", "of", "in").
  2. Stopwords set (drops "the", "and", "for", "with"...).
  3. 'Strong' bucket = mechanism_label + value_theme, but only counts tokens of length >= 6 as strong matches (keeps short common words like "cost"/"time" from scoring strong on every row).
  Qualifying rule: hits >= 2 OR strongHits >= 1. Score = `hits*10 + strong*5 - print_priority`.
**Root cause:** English has too many short, generic words for naive intersection to be useful. The second-layer 'strong' gate compensates by weighting specificity.
**Rule going forward:** Any fuzzy text matcher in this codebase needs (a) minimum token length, (b) a stopwords list, (c) a secondary 'strong' signal gated on higher length for categorical fields. Document token-gen as a reusable helper before the second user needs it.
**Applies to:** alt-meridian, any retrieval-without-embeddings UI

## 2026-04-26 — Scoped CSS overrides beat global edits when reskinning shared components
**Context:** Quantix density redesign — five chunks reskinning a single-file dark theme. Several chunks needed to reskin `.chip` (or `.vefa-tile-name`) inside one specific container without touching its other consumers. Chunk 2 wanted topbar chips at 8px while keeping table chips at 10px; Chunk 3 wanted mechanism-row evidence badges at 7px; Chunk 4 wanted interpretation panel chips with red styling; Chunk 4 also wanted Part B domain tile names smaller than Part A outcome tile names — all four use the same shared classes.
**What happened:** Pattern that worked: scope the override with a parent selector (`.ws-topbar-chips .chip`, `.vc-mech-row .chip`, `.vefa-interp-chips .chip`, `#vefa-domain-tiles .vefa-tile-name`). The global rule stays untouched, every other consumer keeps its existing behavior, and the target site gets the reskin. The trap I almost fell into: editing `.chip` directly to 8px in Chunk 2 would have broken table chips, snapshot chips, theme chips, scenario chips — eight other consumer sites I'd have had to chase. Pre-edit grep for class consumers showed the blast radius and forced the scoped approach.
**Root cause:** Single-file SPAs reuse semantic class names heavily. A "shared component" class is rarely actually scoped to one rendering site, even when the spec talks about "the chip" as if it's local.
**Rule going forward:** Before reskinning a class with a generic name (`.chip`, `.btn`, `.input`, `.tile-*`), grep for every site that uses it. If there are >1 consumers and the redesign target is just one of them, write a parent-scoped override instead of editing the global rule. Document the override with a comment naming the scope. Specifically for chip/badge typography in this codebase: always scope by container.
**Applies to:** alt-meridian, any single-file SPA with shared component classes

## 2026-04-26 — `::before` content trick avoids markup churn for state-coded labels
**Context:** Quantix Chunk 5 — Meridian chat bubbles needed role labels ("YOU" / "ASSISTANT" / "ERROR") above each bubble. The existing markup encoded role via class (`.mx-msg.user`, `.mx-msg.assistant`, `.mx-msg.error`) but had no separate label element. Spec said "presentation only — no logic changes." Adding a label element would require modifying the message render fn (workspace.html:2606), which is a JS change per the no-logic constraint.
**What happened:** Used CSS `::before { content: 'YOU' }` per role class, absolutely positioned above the bubble (top: -12px). Each role class gets its own content string. align-self handles right vs left alignment for user vs assistant, the ::before just inherits position from its bubble. Suppressing the label on `.thinking` was one extra rule (`display:none`). Net markup change: zero. Net JS change: zero.
**Root cause:** When the markup already encodes state via class, that class IS the data hook for CSS to expose presentational details. Reaching for markup or JS additions ignores the existing data path.
**Rule going forward:** When you need a state-coded visual element (role label, status badge, type indicator) and the markup already carries the state as a class, prefer `[class].kind::before { content: 'KIND' }` over markup or render changes. Only escalate to markup additions when (a) the state isn't already class-encoded, (b) the label needs to be interactive (clicks, focus, ARIA semantics), or (c) the label content is dynamic per-row data (in which case `data-role` attr + `attr(data-role)` content is still CSS-only).
**Applies to:** alt-meridian, any single-file SPA with class-encoded state

## 2026-04-26 — Reuse existing dispatch arms instead of inventing new ones for "synced" controls
**Context:** Workspace UX upgrades — context bar tier chip and Outputs tab tier toggle both needed to (a) cycle/select preset and (b) recompute everything. Spec said "syncs with context bar tier chip."
**What happened:** First instinct was to invent `data-action="ctx-tier-cycle"` AND `data-action="out-tier-set"` as separate dispatch arms. Realized the existing `data-action="input-preset"` already does exactly what the Outputs toggle needs (calls `applyInputPreset`, which writes `state.preset`, upserts every input row, full-renders). So the Outputs toggle reused `input-preset` directly — zero new wiring, zero risk of state drift between the two controls. The ctxbar chip kept its own `ctx-tier-cycle` arm because cycling is a different intent (next-tier vs explicit pick) but it also delegates to `applyInputPreset`. Sync is automatic because both routes write the same state field and trigger the same render path.
**Root cause:** New dispatch arms feel like "the right place to put new behavior" but if the behavior is identical to an existing arm, the existing arm IS the new place. The chip variant only needs its own arm if the user-intent payload differs (cycle vs pick).
**Rule going forward:** Before inventing a `data-action` for a new control, grep existing arms for one whose handler already does the work. If the only difference is the payload (which value, in which direction), reuse the existing arm with a different `data-` attr instead of duplicating logic. Two controls writing the same state field MUST share a code path or they will drift.
**Applies to:** alt-meridian, any single-file SPA with multiple controls bound to the same state

## 2026-04-27 — React+CDN+Babel-standalone is a real production target for single-file SPAs
**Context:** workspace2.html / vef2.html — full rebuild of the analyst surface as React-via-CDN with no build step. Tailwind config inline, Babel-standalone transpiles JSX, Supabase JS v2 loaded as a module, all components in one `<script type="text/babel">` block.
**What happened:** Two ~1300-line files came together cleanly. React's reconciliation eliminates an entire class of bugs vanilla-JS hit in v1: focus loss on text input (lesson 2026-04-23), scroll-to-bottom in chat drawer (lesson 2026-04-24), inline-strip vs re-render (lesson 2026-04-24). useState/useMemo/useEffect handle the imperative state cleanly. The cost: first paint is slow (Babel transpiles the whole script) and there's no type-checking. For an internal demo surface where the file ships as static HTML, this is the right tradeoff.
**Root cause:** N/A — design decision validated.
**Rule going forward:** For single-file SPAs that need rich interaction (live recompute, drag sliders, chat surfaces), React+CDN is now the default approach. Vanilla JS only for static or near-static surfaces where the Babel-standalone payload (~1.5MB) isn't acceptable. Keep using inlined Tailwind config — JIT mode handles arbitrary classes, no PostCSS needed.
**Applies to:** alt-meridian, any single-file SPA

## 2026-04-27 — Designed-up-front rules systematize what previously felt like style preference
**Context:** Second rebuild of workspace2.html / vef2.html. First build inherited shape from v1 (v1 felt like a CRM); diagnosis surfaced the underlying patterns: form-stacks, no charts, DB-language leaks, multi-line list rows, empty interpretation panel. Built the second version against ten explicit non-negotiable rules (kill forms, one-sentence rows, center always analytical, progressive disclosure, charts required, adapt to context, interpretation alive, no DB language, numbers as heroes, mobile first).
**What happened:** With the rules in hand, the diagnosis pass found 5 concrete fixes in ~30 minutes. Component architecture mapped 1:1 to rules — every component lists which rule it satisfies. Result: the second build is structurally different (PipelineBars on Home, ThemeDonut in Scenarios, OutcomeMatrix always lit on vef2 right panel, friendly stage labels via STAGE_MAP, MetaPills replacing labeled metadata fields, 64px hero on OverviewTab). Same code complexity, different gestalt.
**Root cause:** "Don't feel like a CRM" was previously communicated as taste; it was actually a checklist. Until the checklist was written down, the style kept regressing.
**Rule going forward:** When a UX rebuild keeps regressing toward a generic shape, don't iterate on screens — write the inverse rules ("never X") explicitly. Then the diagnosis becomes mechanical: list every place X happens in the current build, replace with a non-X primitive. The component plan becomes a rule-conformance table, not a design doc.
**Applies to:** alt-meridian, any UX rebuild

## 2026-04-27 — Per-chunk diff cap (150 lines) is for the diff, not the file
**Context:** New-file chunks (W1, V1) initially budgeted to "150 lines of file" but the actual cap is "150 lines of diff." For new files those collapse to the same number; for edits they don't. Several mid-build chunks landed at 130-141 lines of diff with the file growing to 600+ lines.
**What happened:** Stayed disciplined per-chunk. When a chunk projected over the cap (W1 at 163, W12 combined Snapshots+Meridian at ~210), bisected on the natural fracture: W1 trimmed scrollbar styling polish to a deferred chunk; W12 split at the DB-shape boundary (Snapshots = INSERT vef_output_snapshots; Meridian = fetch api.anthropic.com) per lesson 2026-04-24 — different verbs/systems are the natural split, not "what's polish."
**Root cause:** "Chunk size" is a commit-discipline concept, not a file-size concept. The 150-line ceiling is about cognitive load per review unit and per blast radius; total file size is independent.
**Rule going forward:** Project diff lines, not file lines, when checking against the 150 cap. If a single feature/module cleanly spans 150-200 added lines and won't bisect at a natural fracture (DB shape, polish vs structure, distinct sub-feature), it's still better to stay at 150 by deferring — but accept that the "deferred" lines need to land in a tracked follow-up chunk, not be silently dropped.
**Applies to:** all

## 2026-04-26 — `vector-effect="non-scaling-stroke"` keeps SVG sparklines crisp under non-uniform scaling
**Context:** Outputs tab Chunk 4 — DCF cumulative cash flow curve, 80px tall, full-width, viewBox 360×80 with `preserveAspectRatio="none"` so the path fills the container at any width.
**What happened:** Naive viewBox + non-uniform scale made stroke widths balloon horizontally — a 2px stroke at 360px viewBox becomes 4-6px at 800px container width because the X scale dominates. Fix: add `vector-effect="non-scaling-stroke"` on every `<line>` and stroke-bearing element. The browser keeps the visual stroke width literal (in CSS pixels) regardless of the SVG's coordinate transform.
**Root cause:** SVG strokes scale with the coordinate system by default. Non-uniform `preserveAspectRatio="none"` is the only way to make a path stretch to fill a horizontal container, but it pays the price in stroke distortion unless explicitly opted out.
**Rule going forward:** Any inline SVG used as a sparkline or fill-the-container chart with `preserveAspectRatio="none"` MUST set `vector-effect="non-scaling-stroke"` on every `<line>`, `<path>`, `<polyline>`, and `<rect>` that draws a stroke. Pair the attribute with explicit `stroke-width` in user units so the rendered width matches the design intent.
**Applies to:** alt-meridian, any single-file SPA that ships inline SVG sparklines

## 2026-04-28 — Dead-config flags pass schema validation but fail the spec; map every field to a consumer
**Context:** Phase 2 of the report session — closing gap-analysis #5 and #6b. Two flags on `TAG_BEHAVIOR` (`weakLast`, `hideNonBiasedWeak`) had been declared, listed in `TAG_BOOL_FIELDS`, and merged onto `behavior` correctly — but no code anywhere read them. The buyer saw the wrong scenario list when tagged.
**What happened:** Caught only because the gap-analysis ran a schema-to-consumer audit explicitly, walking every field on `TAG_BEHAVIOR` and grepping for read sites. Naive review (`does the schema look right?`) would have passed. Naive runtime (`does the page render?`) would also have passed — the flag is just inert. The bug only surfaces in side-by-side spec comparison.
**Root cause:** The original A1 commit landed schema + resolver + most consumers in one go. Two flag consumers were missed, but because the merger was correct, nothing failed loudly. Code review and testing both look at "did the change work" not "is every field read by someone".
**Rule going forward:** When adding a config schema (TAG_BEHAVIOR, OVERVIEW_SIGNALS, NEXT_ACTION_RULES, etc.) to this codebase, the chunk that adds a field also adds (or visibly stubs with a TODO) the consumer that reads it. Audit step before any squash merge of a schema-extending feature: `grep -nE "FIELD_NAME"` on every new field — every field must have at least one read site outside the merger/resolver. Dead-config audits become part of the gap-analysis pass.
**Applies to:** alt-meridian, any single-file SPA with declarative config

## 2026-04-28 — Falling back when the spec assumes UX that doesn't exist
**Context:** `applyHideNonBiasedWeak` (gap analysis #6b) — spec said "scenarios that are weak AND not in biased themes get hidden". Default reading: hide regardless of `active` state. But workspace2 has no UI to toggle tags off — once `compliance_driven` is set, removing it requires a direct DB edit. So a spec-compliant hide-everything would strand inactive weak non-biased scenarios with no way to surface them.
**What happened:** Investigated tag-toggle UX before implementing. Confirmed: no `writeTags` helper, no Edit Tags modal, only `parseTagsFromNotes` (read-only). Per the user's conditional, fell back to "hide active only" with a code comment documenting the trade-off. Activating an inactive weak non-biased row while `compliance_driven` is on still makes the card vanish — flagged in the comment so a future tag-edit affordance triggers a one-line revisit.
**Root cause:** Spec was written against an idealized UX assumption (lightweight tag toggling) that the codebase doesn't implement yet. Strict spec compliance would have created a worse trap (data the seller can't recover without DB access).
**Rule going forward:** Before implementing any "hide / disable / suppress" rule, audit how the trigger gets removed. If reversing the action requires DB edits or destructive flows, fall back to the least-aggressive form of the rule and document the constraint in code with a clear "drop this guard when X ships" hook. The comment is the link to the future fix.
**Applies to:** alt-meridian, any feature where suppression depends on a togglable input

## 2026-04-28 — Print stylesheet scoping is a regression risk; class-based dual-mode beats media-query-only
**Context:** Adding a curated print report to workspace2.html (R1–R5). Two CSS scope traps: (1) print-only rules that omit a `@media print` or `.print-only` ancestor leak into screen rendering at midnight, (2) media-query-only triggers prevent on-screen QA preview, forcing every iteration through the print preview dialog.
**What happened:** Adopted a body-class + @media-print dual trigger pattern. Every print rule keys off `body.print-mode .X` (QA preview from devtools) AND `@media print { .X }` (real print). Same rule body, two paths. Run a regression grep before merging the chunk: every new selector must have `.print-only` ancestry, `body.print-mode` parent, `@media print`/`@media screen` wrapping, or be `@page`/`@font-face`. Anything else is a leak. Caught zero leaks across R1–R5 because the discipline was set up-front.
**Root cause:** Print stylesheets are write-once-read-rarely; bugs from forgotten scope land months after the change and get blamed on whatever shipped last.
**Rule going forward:** For any print stylesheet in this codebase, use `body.print-mode` + `@media print` parallel rules so QA can preview on screen. Every selector needs explicit print-scope ancestry. Add a regression grep step to the chunk verification: list every new selector and confirm scope. Prefer `.print-only` nested children over re-styling existing utility classes. Confidence/evidence palettes are darkened for print on white paper (in-app `#86efac/#fbbf24/#f87171` → print `#16a34a/#d97706/#b91c1c`); brand consistency is intent, not literal hex.
**Applies to:** alt-meridian, any single-file SPA shipping a print artifact

## 2026-05-05 — Schema introspection beats codebase grep for go/no-go calls
**Context:** Constellation v1 build. Initial column-count decision (3 vs 4 vs 5) hinged on what edges `vef_value_signals` could carry structurally. First-pass grep of the codebase showed `signal_id`, `signal_name`, `scenario_ids`, no `value_theme` — pushed me toward "Themes column is composed-only, drop it." User's caveat: re-verify before committing. Querying `information_schema.columns` directly via Supabase MCP turned up `primary_lever` (direct signal→lever FK), `outcome_tiles` (signal→outcome array), `linked_vl_nums` (reverse signal-from-scenario), and `inputs_required` (curator-asserted lever list per scenario) — all of which the codebase doesn't currently consume but which are structurally available.
**What happened:** The grep-based audit would have shipped a 4-column build relying on a composed signal→theme edge. The schema-direct audit redirected to a 3-column build with all-direct edges (Signals → Mechanisms → Levers) plus richer relationships (signal.primary_lever as a thicker-edge visual). Strict authority gain.
**Root cause:** Codebase grep reflects what existing code USES, not what the schema HAS. New surfaces can read columns the existing code ignores. Treating grep as a proxy for schema availability undercounts.
**Rule going forward:** For structural decisions (column counts, edge availability, relationship FKs), query `information_schema.columns` via Supabase MCP directly. Use codebase grep only to find existing consumers, not to enumerate schema. The two queries answer different questions — don't conflate them.
**Applies to:** alt-meridian, supabase, any decision gated on schema authority

## 2026-05-05 — Direction-change REBUILD is its own commit category
**Context:** Constellation build, mid-session. Shipped C1 (entry button + shell) → C2 (col-list data) → C3 (col-list SVG) → C4 (MacroStrip top-bar). User then redirected: "the constellation is a reading surface, not an editing one. Restart from C1 shell. Do not bolt the new direction onto the old code." A single REBUILD commit replaced the body wholesale: new typography (Fraunces + JetBrains Mono), new palette (warm-dark CSS vars), new layout (floating header / headline number / canvas / panel), purged editing affordances. Diff: 149 added / 419 deleted.
**What happened:** Tried to plan a multi-chunk reset (REBUILD-A rip + REBUILD-B new shell), then realized the user's "do not bolt onto" instruction was the cleanest discipline — one commit replaces direction. Insertions stayed under the 150 cap (149); deletions are the rip. Surfaced the size honestly in the commit body. Then resumed the new chunk plan from new-C2 onward.
**Root cause:** The 150-line per-chunk cap is a discipline for incremental work — one capability per chunk, bisectable, reviewable. A direction-change replacement is a different shape: the same file in a different posture. Forcing it into the cap by bisecting produces a half-state mid-replacement that's worse than a single honest rewrite commit.
**Rule going forward:** When the user says "restart from X, replace everything else," that's permission for a REBUILD commit outside the 150-cap discipline. Constraints: (a) preserve the explicitly-named keep-list (loader, sb client, engagement fetch in this case); (b) keep insertions ≤150 even if deletions are large — the new direction's footprint should still fit chunk discipline; (c) note REBUILD as its own category in the commit body so future bisects know not to expect incremental evolution across that commit.
**Applies to:** alt-meridian, any single-file SPA undergoing direction change

## 2026-05-05 — Bimodal data states surface honestly, never paper over
**Context:** Mech→Lever edge derivation gated on `inputs_required` population. Portfolio rate 99.4% on the scenario side. But per-domain resolution against `vef_input_definitions` came back bimodal: 8 domains at 100% (MOTO-IND, RET-RFD, MTL-RFD, etc.), 8 domains at <25% (BLE-3PL, GEO-POI, AIP, etc.). The portfolio average (41.9%) hid the bimodality and would have looked like a "danger zone" middle case.
**What happened:** Per-domain breakdown surfaced that the 0% domains aren't a derivation-method problem — they're a `vef_input_definitions` population gap pre-dating constellation work. Whether I parse `inputs_required` or tokenize formulas, the Levers column is structurally empty on those domains because there are no input_def rows to render. Right move: render honestly. Ship the union derivation; let sparse domains show empty Levers columns; surface in the panel structural read ("Every active lever is pulled by at least two mechanisms" / thin-lever insight); add empty-state copy on the canvas when active mechs = 0.
**Root cause:** Average-rate gating misses bimodal distributions. "41.9% danger zone" reads as ambiguous when the underlying distribution is "half the cases work fully, half are structurally empty." The two halves need different treatment, not an averaged middle.
**Rule going forward:** When a population/resolution rate is gating a feature, look at the per-bucket distribution before deciding. If bimodal, treat the two modes separately. The "structurally empty" mode usually deserves an honest empty-state, not a fallback that produces fake content. Surfacing the gap is a feature.
**Applies to:** alt-meridian, supabase, any feature gated on per-engagement data completeness

## 2026-05-05 — Panel prose is the product (not data formatting)
**Context:** Constellation C5 — the panel's case-level read. User explicit: "The narrative paragraphs in the panel are the single most important piece of this build. If the panel content reads like a form, the constellation reads like workspace2-with-graph-decoration. If it reads like writing — like a paragraph from a thoughtful analyst who knows the case — the constellation reads like a different category of product. Spend disproportionate time on panel copy templates. Read them out loud. They should sound like prose, not data. Use semicolons. Use real sentence structure. Don't label everything."
**What happened:** Wrote two generators (caseNarrative + structuralRead) that branch on data shape and produce sentences with real structure. caseNarrative composes three sentences (argument / structure / disposition) using top mechanism `one_liner` text instead of mechanism_label, joining with semicolons. structuralRead branches concentration on >40%/25-40%/<25% to produce different prose framings (sensitivity / lean / breadth). Result reads aloud as prose; would have read aloud as form fields if I'd templated `Concentration: 47% on Y` style.
**Root cause:** Templates default to label/value pairs because that's the easiest interpolation pattern. Producing prose requires explicitly branching on thresholds and writing different sentence structures per branch — more code per data point but the gestalt shift is real.
**Rule going forward:** When prose-quality is the spec'd identity of a surface, write the templates as if drafting copy, not as if filling form fields. Read each generated output aloud before committing. Branch on data thresholds to produce different sentence structures, not different label/value pairs. Avoid colon-prefixed labels in prose contexts; use full sentence structure with semicolons. The cost is ~2x lines per generator vs naive interpolation; the payoff is a surface that doesn't read like a CRM.
**Applies to:** alt-meridian, any analyst-facing read surface

## 2026-05-05 — Verify deploy-branch state before sending the user to verify
**Context:** Constellation C1-C4 (orig) shipped to feature branch over 4 commits. User checked altmeridian.com on mobile, didn't see the new Constellation button. I assumed mobile cache or wrong screen. Real cause: `origin/main` was 5 commits behind the work branch; altmeridian.com deploys from main; the user had been hitting stale HTML the entire build.
**What happened:** Diagnosed only after the user's screenshot triggered a check of `git log origin/main` — which showed `07587fa` (last week's bug-log commit). Five chunks of work weren't deployed. Once I asked permission and merged main → work-branch via fast-forward, the user could finally see the build.
**Root cause:** Default branch protocol on this repo: develop on a named feature branch, never push main without explicit permission. That's the right safety rule, but it creates an invisible mismatch when the user expects to verify against a CNAME-served deploy that follows main. The user kept saying "I don't see X" while I kept thinking "but I shipped X."
**Rule going forward:** Before telling the user to verify against a deployed URL: (1) `git log origin/main -3` — confirm whether the work-branch commits have reached main; (2) if not, surface the branch state and ask whether to merge before continuing. If the user is iterating verify→fix→verify cycles, ask once whether to auto-merge to main on visible chunks (per the eventual instruction "Go on all and merge"); set the pattern explicitly.
**Applies to:** alt-meridian, any project with a CNAME deploy that tracks main

## 2026-08-25 — Site pivot to single-page personal service, dead code caught during audit before it shipped again
**Context:** User asked for a "full refresh" of altmeridian.com with no starting spec. A read-only audit first (per prior 2026-04-25 lesson) surfaced that `index.html` threw an uncaught error on every load — `loadTool()` ran at init and wrote to `#tool-engine-label`, a DOM node the chat-drawer markup no longer contained. ~380 lines (32% of the file) were dead chat-tool JS left over from a removed feature, including an `api.anthropic.com` fetch with no key and no `anthropic-version` header that could never have worked from a browser. Six other pages (`fd-admin.html`, `workspace.html`, `workspace2.html`, `constellation.html`, `vef2.html`, `intake.html`) were live on Pages with no auth, unlinked from the site, one of them explicitly marked "internal use only" in the README.
**What happened:** Reported the inventory and the three concrete problems before touching anything, then used `AskUserQuestion` to separate two decisions that looked like one: (1) how far the landing-page rewrite goes, (2) what to do about the unlinked pages. The user's answers diverged mid-session into a full pivot — from "tool platform marketing" to "single personal-services page, contact-by-email only" — delivered as a fully-specified copy/CTA/design brief in a follow-up message. Deleted the six confirmed-orphan pages plus their shared `workspace.js`, rewrote `index.html` to spec, screenshotted desktop+mobile with Playwright before calling it done. Left `tool.html`/`discover.html` untouched and flagged them separately — they were never on the explicit "delete" list, and deleting a priced product ($2,500–$50K+/mo per the README) on an inference would have been overreach, even though they'll now sit unlinked with the same auth gap as the six that were removed.
**Root cause:** None — this is a clean run. Worth recording because it validates the pattern: read-only audit first surfaces problems the user didn't know to ask about; splitting compound asks into separate `AskUserQuestion` items let a genuine mid-session pivot happen without the plan silently drifting; distinguishing "explicitly confirmed deletion" from "adjacent file that becomes orphaned as a side effect" avoided destroying a live revenue asset without a direct instruction.
**Rule going forward:** When a user redefines a page's entire purpose mid-session (not just its content), treat every prior scope decision as provisional until the new brief is read in full — a "keep the calculator" answer from ten minutes earlier can be overtaken by a spec that removes the calculator's whole product category. When a deletion decision has real business consequence (a priced, working product) and the user's language doesn't unambiguously cover it, execute everything that is unambiguous and flag the rest as a specific question rather than either deleting on inference or blocking the whole task on it.
**Applies to:** alt-meridian, any project where a marketing/landing page is asked to track a live product's positioning

## 2026-08-25 — Two color misses before landing on "restore the original palette"
**Context:** Same session as the site pivot. First pass kept the original terracotta accent (#C84B2F) but user flagged it as "skin colored." Second pass replaced it with a steel blue (#2E5C8A) plus a white/light-gray section scheme — user's response: "those colors suck." Third pass restored the original documented brand palette (sand #F5F2EB bg, near-black #0F0F0F ink, deep green #1E5C3A accent, all already in this repo's own README Brand Colors table) and landed correctly on the first try.
**What happened:** Round 2 treated "not skin-toned" as license to pick any distinct hue and reached for a generic "trustworthy B2B blue" — a color with no connection to the brand's actual identity. It technically satisfied the literal complaint (not orange, passed contrast checks) but felt generic because it wasn't *their* color, just *a* color. Round 3 worked because it went back to source: the README already had a documented palette with ink/sand/green tokens from the original multi-page site, and green was sitting right there as the non-orange, non-blue option that was already "theirs."
**Root cause:** When a user rejects a color for one specific reason (here: "skin colored"), the fix isn't "pick a different color that isn't that" — it's "find out what color family they actually associate with this brand." A generic professional default (steel blue, navy) is a safe-feeling choice that has no reason to feel right to someone with an existing visual identity in mind. The README's brand table was sitting one `cat` away the whole time.
**Rule going forward:** Before choosing a color for a rebrand/refresh in this repo (or any repo with a documented design system), check for an existing brand color table first — grep README/CLAUDE.md/design docs — and treat any override to those tokens as the thing needing justification, not the reverse. If a specific brand color draws a specific complaint (e.g., "skin colored"), look for a *sibling* token in the same documented palette before reaching outside it. Two rounds of guessing on a purely aesthetic call (vs. one round of grounding in existing source-of-truth) is the tell that the search space was wrong, not that more guessing was needed.
**Applies to:** alt-meridian, any project with a documented design system, any color/brand-voice correction cycle

## 2026-08-25 — Static-wait screenshots make working IntersectionObserver reveals look broken
**Context:** Full editorial rebuild of index.html, built by a sub-agent per this project's Rule 2 (isolated UI component build). The new tile system reveals on scroll via IntersectionObserver (fade+translate, unobserve-after-reveal). First verification pass: loaded the page, waited 1200ms, took a fullPage screenshot. Result looked badly broken — About, The Work, and Why It Matters sections showed huge empty gaps where the tile groups should be (Model/Narrative/Champion/Evidence rail, the 97%/74% stat tiles, all invisible).
**What happened:** Before reporting a bug, re-tested with an actual scroll simulation — stepping `window.scrollTo` through the full page height in ~20 increments with pauses between, THEN screenshotting. Every one of the 18 reveal elements fired correctly; the desktop/tablet/mobile renders were clean. The first test wasn't wrong about what it saw — it was testing the wrong thing. A fullPage screenshot renders the entire page's layout regardless of viewport scroll position, but IntersectionObserver callbacks only fire for elements that actually cross into the browser's visible viewport. Without scrolling, sections below the first screen never trigger their observer, so they sit at their pre-reveal `opacity:0` forever in that test session — correctly, by design, not by bug.
**Root cause:** fullPage screenshot capture and real user scroll are different things. A static wait-then-screenshot test is right for content that's present at load; it silently fails for anything gated on scroll-triggered JS, and the failure mode (everything after the fold missing) looks exactly like a real rendering bug.
**Rule going forward:** When verifying any page that uses scroll-triggered reveal/animation (IntersectionObserver, scroll-linked parallax, lazy-load), the test harness must simulate an actual scroll-through (incremental `scrollTo` calls with pauses, or Playwright's built-in scroll-into-view per element) before taking a "does this look right" screenshot — a static wait is only valid for above-the-fold content or for confirming zero page errors. Don't conclude a section is broken from a no-scroll screenshot; reproduce with a real scroll first.
**Applies to:** alt-meridian, any project using scroll-triggered animation, Playwright/automated visual verification generally

## 2026-11-13 — Static product page shipped before its media and backend existed
**Context:** Publishing the Datum Strength page to altmeridian.com/datum (`datum/index.html`) the same day as a deadline. The six video files and a sign-up backend were not available yet.
**What happened:** The draft showed "Video file not added yet" boxes and a form that saved nothing. Instead of holding the page, each video block is hidden until its file loads (`loadedmetadata`), and the waitlist form opens a pre-filled email while `WAITLIST_ENDPOINT` is empty. The page went live with nothing visibly broken, and the videos and list can be added without touching the layout.
**Root cause:** The page was built around assets that lived in another session, so it depended on files it could not reach.
**Rule going forward:** For a static page with optional media or a pending backend, default every dependent block to hidden or to a working fallback, and reveal it only when the dependency responds. Never ship a visible placeholder or a control that does nothing (Rule 6). Verify on the live URL, not only locally.
**Applies to:** alt-meridian, datum-strength, any static page on GitHub Pages

## 2026-11-13 — Public sign-up form straight to Supabase, insert-only
**Context:** Datum Strength waitlist on a static GitHub Pages page (`datum/index.html`), saving to a `waitlist` table in the `datum-strength` Supabase project with no backend.
**What happened:** The table has RLS on, one insert policy, and a column-level grant so the publishable key can set `email` and nothing else. It cannot read the list. Verified as the `anon` role in rolled-back transactions before wiring the page, then with a real submit on the live URL. A duplicate address returns 409; the form shows the same success message so it does not reveal who has signed up.
**Root cause:** N/A. Design decision.
**Rule going forward:** For a public form writing to Supabase, grant `insert` on the exact columns only, never `select`, and test as `anon` (insert works, select is denied, extra columns are denied) before the page ships. Send `apikey` plus `Prefer: return=minimal`, because without select rights a returned row would fail. Treat 409 as success.
**Applies to:** supabase, datum-strength, any static-page form

## 2026-11-13 — Keep the source for rendered media next to the page
**Context:** The Datum Strength page needed six videos that had been rendered in an earlier session. Only the mp4s existed, in a chat this session could not read, and the script that made them was gone.
**What happened:** The clips had to be rebuilt from scratch. The new ones are filmed from one HTML file with a time-seek function, using real set data exported from the datum repo. The HTML, the render script and the data file are now committed in the datum repo under `site/film/`, and the finished files under `datum/media/` here.
**Root cause:** Rendered output was treated as the deliverable and the source was left in a scratch folder.
**Rule going forward:** When a page depends on generated media, commit the generator and its input data in the same change as the output. Look at one full-size frame per scene before the full render, and check frames pulled from the finished files, not from the drawing code.
**Applies to:** datum-strength, any generated video or image asset

## 2026-11-13 — Datum page: lead with data, app and research; keep hardware generic
**Context:** Repositioning the Datum Strength page for two readers at once: SXSW Pitch reviewers and Zebra.
**What happened:** The first version led with tags and "two antennas, one reader". The hero now says what the product records, and How it works is built around a plot of a real recorded set (readings, bar movement, reps) instead of a hardware list. Hardware is one line: Datum is the software layer and runs on standard RFID readers and tags.
**Root cause:** The page was written from the build log, so it described the rig. The pitch is the data layer.
**Rule going forward:** On Datum pages, show data and the app first, back it with research, and explain how it works with a real plot. Do not state antenna counts, reader models or rig details. Keep hardware to a generic line that reads as complementary to reader vendors.
**Applies to:** datum-strength

## 2026-12-12 — Utility example with a sample rollout map
- What worked: Built the fourth example (utility grid) from the same engine config as the others, and checked all four examples' numbers in jsdom before and after the change.
- What failed: The public map data sites (FEMA risk index, NOAA storm events, USFS canopy, HIFLD line routes) were blocked from the build session, even after they were allowed.
- Root cause of failure: Session network settings; the change did not reach the running session.
- Rule added: When a page needs data the session cannot reach, ship a clearly labeled sample layout only on the owner's word, keep the generator in the project files, and label it in three places (map, fine print, assumptions list).
- Apply next time by: Testing data hosts at the start of the task, before building.
- Applies to: alt-meridian

## 2026-12-12 — Background color: match what the owner sees in the preview
- What worked: Diffing the preview against the live file showed the code was identical, so the difference came from the preview viewer.
- What failed: The preview showed the page on white, while the live site used an off-white (#f7f7f5), and the owner preferred the white.
- Root cause of failure: The preview viewer and the live site render the page background differently.
- Rule added: Site background is #ffffff. When the owner compares preview and live, check the background first.
- Apply next time by: Keeping --bg at #ffffff and checking the live page against the preview after each publish.
- Applies to: alt-meridian

## 2026-12-12 — Site samples moved to the playbook's monthly ramp
- What worked: Checked the engine against the playbook's worked fleet case (NPV $484,535, payback month 26) before publishing; it matched to the dollar.
- What failed: The engine applied each year's ramp level from that year's first month, which overstated early value (fleet payback 16 vs 26).
- Root cause of failure: The ramp was coded as a year step, not the house straight-line monthly ramp (PLAYBOOK C4).
- Rule added: The engine uses rampAt(): straight line from the prior year's level to each year's level at months 12, 24 and 36. Hardcoded sample figures on the home page must be recomputed from the engine after any math change.
- Apply next time by: Running the playbook's AM-EX-01 check (NPV $484,535, m26) after any change to run().
- Applies to: alt-meridian
