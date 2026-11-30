# Skill.Sea — Remediation Plan & Agent Task Board

**Parent review:** `01-review-fresh-scrutiny.md` (same directory)
**State verified:** 2026-11-06 (re-verified against live source, not against the review snapshot)
**Purpose:** a self-contained, executable work order. Any agent should be able to pick this up, work top-to-bottom, and finish with a verifiable result — without re-deriving the audit.

---

## 0. How to use this document

1. **Read §1 (guardrails) first.** Violating a guardrail is worse than leaving a finding open.
2. **Run §2 preflight.** Record the outputs; they are your baseline.
3. **Work §3 in order.** Tasks are dependency-ordered within each phase. Phases are independently shippable.
4. **Every task has an ACCEPT + VERIFY pair.** Do not mark a task done until its VERIFY command produces the stated result. Paste the output into the task's *Evidence* line.
5. **Never hardcode a count.** Numbers in this repo drift constantly (they changed twice during the review window). Read `Skill.Sea/data/stats.json` at runtime.
6. Update each task's *Status* in §3 (⬜ → ✅) as you go, and paste proof into its *Evidence* line.

**Legend:** 🔴 blocking · 🟠 high · 🟡 medium · ⚪ low/info · ✅ done · ⬜ open

---

## 1. Guardrails (non-negotiable)

| # | Rule | Why |
|---|---|---|
| G1 | **Never `git add -A`.** Stage explicit paths only. `library/` holds ~857 untracked junk dirs (~6,900 files). | Root `AGENTS.md`. Already violated once; the code now does explicit staging (`update.py:1094-1188`). Keep it that way. |
| G2 | **Never hand-edit `Skill.Sea/data/catalog.json`.** Fix `build-catalog.js` and rebuild. | Root `AGENTS.md` incident runbook. |
| G3 | **Zero runtime dependencies.** No React/Vue/Svelte/Tailwind/Webpack/Vite. Pure HTML + CSS custom properties + vanilla ES6. `server.js` uses Node stdlib only. | Root `AGENTS.md` frontend invariants. |
| G4 | **Preserve mobile invariants:** `body { touch-action: pan-y }`; `overscroll-behavior-y: none` only on `.drawer-body`/`.comparator-body`/`.stack-items-list`; `.agent-stack-tray` wrapper `pointer-events: none` with `auto` on children; `font-variant-numeric: tabular-nums` on counts. | Root `AGENTS.md`. |
| G5 | **Never delete non-skill files in `library/<repo>/`.** | Root `AGENTS.md`. |
| G6 | **Never `git commit`/`push`/deploy without asking.** This plan is code-change-only. The user runs the sync/deploy. | No credentials in this environment. |
| G7 | Keep the hot-set reproducible: do not depend on `../.agent/skills/` existing. | See T4. |

---

## 2. Preflight (run before touching anything)

```powershell
# Baseline: the real gate — must stay green after every phase
node Skill.Sea/scripts/verify.js
# Expected: "ALL 64 VERIFICATION CHECKS PASSED"

# Ground truth (never hardcode these)
Get-Content Skill.Sea/data/stats.json

# Sizes you are trying to fix
Get-ChildItem Skill.Sea/data\*.json | Select-Object Name,Length

# Confirm the update pipeline's current staging behaviour (G1)
git status --porcelain -z --untracked-files=all | Measure-Object -Line
```

**Baseline recorded 2026-11-06 (snapshot — re-measure, never copy forward):** `verify.js` = **ALL 64 CHECKS PASSED** · `stats.json` = 21,737 skills / 38 categories / 485 repositories / 131 hot-set (`lastUpdated 2026-11-06T16:55:23.417Z`) · `catalog.json` = 27,529,576 bytes (26,884 KB) · `repositories.json` = 2,470 KB · `categories.json` = 8 KB · `data/` contains **no** `catalog-summary.json` and **no** `skills-chunked/` (confirms F3 still open).

> Note the drift this proves: the same file read 25,257 KB during the audit hours earlier. F3 is **worsening**, not stable — every upstream repo added makes the cold payload bigger. Do not treat any number in this document as durable.

---

## 3. Tasks

### PHASE 1 — Pipeline integrity & data linkage (P0, do first)

> These four tasks are the reason the review failed. Phase 1 is merge-blocking on its own.

---

#### T1 — Close the silent-failure gap in the R2 data path 🔴

- **Finding:** F1 · **Status:** ⬜ OPEN (reframed after cross-checking `skills/agentskillupdater`)
- **Files:** `Skill.Sea/scripts/sync-r2.js`, `.git/hooks/pre-push`, `update.py:1057-1076`, `update.py:1316`, `update.py:1224`
- **Correction to the original finding:** the data→R2 path is **not** missing — it is the **pre-push hook**, which runs `sync-r2.js --allow-offline` on every push. `update.py --deploy` is documented as *worker/static-asset* deploys and is explicitly "never for data". The architecture is sound; `--allow-offline` swallowing auth failures is documented as intentional ("keeps git working without credentials").
- **The real defect** is that the path fails **silently** in three ways:
  1. `.git/hooks/pre-push` is POSIX `sh` and `exit 0`s on any failure.
  2. It skips entirely if `node` is not on `PATH`.
  3. `--allow-offline` swallows wrangler auth failures.
  Net effect: a clone without Cloudflare credentials pushes happily and the live site silently goes stale. **This is exactly what the audit observed** — live was 2 days behind, then caught up once someone synced manually.
- **Real gap worth fixing:** every documented *local* path bypasses the hook, because the hook only fires on push. `python update.py --no-push`, `--reindex --no-push --offline` (the documented "safe local iteration" command), and `--reindex` all rebuild `data/*.json` and never touch R2. `update.py:1224` still claims `--reindex` syncs R2 — false.
- **Change:**
  1. Add an explicit opt-in flag so a push-free local run can still publish: `--sync-r2` → runs `sync-r2.js` at the end of `rebuild_skill_sea_catalog`. Default **off**, so the documented hook-based flow stays primary.
  2. In `update.py`, after a successful push, report the R2 outcome explicitly instead of relying on the hook's silence (run `sync-r2.js` and print its exit code, or verify live `stats.json` matches local).
  3. Fix the `--reindex` help text at `update.py:1224` — it must not claim an R2 sync it does not perform.
- **Accept:** `python update.py --reindex --no-push --offline --sync-r2` publishes and reports the outcome; a credential-less push reports that the live site was **not** updated.
- **Verify:** `python update.py --reindex --no-push --offline` (no `--sync-r2`) must warn that R2 was not synced. With `--sync-r2`, `Invoke-WebRequest https://skill.drsea.top/data/stats.json` must match local.
- **Rollback:** additive flag + two hunks; the hook flow is untouched.
- **Evidence (fill in when done):**
- **Operational note (from the skill):** the agent harness kills backgrounded runs over ~3 minutes — full discovery (12–24 h) must run in the user's own terminal.

---

#### T2 — Make a failed R2 sync loud, not silent 🟠

- **Finding:** F1 (companion) · **Status:** ⬜ OPEN
- **Files:** `.git/hooks/pre-push`, `Skill.Sea/scripts/sync-r2.js`
- **Problem:** the pre-push hook `exit 0`s on any failure and skips if `node` is missing, so a failed upload is indistinguishable from a successful one. `--allow-offline` intentionally swallows auth errors for offline use — but that same flag is what makes the failure invisible in the normal case.
- **Change:** keep `--allow-offline` (portability depends on it), but make the hook *report*: print a prominent warning when the sync did not run or failed — e.g. `⚠️ R2 sync did not complete — https://skill.drsea.top is NOT updated. Run: cd Skill.Sea; npm run sync` — and have `sync-r2.js` exit non-zero on a genuine upload failure (as opposed to an intentional offline skip), so the hook can distinguish the two.
- **Accept:** a push with a broken `CLOUDFLARE_API_TOKEN` prints the warning; a push with no credentials at all prints the warning; a successful sync prints a confirmation line.
- **Verify:** temporarily set `CLOUDFLARE_API_TOKEN=bogus` and run the hook body by hand (`.git/hooks/pre-push`); confirm the warning. Restore.
- **Rollback:** hook is a leaf script.
- **Evidence (fill in when done):**

---

#### T3 — Guard the explicit-staging logic with a regression test 🟡

- **Finding:** F2 · **Status:** ✅ FIXED in source — defense-in-depth only
- **Files:** `update.py:1094-1188`
- **Verified current state:** `git add -A` is gone. Staging is now explicit: untracked paths are staged only if they start with `skills/`, `category/`, `Skill.Sea/data/`, or match a prefix derived from `library/skills_index.json`; staging goes through `git add --pathspec-from-file=-` in ≤20 000-char chunks with `:(literal)` pathspec escaping; a stale `.git/index.lock` is auto-cleared when no `git.exe` is running. This matches the documented hard rule and pitfalls #2/#3 in `skills/agentskillupdater` — it is enforced and battle-tested, not an accident.
- **Change (optional):** add a unit test (`tests/test_update_staging.py`) that feeds a synthetic `git status --porcelain -z` blob containing `library/junk-flat-duplicate/...` and asserts it lands in the *skipped* set, and that `skills/foo` lands in *staged*.
- **Accept:** the test fails if anyone reintroduces `add -A` or widens the staging predicate.
- **Verify:** `python -m pytest tests/test_update_staging.py -q`
- **Rollback:** delete the test file.
- **Evidence (fill in when done):**

---

#### T4 — Make the hot-set deterministic and CI-reproducible 🟠

- **Finding:** F4 · **Status:** ⬜ OPEN (reframed after cross-checking `skills/agentskillupdater`)
- **Files:** `Skill.Sea/scripts/build-catalog.js:6`, `:13`, `:67-76`, `:77-78`
- **Correction:** the `existsSync` guard on the parent hot-set dir is **intentional and documented** — "machine-specific paths (the Managment workspace, the parent `.agent/skills`) are gracefully skipped when absent, so any clone runs `python update.py` successfully." Do **not** remove it.
- **The consequence is still real:** `HOT_SKILLS_DIR` resolves to `D:/Repo/.agent/skills` — **outside this git repo**. Local hot-set = 131 (90 + 91); on GitHub Actions it is 90, and the missing skills get `isActive:false` plus a different active-first sort order (`build-catalog.js:517-521`). `auto-catalog.yml` rebuilds and commits the catalog on every push touching `skills/**`, so a CI-triggered rebuild publishes a **regressed** catalog; the next local commit flips it back → perpetual `data/*.json` churn.
- **Fresh evidence (2026-11-06):** between two reads the hot-set moved 130 → 131 and totals moved 21,654 → 21,737 skills / 484 → 485 repos, while `AGENTS.md`'s "Verified" line was hand-edited. This is the union-of-two-directories fragility in action.
- **Change:** add determinism **without** removing portability:
  1. Commit a manifest (`Skill.Sea/data/hotset.json`) listing the exact hot-set skill names, generated locally once from the current union.
  2. `build-catalog.js` prefers the manifest; falls back to the two directories only when it is absent (preserving the documented portability path).
  3. **Warn loudly** (do not silently no-op) when `HOT_SKILLS_DIR` is missing, so a divergent build is visible.
- **Accept:** `HOT_SKILLS_DIR` moved aside → `node Skill.Sea/scripts/build-catalog.js` produces byte-identical `data/catalog.json` and the same `activeHotSetCount`.
- **Verify:**
  ```powershell
  node Skill.Sea/scripts/build-catalog.js
  Copy-Item Skill.Sea/data/catalog.json $env:TEMP\catalog-a.json
  Rename-Item D:\Repo\.agent .agent-off   # temporarily move the parent hot-set dir
  node Skill.Sea/scripts/build-catalog.js
  Compare-Object (Get-Content $env:TEMP\catalog-a.json) (Get-Content Skill.Sea/data/catalog.json)
  Rename-Item D:\Repo\.agent\.agent-off .agent     # RESTORE
  ```
- **Rollback:** delete `hotset.json` and the read block.
- **Evidence (fill in when done):**

---

#### T5 — Clear the live/local drift (operator action) 🔴

- **Finding:** F1/F13 · **Status:** ⬜ OPEN (verify, then run)
- **Verified current state:** live `stats.json` **does** match local (`21,654 / 38 / 484 / 130`, `lastUpdated 2026-11-06T16:21:44.441Z`), so the drift is currently **0** — someone synced after the audit. Re-check before acting; do not assume.
- **Change:** none in code. After T1+T2 land, this becomes automatic.
- **Accept:** `Invoke-WebRequest https://skill.drsea.top/data/stats.json` body equals local `stats.json`.
- **Verify:** as in T1's verify step.
- **Note:** this is the one step that needs credentials — hand it to the user (`cd Skill.Sea; npm run sync`).
- **Rollback:** nothing to revert — no code is changed. If a sync published wrong data, fix locally and re-sync (never hand-edit `catalog.json`; rebuild it).
- **Evidence (fill in when done):**

---

### PHASE 2 — Performance & caching (P1)

#### T6 — Split the catalog so a page load stops fetching 24.7 MB 🔴

- **Finding:** F3 · **Status:** ⬜ OPEN (re-verified: `data/` still contains only `catalog.json`, `categories.json`, `repositories.json`, `stats.json`)
- **Files:** `Skill.Sea/scripts/build-catalog.js` (emit), `Skill.Sea/src/app.js:303` and `:312` (consume)
- **Measured:** `catalog.json` 25,256.9 KB raw / 2,799.6 KB gzip; `repositories.json` 2,304.0 KB / 229.4 KB gzip; `app.js` 15.8 KB gzip; `index.html` 9.7 KB gzip. Cold total ≈ **3.0 MB gzip** against a ≤200 kB/route budget — ~16× over. `PLAN-skill-sea.md` specified `catalog-summary.json` (~450 KB) + `skills-chunked/`; **never built**. The catalog is metadata-only (`build-catalog.js:475-494`, no SKILL.md bodies), so the split is cheap.
- **Change:**
  1. In `build-catalog.js`, additionally emit:
     - `catalog-summary.json` — one light record per skill: `name`, `category`, `repository`, short `description` (truncate to ~200 chars), `tags`, `isActive`, `url`. Target ≤ 450 KB gzipped.
     - `skills-chunked/<key>.json` — full records bucketed by first character of the lowercase name (or by category), ~26 files.
  2. **Keep `catalog.json`** — `verify.js`, the tests, and any API consumers read it. Do not delete it.
  3. In `app.js`, replace the whole-catalog fetch with: load `catalog-summary.json` (renders the list), then fetch only the chunk(s) needed when a detail drawer opens (cache chunks in memory afterwards).
  4. Bump `dataVersion` (`app.js:280`) to `2.4` — the data contract changed (see T9).
- **Accept:** cold first load transfers ≤ 500 KB gzipped total; opening a skill detail transfers ≤ 100 KB; search/filter still operate over the full skill set.
- **Verify:**
  ```powershell
  node Skill.Sea/scripts/verify.js          # must stay 64/64
  node Skill.Sea/server.js                  # separate shell
  # then measure with curl (gzip/br negotiated):
  curl -s -H "Accept-Encoding: gzip, br" -o NUL -w "summary=%{size_download}\n" http://127.0.0.1:8080/data/catalog-summary.json
  ```
- **Rollback:** `app.js` fetch swap is one block; keep the old code behind the version constant for one release.
- **Evidence (fill in when done):**

---

#### T7 — Minify the generated JSON ⚪

- **Finding:** F12 · **Status:** ⬜ OPEN
- **Files:** `Skill.Sea/scripts/build-catalog.js:647-649`, `:674`
- **Problem:** `JSON.stringify(catalog, null, 2)` wastes 2,457,961 bytes (9.6% of the file) — ~76 KB of brotli on every download.
- **Change:** drop the indentation argument for the three large files (`catalog.json`, `categories.json`, `repositories.json`). Keep `stats.json` pretty — it is human-read and tiny.
- **Accept:** `catalog.json` shrinks by ~2.4 MB; `verify.js` still passes (it parses JSON, not formatting).
- **Verify:** re-measure sizes from §2; diff `verify.js` output.
- **Rollback:** one-token revert.
- **Evidence (fill in when done):**

---

#### T8 — Stop the service worker from caching 2.9 MB 🟡

- **Finding:** F6 · **Status:** ⬜ OPEN (re-verified: `sw.js` unchanged)
- **Files:** `Skill.Sea/sw.js:32-48`
- **Problems (all still present):**
  - `cache.put` on **every** same-origin GET, including the 2.88 MB catalog — unbounded Cache Storage growth, quota pressure.
  - `caches.open(...).then(cache => cache.put(...))` at `sw.js:42` has **no `.catch()`** → unhandled rejection on quota exhaustion.
  - Precached `/data/stats.json` (`sw.js:9`) is a bare path while `app.js` fetches `?v=2.3` — different cache keys, so the precache entry is dead weight.
  - `CACHE_NAME = 'skill-sea-v3.0'` and `dataVersion = '2.3'` are two independent, never-bumped constants.
- **Change:**
  1. Skip caching for large payloads: `if (networkRes.ok && url.pathname.startsWith('/data/') && !url.pathname.includes('catalog'))` — or a byte guard via `Content-Length` when present.
  2. Add `.catch(() => {})` to the `cache.put` chain.
  3. Precache with the same versioned URLs `app.js` uses.
  4. Unify versioning (see T9).
- **Accept:** DevTools → Application → Cache Storage shows no multi-MB entry; no unhandled rejection in the console on a quota-constrained profile.
- **Verify:** load the page with an artificial storage quota, check console; list cache keys.
- **Rollback:** `sw.js` is a leaf file; bump `CACHE_NAME` to force re-install.
- **Evidence (fill in when done):**

---

#### T9 — Single source of truth for the data version 🟡

- **Finding:** F6 (companion) · **Status:** ⬜ OPEN
- **Files:** `Skill.Sea/src/app.js:280`, `Skill.Sea/sw.js:2`
- **Problem:** `dataVersion = '2.3'` and `CACHE_NAME = 'skill-sea-v3.0'` drift independently; cache-busting relies entirely on HTTP headers.
- **Change:** create `Skill.Sea/version.js`:
  ```js
  const SKILL_SEA_VERSION = '2.4';
  ```
  Load it in `index.html` before `app.js` (classic script, sets `window.SKILL_SEA_VERSION`), and in `sw.js` via `importScripts('./version.js')`; build `CACHE_NAME` from it. Add a `verify.js` assertion that both consumers resolve the same value.
- **Accept:** changing one constant changes both cache keys; `verify.js` enforces it.
- **Verify:** `node Skill.Sea/scripts/verify.js`
- **Rollback:** revert to the two constants.
- **Evidence (fill in when done):**

---

#### T10 — Reduce telemetry polling cost 🟡

- **Finding:** F7 · **Status:** ⬜ OPEN (re-verified: `app.js:1586-1589` — `setInterval`, `cache:'no-store'`, `?t=${Date.now()}`)
- **Files:** `Skill.Sea/src/app.js` (telemetry poll block ~1586-1606); header source is `Skill.Sea/scripts/sync-r2.js` + `_headers` — no change needed there
- **Measured:** a 6 s interval on an always-open tab ≈ 14,400 Worker invocations/day per visitor, for a 152-byte payload, against Cloudflare's 100 k/day free tier. Live probe showed `Server-Timing: cfEdge;dur=177,cfWorker;dur=1122`.
- **Note:** the `document.hidden` guard and the `clearInterval`-on-re-entry are both correct — no leak. Only the cost is wrong.
- **Change:** raise the interval to 60 000 ms and let HTTP caching do the work — drop `?t=Date.now()` and `cache:'no-store'` so the `ETag`/`304` path in `worker.js:44-48` and the `max-age=60, stale-while-revalidate=300` header on `stats.json` actually apply.
- **Accept:** an idle visible tab issues ≤ 1,440 requests/day instead of ~14,400; a stats change still appears within ~60 s.
- **Verify:** DevTools Network, filter `stats.json`, observe 304s and the request rate over 2 minutes.
- **Rollback:** one-line revert.
- **Evidence (fill in when done):**

---

### PHASE 3 — SEO, docs, packaging, hardening (P2)

#### T11 — Add `robots.txt` and `sitemap.xml` 🟡

- **Finding:** F8 · **Status:** ⬜ OPEN (re-verified: neither file exists at `Skill.Sea/`)
- **Files:** new `Skill.Sea/robots.txt`, new `Skill.Sea/sitemap.xml`
- **Change:**
  - `robots.txt`:
    ```
    User-agent: *
    Allow: /
    Sitemap: https://skill.drsea.top/sitemap.xml
    ```
  - `sitemap.xml`: enumerate real routes from `app.js`'s `handleRoute` (the app is hash-routed, so path routes may be few — default to `/` plus any path-based routes; do not invent URLs). Include `<lastmod>` from `data/stats.json`'s `lastUpdated`.
  - Both are static assets served by `env.ASSETS` in `worker.js:59`, and neither contains a `.`-less path, so the SPA fallback (`worker.js:63`) will not shadow them.
- **Accept:** `GET /robots.txt` and `GET /sitemap.xml` return 200 with the correct content type; no SPA-fallback HTML.
- **Verify:** `curl -sI https://skill.drsea.top/robots.txt` (after the user deploys) or locally `curl -sI http://127.0.0.1:8080/robots.txt`.
- **Rollback:** delete the files.
- **Evidence (fill in when done):**

---

#### T12 — Add social/share metadata 🟡

- **Finding:** F8 · **Status:** ⬜ OPEN
- **Files:** `Skill.Sea/index.html` (head), new `Skill.Sea/assets/og-image.png`
- **Verified present:** `<title>` (line 6), meta description (line 7 — already self-healed to 21,654), canonical (line 20), `lang`.
- **Missing:** `og:image` (0 occurrences), `twitter:image` (a `twitter:card=summary_large_image` with no image), JSON-LD.
- **Change:** add `og:image` / `og:image:width` / `og:image:height` / `og:url` / `og:site_name` / `twitter:image`; generate a real 1200×630 image (a rendered screenshot or a composed card — do not link a shields.io badge); add JSON-LD `WebSite` + `Dataset` describing the catalog. Keep the description generated from `stats.json` via the existing self-heal path so it cannot go stale.
- **Accept:** every OG/Twitter tag has a counterpart image tag; `og:image` resolves 200 with an image content type.
- **Verify:** `curl -sI <og:image URL>`; re-run any SEO checker.
- **Rollback:** head-only edits.
- **Evidence (fill in when done):**

---

#### T13 — Fix the remaining documentation drift 🟡

- **Finding:** F9 · **Status:** ⬜ PARTIALLY OPEN
- **Files:** `Skill.Sea/AGENTS.md:52`, `:78`; `Skill.Sea/README.md:8`; `update.py:780-854` (`sync_frontend_doc_numbers`)
- **Verified current state — good news first:** `sync_frontend_doc_numbers()` (`update.py:780`) self-heals counts across `AGENTS.md`, `README.md`, `PRODUCT.md`, `Skill.Sea/README.md`, `Skill.Sea/PRODUCT.md`, `Skill.Sea/AGENTS.md`, `Skill.Sea/package.json` using number-agnostic regexes (~28 spots across 9 files, per `skills/agentskillupdater`). `index.html`'s meta description is already correct.
- **Still stale — genuine errors:**
  1. `Skill.Sea/AGENTS.md:52` — "63-point automated verification test suite" and `:78` — "63 checks". Actual: **64**. A plain factual error, not a lag.
  2. `AGENTS.md:63` documents `--deploy` as `wrangler pages deploy . --project-name=skill-sea`, but the code runs `npx wrangler deploy` (Worker) at `update.py:1080`.
  3. `scripts/verify-fixes.js` is undocumented everywhere.
  4. `tests/test_all_functions_mobile_desktop.py` and `tests/test_scroll_and_layout.py` are undocumented and absent from `npm test`.
- **Lag, not a bug:** `Skill.Sea/README.md:8` badge `Skills-21,655_Tracked` vs `stats.json`'s 21,654 — the skill documents that "README/AGENTS.md prose numbers are auto-refreshed by the pipeline but can lag one run behind stats.json." It self-heals on the next run; no code change needed, but add a self-heal rule for the badge format so it converges immediately.
- **Stale-number sweep** (from the skill, run after every update): grep the 9 doc/frontend files for `18,722|20,483|17,145|25,695|20\.30|\b339\b|\b370\b` — expect zero genuine hits. Note the audit's own measured values (20,483 / 380) are now themselves stale.
- **Change:** correct the two counts; add a self-heal rule for the badge pattern (`Skills-[\d,]+_Tracked`); fix the `--deploy` row; document `verify-fixes.js` and the two test files; wire them into `npm test`.
- **Accept:** no literal skill/repo count in any `.md` disagrees with `stats.json`; `npm test` runs every test file in `tests/`.
- **Verify:** `grep -rn "63" Skill.Sea/AGENTS.md`; `npm test`; re-run `python update.py --reindex --no-push --offline` and confirm `git diff` on the docs is empty (idempotent self-heal).
- **Rollback:** docs-only.
- **Evidence (fill in when done):**

---

#### T14 — Ship the README properly (license + screenshots) 🟡

- **Finding:** F10 · **Status:** ⬜ OPEN
- **Files:** `Skill.Sea/README.md`, new `Skill.Sea/LICENSE`, new `CONTRIBUTING.md`
- **Verified current state:** the README's License badge links `./LICENSE`, but **`Skill.Sea/LICENSE` does not exist** (root `LICENSE` is tracked). The README contains **0 screenshots** — all 8 image references are shields.io badges — while **7 real PNGs are tracked in git** and unreferenced: `desktop_e2e_verified.png`, `mobile_e2e_verified.png`, `polished_light.png`, `polished_dark.png`, `polished_stats_verified.png`, `polished_stats_dark_verified.png`, `hotset_fixed_verified.png` (all under `Skill.Sea/tests/screenshots/`). No `CONTRIBUTING.md` anywhere.
- **Change:**
  1. Add `Skill.Sea/LICENSE` — copy the root `LICENSE` (verify it is MIT and that the copyright holder/year are right before copying).
  2. Add a Screenshots section to the README referencing the 7 existing PNGs with relative paths, grouped (desktop / mobile / light / dark), each with alt text.
  3. Add `CONTRIBUTING.md` covering the zero-dep rule, the `git add -A` prohibition, and the `verify.js` gate.
- **Accept:** every image link in the README resolves on disk; the License badge target exists.
- **Verify:** open the README rendered (or check each relative path with `Test-Path`); run a markdown link checker if one is available.
- **Rollback:** additive files + one README section.
- **Evidence (fill in when done):**

---

#### T15 — Delete the dead Pages Function path 🟡

- **Finding:** F5 · **Status:** ⬜ PARTIALLY OPEN
- **Files:** `Skill.Sea/functions/data/[[path]].js`, `Skill.Sea/_routes.json`, `Skill.Sea/wrangler.toml`
- **Verified current state:** `worker.js:17-56` and `functions/data/[[path]].js:23-60` are still **duplicate implementations** of the same R2-stream + ETag/304 + cache-header logic. `_routes.json` still `include`s `/data/*`, which is unreachable because `wrangler.toml` sets `run_worker_first=["/data/*"]`.
- **Good news:** the deploy-target conflict flagged in the review is **resolved in code** — `update.py:1080` now runs `npx wrangler deploy` (Worker), not `wrangler pages deploy`. Only the `AGENTS.md:63` doc row is stale (covered by T13).
- **Change:** delete `Skill.Sea/functions/` and remove the `/data/*` include from `_routes.json` (or delete `_routes.json` if nothing else needs it). Before deleting, diff the two implementations and port anything the Worker lacks.
- **Accept:** one implementation of the `/data/*` logic; `wrangler deploy` succeeds; `/data/stats.json` still returns `X-Data-Source: cloudflare-r2`.
- **Verify:** after the user deploys, `curl -sI https://skill.drsea.top/data/stats.json`.
- **Rollback:** `git checkout` the two paths.
- **Evidence (fill in when done):**

---

#### T16 — Apply security headers to `/data/*` responses 🟡

- **Finding:** F11 · **Status:** ⬜ OPEN (re-verified)
- **Files:** `Skill.Sea/worker.js:29-50`, `Skill.Sea/server.js:37`
- **Problem:** `worker.js:68-72` sets `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` **only on the static-assets branch**. R2 responses (`worker.js:29-42`) get `Access-Control-Allow-Origin: *` and none of them. `_headers` does not apply to Worker-generated responses. `server.js:37` sets `Access-Control-Allow-Origin: *` on **every** response, including HTML.
- **Change:** hoist the three security headers so they are set on **all** responses (assets *and* R2), before the branch returns. Narrow CORS: keep `*` on the JSON data endpoints if cross-origin reads are intended, but remove it from HTML/CSS/JS.
- **Accept:** `curl -sI https://skill.drsea.top/data/stats.json` shows `x-content-type-options: nosniff`, `x-frame-options: SAMEORIGIN`, `referrer-policy`.
- **Verify:** the same curl against both `/` and `/data/catalog.json`.
- **Rollback:** one hunk in `worker.js`.
- **Evidence (fill in when done):**

---

#### T17 — Document the staleness windows ⚪

- **Finding:** F13/F14 · **Status:** ⬜ OPEN (info-level)
- **Files:** `Skill.Sea/AGENTS.md`, `README.md`
- **Problem:** after a *correct* sync, `catalog.json` is cached up to 1 h (`max-age=3600`) and `categories.json`/`repositories.json` up to **24 h** (`_headers:17-20`, `worker.js:41`) — so a new repository can take a day to appear in the filters. The 1.5 s live `catalog.json` transfer and `cfWorker;dur=1122` for a 152-byte file also suggest the Worker path is a bottleneck under the big stream.
- **Change:** document the windows explicitly in `AGENTS.md` (so "it's not showing up" is a known, expected state, not a bug report), and consider lowering `categories.json`/`repositories.json` to `max-age=300, stale-while-revalidate=3600`. Evaluate an R2 custom domain or edge caching for `catalog.json` if the perf work in T6 does not resolve the latency.
- **Accept:** the cache windows are written down and match the code.
- **Verify:** read-back of `_headers` vs `worker.js`.
- **Rollback:** docs-only.
- **Evidence (fill in when done):**

---

## 4. Suggested commit sequence

Each step is independently reviewable and leaves the tree green (`verify.js` 64/64).

1. `fix(update): sync R2 by default and fail loudly` — T1, T2
2. `test(update): guard explicit staging against git add -A` — T3
3. `fix(catalog): deterministic hot-set via committed manifest` — T4
4. `perf(catalog): emit summary + chunks, stop shipping 24.7 MB` — T6, T7
5. `fix(sw): stop caching the catalog, unify version constant` — T8, T9
6. `perf(app): 60s telemetry with ETag revalidation` — T10
7. `feat(seo): robots, sitemap, social metadata` — T11, T12
8. `docs: correct counts, document tests, add LICENSE/CONTRIBUTING/screenshots` — T13, T14, T17
9. `refactor(worker): single /data implementation, security headers everywhere` — T15, T16

Do **not** commit or push without asking the user (G6). Do **not** run the R2 sync or `wrangler deploy` yourself (T5 is theirs).

---

## 5. Definition of done

- [ ] `node Skill.Sea/scripts/verify.js` → **ALL 64 CHECKS PASSED**
- [ ] `npm test` (in `Skill.Sea/`) runs every test file in `tests/`, green
- [ ] Cold first load ≤ 500 KB gzipped total (was ≈3.0 MB)
- [ ] `python update.py --offline --no-push` ends with a **visible** R2 sync outcome
- [ ] `build-catalog.js` output is identical with and without `../.agent/skills`
- [ ] `robots.txt` + `sitemap.xml` + `og:image` + `twitter:image` all resolve 200
- [ ] No count in any `.md` or in `index.html` disagrees with `stats.json`
- [ ] README renders ≥3 screenshots; `Skill.Sea/LICENSE` and `CONTRIBUTING.md` exist
- [ ] Exactly one implementation of the `/data/*` R2 path
- [ ] Security headers present on both `/` and `/data/*`
- [ ] Zero new runtime dependencies; all mobile invariants intact (G3, G4)
- [ ] Live `stats.json` == local `stats.json`

---

## 6. Appendix — quick reference

**Ground truth (read, never hardcode):**

| Fact | Source |
|---|---|
| totals | `Skill.Sea/data/stats.json` |
| per-skill records | `Skill.Sea/data/catalog.json` |
| repo cards | `Skill.Sea/data/repositories.json` |

As of 2026-11-06 the values were **21,737 skills · 38 categories · 485 repositories · 131 hot-set** — and they had already changed twice earlier the same day (21,654 / 484 / 130 → 21,737 / 485 / 131, with `AGENTS.md`'s "Verified" line hand-edited in between). Treat **any** number in prose as suspect, including the ones in this file.

**Operational constraints (from `skills/agentskillupdater`):**
- The agent harness kills backgrounded runs over ~3 minutes. Full discovery is a 12–24 h job and **must run in the user's own terminal**. `python update.py --offline` ≈ 3 min; `--reindex --no-push --offline` ≈ 1–2 min.
- `--deploy` is for `worker.js`/static-asset changes **only, never for data** — data reaches R2 via the pre-push hook.
- Post-run protocol: `git rev-parse HEAD` == `origin/main`; `verify.js` 64/64; live `stats.json` == local (60 s CDN cache on stats.json means brief staleness is expected); stale-number sweep; clean `git status`.

**Useful commands:**

```powershell
node Skill.Sea/scripts/verify.js                          # the real gate (64 checks)
cd Skill.Sea; node server.js                              # local server, port 8080
python Skill.Sea/tests/test_webapp.py                     # needs the server already running
python update.py --reindex --no-push --offline            # safe local iteration
cd Skill.Sea; npm run sync                                # build + R2 upload (needs creds)
```

**Endpoints:** `https://skill.drsea.top` (primary) · `https://skill.drsea.eu.org` (mirror) · `https://skill-sea.drsea.workers.dev` (worker direct)

**Known-unknowns (not verified in this review — do not claim them as passing):** Lighthouse, axe-core, multi-browser visual capture, load/soak, and `tests/test_webapp.py` (requires a running server on `127.0.0.1:8080`).

---

*Companion evidence: `01-review-fresh-scrutiny.md` — findings F1–F14 with file:line citations, the gate scorecard, and the measured evidence appendix. Section numbers there are independent of this document's.*
