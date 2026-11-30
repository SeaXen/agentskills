# Review 01 — Skill.Sea "10/10" Production-Readiness & Update→Live Linkage Audit

| Field | Value |
|---|---|
| **App** | Skill.Sea — Agent Skills Vault & Leaderboard |
| **Root** | `D:\Repo\.agents\Skill.Sea` (repo root `D:\Repo\.agents`, remote `SeaXen/agentskills`, branch `main`) |
| **Live** | https://skill.drsea.top · https://skill.drsea.eu.org · https://skill-sea.drsea.workers.dev |
| **Date** | 2026-11-06 |
| **Reviewer** | review-team (hindsight review — reconstructed from `PLAN-skill-sea.md`, both `AGENTS.md`, and source) |
| **Type** | Fresh scrutiny / adversarial re-verification of claimed quality |

---

## 1. Direct answers to the two questions

### Q1 — "Is my app 10/10?"

**No.** It is a genuinely well-crafted app (true zero-dependency stack, real accessibility scaffolding, 64/64 on its own verification gate, a broad deploy matrix) but it is **not 10/10**, and four findings block that call:

| # | Blocker | One-line proof |
|---|---|---|
| **F3** | **Perf** — every page load pulls a 24.7 MB catalog | Live transfer measured at **2.88 MB brotli / 1.54 s** for `catalog.json` alone; cold visit ≈ **3.2 MB** vs the ≤200 kB/route budget → **~16× over** |
| **F1** | **The update→live linkage is broken by default** | Live `/data/stats.json` returns **20,401 skills / 379 repos @ 2026-11-04**; local build is **20,483 / 380**. The site is **82 skills + 1 repo stale right now** |
| **F2** | **The sync script violates the repo's own hard rule** | `update.py:818` runs `git add -A`; measured blast radius from repo root: **857 untracked dirs / 6,912 untracked files / 215 modified** |
| **F4** | **Latent correctness** — the catalog is not reproducible in CI | `build-catalog.js:6,13` reads `../.agent/skills` (outside the repo) → CI builds a **different catalog** (90 hot-set, 91 skills flipped inactive, different ranking) |

Secondary gate failures: **Gate G (SEO)** — no `robots.txt`, no `sitemap.xml`, no `og:image`, no `twitter:image`; **Gate M** — README references zero screenshots although 7 real PNGs exist; **Gate J** — README links a `./LICENSE` that does not exist in `Skill.Sea/`.

### Q2 — "Link with when update or get new repo?"

**It does not, by default.** The chain is documented as if it were automatic; in reality it depends on three independent bridges, **two of which fail silently**:

```
update.py (reindex / full sync)
   └─> build-catalog.js writes Skill.Sea/data/*.json      ← local only
        └─> git commit + push                             ← pushes JSON to GitHub
             └─> [BRIDGE 1] .git/hooks/pre-push → sync-r2.js --allow-offline
             └─> [BRIDGE 2] .github/workflows/auto-catalog.yml → sync-r2.js (if secret set)

worker.js:23 reads R2 FIRST for /data/*   ← the live site NEVER reads data/*.json from the repo
```

- **Bridge 1 (pre-push hook)** is `exit 0` on any failure and runs `sync-r2.js --allow-offline`, which swallows wrangler auth failures. If `node` is missing it prints a warning and **skips**. Installed and present, but **silent on failure**.
- **Bridge 2 (CI)** is the only reliable path, and it is **conditional on a secret** (`if: env.CLOUDFLARE_API_TOKEN != ''`) and is **currently broken by F4**.
- **The `--deploy` path** (`update.py:794`, `:805`) is the only one that *unconditionally* syncs — but it is opt-in, and `update.py:839`'s help text claims `--reindex` "& sync R2", which is **false** (`--reindex` never calls `sync-r2.js`).

**Observed, not theorised** (read-only live probe, 2026-11-06 12:20 UTC):

```
GET https://skill.drsea.top/data/stats.json → 200
X-Data-Source: cloudflare-r2
{"totalSkills":20401,"totalCategories":38,"totalRepositories":379,
 "activeHotSetCount":130,"lastUpdated":"2026-11-04T02:58:47.516Z"}
```

Local `data/stats.json` / root `AGENTS.md` (verified 2026-11-06): **20,483 / 38 / 380 / 130**. The live bucket holds a **2-day-old snapshot**. A new repo ingested today will not appear on the site until someone manually runs `npm run sync`, passes `--deploy`, or gets the pre-push hook to succeed with valid wrangler auth.

**So: to make an update reach the live site today you must run one of these by hand:**
```bash
cd Skill.Sea && npm run sync          # build-catalog.js && sync-r2.js   ← the honest fix
# or
python update.py --deploy             # syncs R2 + wrangler pages deploy
```

---

## 2. Method & scope (observed vs. untested)

**Observed / measured this session:** `node scripts/verify.js` (64/64 PASS), gzip + brotli byte counts of all four cold assets, `git status` blast radius, `worker.js` / `sw.js` / `functions/data/[[path]].js` / `build-catalog.js` / `sync-r2.js` / `update.py` source, `wrangler.toml` / `_headers` / `_routes.json` / `index.html` head / `manifest.json`, and live HTTP probes of `skill.drsea.top` (headers, ETag, `Server-Timing`, transfer size).

**Not run (environment limits):** Lighthouse, axe-core, multi-browser screenshot capture, load/soak, `test_webapp.py` (requires a manually started server on `127.0.0.1:8080`), and any write/deploy operation. Gates marked **NOT RUN** below are **not passes** — a skipped gate is never a pass.

**No `rig` CLI available in this environment** — findings are reported here and in this artifact instead of chatroom.

---

## 3. Findings

Severity: **MUST-FIX** (blocks ship) · **HIGH** (blocks the "10/10" claim) · **MEDIUM** (fix before next release) · **LOW** · **INFO**

### F3 — MUST-FIX — 24.7 MB catalog fetched on every page load
`src/app.js:312` fetches the entire `catalog.json` (`?v=2.3`) on every cold visit; `app.js:303` also fetches `repositories.json`.

| Asset | Raw | gzip (local) | Live transfer |
|---|---|---|---|
| `catalog.json` | 24.66 MB | 2,799.6 KB | **2.88 MB brotli, 1.54 s** |
| `repositories.json` | 2.25 MB | 229.4 KB | ~0.18 MB |
| `src/app.js` | 78.6 KB | 15.8 KB | — |
| `index.html` | 49.5 KB | 9.7 KB | — |
| **Cold total** | — | **≈3.0 MB** | **≈3.2 MB** |

Budget (Gate B): ≤200 kB gzipped per route. **~16× over.** The 1.54 s transfer alone consumes >60% of the 2.5 s LCP budget on a fast link; on 3G it is >15 s. `PLAN-skill-sea.md` specified the correct architecture — `catalog-summary.json` (~450 KB) + `skills-chunked/` — **which was never built** (plan/as-built divergence). The catalog holds metadata only (no `SKILL.md` bodies — see `build-catalog.js:475-494`), so the split is straightforward: a summary record per skill plus on-demand chunk fetch.
*Fix:* implement the planned split; ship a ≤200 kB summary route and lazy-load detail chunks.

### F1 — HIGH — the default update path never syncs R2
`update.py:794` runs `sync-r2.js` only inside `if deploy:`; `update.py:931-932` derives that from `--deploy` in argv. So bare `python update.py` — the documented "full sync" — rebuilds `data/*.json` and pushes to GitHub but **never uploads to R2**. `worker.js:23` reads R2 first and only falls back to static assets on an R2 miss, so new repos/skills are invisible on the live site. `update.py:839`'s help text ("--reindex … & sync R2") is dishonest: the `--reindex` path (`update.py:887-893`) never calls `sync-r2.js`.
*Observed impact:* live site 82 skills / 1 repo behind local (see §1).
*Fix:* make R2 sync part of the default sync path (or at minimum fail loudly when data changes without a sync); correct the help text.

### F2 — HIGH — `git add -A` in the sync script
`update.py:818`: `subprocess.run(['git','add','-A'], cwd=agents_dir, check=True)`. Root `AGENTS.md` states explicitly: *"Never `git add -A` here. ~857 untracked dirs / ~6,900 files already sit under `library/` — re-clones create flat-named duplicates."* Measured from the repo root: **857 untracked directories (all under `library/`), 6,912 untracked files, 215 modified tracked files** → every automated commit stages **7,127 paths**, including flat-named duplicate skill dirs (`skills/core-tavily-search/` beside `library/core/tavily-search/`). This bloats the repo and pollutes the pre-commit catalog rebuild.
*Note the irony:* `git add -A` is currently one of the few things that pushes new `library/` content into a commit that triggers `auto-catalog.yml`. Tightening this without adding an explicit staging path for new library repos would make the pipeline *less* connected, not more — the two must be fixed together (see F1).
*Fix:* stage explicit paths (`Skill.Sea/data/`, `category/`, plus an explicit allow-list of new `library/<repo>/` dirs); keep a `--stage-new-repos` opt-in for genuinely new clones.

### F4 — HIGH (latent) — the hot-set union is not reproducible in CI
`build-catalog.js:6` `WORKSPACE_DIR = path.resolve(AGENTS_DIR, '..')` → `D:\Repo`; `:13` `HOT_SKILLS_DIR = path.join(WORKSPACE_DIR, '.agent', 'skills')` → `D:\Repo\.agent\skills`, which is **outside the git repo**. `checkSkillsDir` (`:67-76`) silently no-ops when the directory is absent.

- Local build: hot-set = 130 (90 in `.agents/skills/` + 91 in `../.agent/skills/`).
- **CI build** (`auto-catalog.yml` checks out only this repo): `../.agent/skills` does not exist → hot-set = **90**, and the other 91 skills are written with `isActive: false`. Because active skills sort first (`build-catalog.js:517-521`), **ranking also changes**.

So `auto-catalog.yml` would commit and `sync-r2.js` would publish a **regressed catalog**: `activeHotSetCount` 90 instead of 130, 91 skills demoted, leaderboard order shifted. It is currently masked only because the last R2 upload came from a local build (live still shows 130). The next push touching `skills/**`, `library/**`, `category/**` or `build-catalog.js` will flip it — and each local commit will flip it back, producing perpetual `data/*.json` churn.
*Fix:* make the hot-set deterministic and environment-independent — either commit the union list (e.g. `Skill.Sea/data/hotset.json`) as the single source of truth, or have CI read it from the vault repo, or drop the parent-workspace union entirely.

### F5 — MEDIUM — duplicate R2 implementations + ambiguous deploy target
`worker.js:17-56` and `functions/data/[[path]].js:23-60` implement the same R2 streaming + ETag/304 + cache-header logic twice. `_routes.json` still routes `/data/*` to the legacy Pages Function while `wrangler.toml` sets `run_worker_first = ["/data/*"]` — the Function is unreachable on the Worker deploy path, so it is dead code that will silently rot (fix one, forget the other).
Separately, `update.py:805` runs `npx wrangler pages deploy . --project-name=skill-sea`, while `wrangler.toml` declares a **Worker** with custom-domain routes on the *same* two hostnames (`skill.drsea.top`, `skill.drsea.eu.org`). Two mutually exclusive deploy targets claiming the same directory and the same domains — whichever is deployed last wins, and `--deploy` may not update the Worker that actually serves the site. **Untested (no credentials, no writes).**
*Fix:* delete the legacy Pages Function and `_routes.json` include for `/data/*`; pick one deploy target and document it.

### F6 — MEDIUM — service worker caches a 2.9 MB JSON with no cap
`sw.js:37-46` intercepts **every** same-origin GET and `cache.put`s the response — including the 2.88 MB `catalog.json` — with **no size cap and no `.catch()`** on the put (unhandled rejection on quota exhaustion). `CACHE_NAME = 'skill-sea-v3.0'` (`sw.js:2`) and `dataVersion = '2.3'` (`app.js:280`) are **two independent version constants**, neither bumped when data changes, so cache-busting relies entirely on HTTP headers. The precache list uses bare `/data/stats.json` while `app.js` fetches `?v=2.3` — different cache keys, so the precache is dead weight.
*Fix:* exclude `/data/catalog.json` (and anything >1 MB) from `cache.put`; add `.catch()`; derive both version constants from one source.

### F7 — MEDIUM — telemetry polling volume
`app.js:1586-1606`: `setInterval` every **6,000 ms** with `cache: 'no-store'` and a `?t=${Date.now()}` cache-buster, guarded by `document.hidden` (good) and `clearInterval` on re-entry (no leak). But an always-open tab issues ~10 requests/min ≈ **14,400 Worker invocations/day** against the Cloudflare free tier's 100k/day, for a 152-byte payload. `Server-Timing: cfWorker;dur=1122` on the live probe shows real per-request Worker cost.
*Fix:* poll every 60 s, or switch to a `Last-Modified`/ETag conditional request, or use the SW as a revalidation proxy.

### F8 — MEDIUM — SEO & metadata gaps (Gate G)
`index.html` has title, description, keywords, canonical, OG and Twitter tags, `lang="en"`, and 404/SPA fallback verified working — **but**: no `robots.txt`, no `sitemap.xml`, **no `og:image`**, and `twitter:card = summary_large_image` with **no `twitter:image`** (the card will render with no image). No JSON-LD structured data. The meta description still advertises **"18,722+ skills … 370 repositories"** (actual: 20,483 / 380).
*Fix:* add `robots.txt`, `sitemap.xml`, a real `og:image`/`twitter:image`, and generate the meta counts from `stats.json` at build time.

### F9 — MEDIUM — documentation drift & honesty
- `Skill.Sea/AGENTS.md`: "63-point" verification (actual **64**), catalog "20.30 MB (17,145 items)" (actual **24.66 MB / 20,483**), repositories "339" (actual **380**), overview "18,722 skills / 370 repos".
- `package.json` description and `manifest.json` description both still say **18,722+ / 370**.
- README badge says "20,484 Tracked" — **off by one** against `stats.json` (20,483).
- `PLAN-skill-sea.md` describes `catalog-summary.json` and `skills-chunked/`, **neither of which exists**.
- `scripts/verify-fixes.js` is undocumented everywhere; `tests/test_all_functions_mobile_desktop.py` and `tests/test_scroll_and_layout.py` are undocumented and absent from `npm test`.
- `update.py --help` is stale (manual `sys.argv` parsing, not argparse).

### F10 — MEDIUM — delivery gates J & M
README links `./LICENSE` (badge) but `Skill.Sea/LICENSE` **does not exist** (root `LICENSE` does). README references **zero screenshots** — all 8 image refs are shields.io badges — while **7 real screenshots already exist** in `tests/screenshots/` (`desktop_e2e_verified.png`, `mobile_e2e_verified.png`, `polished_light.png`, `polished_dark.png`, …). No `CONTRIBUTING.md`.
*Fix:* point the LICENSE badge at the root file (or copy it), wire the existing PNGs into the README with a contact sheet.

### F11 — LOW — security header & CORS asymmetry
`worker.js:68-72` sets `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` **only on the static-assets branch**; `/data/*` R2 responses get none of them (though `_headers` declares them for all paths, `_headers` does not apply to Worker responses). `server.js:37` sets `Access-Control-Allow-Origin: *` on **every** response, including HTML — unnecessary for a public read-only directory and a mild hardening smell. No `Content-Security-Policy` anywhere.

### F12 — LOW — 2.46 MB of pure whitespace in the shipped catalog
`build-catalog.js:647` writes `JSON.stringify(catalog, null, 2)`. Measured: pretty-printing costs **2,457,961 bytes (9.6%)**; minifying saves ~76 KB brotli. Cosmetic relative to F3, but a one-character fix.

### F13 — INFO — post-sync staleness windows
After a successful R2 sync, returning visitors can see stale data for up to **1 h** (`catalog.json`, `max-age=3600`) or **24 h** (`/data/*.json`, `max-age=86400` — this covers `categories.json` and `repositories.json`). Newly ingested repos may therefore not appear in category filters for a day even after a correct sync. Worth documenting; not a defect.

### F14 — INFO — Worker latency on the data path
Live probe: `Server-Timing: cfEdge;dur=177,cfOrigin;dur=0,cfWorker;dur=1122` for a 152-byte JSON — ~1.1 s of Worker time. Acceptable for a tiny payload, but it means the 2.88 MB catalog stream is built on a slow path; consider R2 custom-domain serving or edge caching for `/data/*`.

---

## 4. Gate scorecard

Scoped to this app (zero-dependency static SPA + Cloudflare Worker + Node static server).

| Gate | Verdict | Evidence / gap |
|---|---|---|
| **A** Cross-browser visual | ⬜ NOT RUN | 7 PNGs exist in `tests/screenshots/`; no fresh multi-browser capture |
| **B** Performance | ❌ **FAIL** | ≈3.2 MB cold JSON; `catalog.json` alone 2.88 MB br / 1.54 s vs ≤200 kB (F3) |
| **C** Design polish | ⬜ UNVERIFIED | Tokens + tabular-nums + focus-visible + reduced-motion verified by `verify.js`; no rubric score, no human sign-off |
| **D** Lighthouse | ⬜ NOT RUN | — |
| **E** Security | ✅ PASS (minor) | Zero runtime deps → nothing to audit; traversal + dotfile blocked with 403 (verified); gaps in F11 |
| **F** Accessibility | 🟡 PARTIAL | Skip-link, landmarks, `role="dialog"`+`aria-modal`, focus-visible, reduced-motion verified; no axe-core run |
| **G** SEO & metadata | ❌ **FAIL** | No `robots.txt`, no `sitemap.xml`, no `og:image`/`twitter:image` (F8) |
| **H** Tests & correctness | ✅ PASS (gaps) | `verify.js` **64/64 PASS**; e2e suites present; no unit tests for fuzzy-search/hash-state logic; 2 undocumented test files |
| **I** Reliability | 🟡 PARTIAL | SPA fallback, 404, traversal blocking all correct; **no `/healthz`** |
| **J** Docs & DX | ❌ **FAIL** | Broken `./LICENSE` link, doc drift (F9, F10), no `CONTRIBUTING.md` |
| **K** Observability | 🟡 PARTIAL | `[observability] enabled = true` in `wrangler.toml`; no structured app logs, no request IDs, no health endpoint |
| **L** Free-tier cost | ✅ PASS (risk) | Everything on free plans; R2 ~25 MB trivial; F7 request-volume risk |
| **M** README + screenshots | ❌ **FAIL** | 0 screenshots referenced; 7 real PNGs unreferenced (F10) |
| **N** Business rules | ➖ N/A | Directory app, no transactional domain rules |
| **O** Load & soak | ⬜ NOT RUN | — |
| **P** Migrations | ➖ N/A | No database; data files are generated artifacts |
| **Q** Privacy & GDPR | 🟡 PARTIAL | No PII collected, no analytics; no privacy policy page reachable |
| **R** i18n & RTL | ➖ N/A | English-only, `lang="en"` declared |
| **S** Screen-reader contract | 🟡 PARTIAL | Dialog roles present; `aria-live` for async updates not verified |
| **T** Payments & email | ➖ N/A | None |
| **U** Code quality | 🟡 PARTIAL | Clean, readable, consistent; duplicate R2 implementations (F5), 2.46 MB whitespace (F12) |

**Blocking gates: B, G, J, M** plus findings **F1, F2, F4** which no single gate captures.

---

## 5. Verdict

**Not 10/10.** Score, honestly: **~7.5/10**.

The craft is real — the zero-dependency constraint is honoured end to end, the accessibility and mobile-native scaffolding is unusually thorough, `verify.js` passes 64/64 on real assertions (data schema, design tokens, WIG compliance, server confinement), and the deploy matrix is genuinely broad. That is not slop.

What blocks the 10/10 is the **data path and the pipeline around it**, and it is exactly what the user asked about: the app's whole value proposition is "the vault, live", and right now the live bucket is two days and 82 skills behind the repo, the automated path that would fix it produces a *different* catalog than a local build, and the sync script stages 7,127 junk paths per commit.

**Merge-blocking (acceptance rule cited):**
1. **F3** — Gate B: JS budget ≤200 kB gzipped per route; measured ≈3.2 MB.
2. **F1** — Gate I/contract: the documented update path must deliver the update; observed live staleness.
3. **F2** — Repo rule violated: root `AGENTS.md` "Never `git add -A` here".
4. **F4** — Gate H/correctness: a build whose output depends on an untracked parent directory is not reproducible, and CI would publish a regressed catalog.

---

## 6. Prioritised remediation

**P0 — make the linkage true (answers Q2)**
1. `build-catalog.js`: make the hot-set deterministic — commit a `hotset.json` (or read the union from the vault repo) so CI and local builds agree. *(F4)*
2. `update.py`: sync R2 on the default path; stage explicit paths instead of `git add -A`; fix the `--reindex` help text. *(F1, F2)*
3. Run `cd Skill.Sea && npm run sync` now to clear the 82-skill live drift.

**P1 — fix the perf gate (F3)**
4. Ship `catalog-summary.json` (~450 KB) + `skills-chunked/` as `PLAN-skill-sea.md` intended; fetch chunks on demand; minify the JSON. *(F3, F12)*
5. Exclude large JSON from the SW cache; add `.catch()`; unify the version constants. *(F6)*
6. Reduce telemetry polling to 60 s or make it conditional. *(F7)*

**P2 — close the gate failures**
7. Add `robots.txt`, `sitemap.xml`, `og:image`, `twitter:image`; generate meta counts from `stats.json`. *(F8)*
8. Wire the 7 existing screenshots into the README; fix the LICENSE link; add `CONTRIBUTING.md`. *(F10)*
9. Delete the legacy Pages Function + `_routes.json` `/data/*` route; pick one deploy target. *(F5)*
10. Refresh all stale counts (AGENTS.md files, `package.json`, `manifest.json`, README badge, PLAN). *(F9)*
11. Apply security headers to the `/data/*` branch; narrow the wildcard CORS. *(F11)*

---

## 7. Evidence appendix

- `node scripts/verify.js` → **"🎉 ALL 64 VERIFICATION CHECKS PASSED!"** (sections: file manifest, catalog integrity 20,483 items, design tokens, WIG/mobile compliance, HTTP server confinement incl. 200/404/403).
- Local sizes: `catalog.json` 25,256.9 KB raw / 2,799.6 KB gzip / 23,246,144 B minified; `repositories.json` 2,304.0 KB / 229.4 KB gzip; `app.js` 78.6 KB / 15.8 KB; `index.html` 49.5 KB / 9.7 KB.
- Live probe `GET /data/catalog.json`: `200`, `Content-Encoding: br`, `size_download=3016255`, `time_total=1.543s`, `ETag: W/"2a5732…"`, `Cache-Control: public, max-age=3600, stale-while-revalidate=86400`.
- Live probe `GET /data/stats.json`: `X-Data-Source: cloudflare-r2`, `Server-Timing: cfWorker;dur=1122`, body `{"totalSkills":20401,…,"lastUpdated":"2026-11-04T02:58:47.516Z"}`.
- `git status --porcelain` from `D:\Repo\.agents`: 215 modified, **857 untracked directories (all `library/`)**, **6,912 untracked files**.
- `Skill.Sea/LICENSE` absent; `robots.txt`, `sitemap.xml`, `CONTRIBUTING.md` absent; `og:image`/`twitter:image` occurrences in `index.html`: **0**.

*All findings above are grounded in source read or live probe this session. Items marked NOT RUN / UNVERIFIED are explicitly not passes.*
