# Handoff brief: agent.gf.cx becomes what claude.gf.cx was

**For:** Gemini CLI (Google), as primary agent from 2026-11-28
**From:** Claude Code (Anthropic), outgoing
**Owner:** Dan · **Written:** 2026-11-28 (v2)
**Status:** nothing in this brief has been changed yet. Everything below was checked read-only.

## 1. The goal

Dan is removing the "claude" brand from his portfolio. Anthropic becomes one *vendor* among others.

1. **Remove the current agent.gf.cx page** (the "Watch list" hub served by the `agent-gfcx` Worker). Dan, 2026-11-28: *"https://agent.gf.cx/ this page can be removed and replaced with what was claude.gf.cx prior."*
2. **agent.gf.cx serves what claude.gf.cx serves today**, at the same paths:

   | Path on agent.gf.cx | Content |
   |---|---|
   | `/` | the usage cockpit, retitled **"agent usage cockpit"** |
   | `/work/` | the work log |
   | `/ship/` | the ship notes |

3. **claude.gf.cx redirects (301)** to the same path on agent.gf.cx.
4. **Add `/vendors/`**: Anthropic vs Google spend, jobs and ratings (§5).
5. **Both hostnames stay owner-only.** Nothing may become publicly readable.

Dan's words: *"I am driving claude out of everything, the brand is now just a 'vendor'."* Also: *"rather than claude usage cockpit - agent usage cockpit"*.

**Approach:** move the `agent.gf.cx` custom domain from the Worker to the existing Pages project `claude-gf-cx`, which already holds all the content and is fed by Dan's scripts. No content moves and no scripts break. Repo, project and script renames are a **later, separate** job (§7).

## 2. Read these first (sources of truth)

| What | Where |
|---|---|
| Dan's global rules (the Gate, surface baseline, ops baseline, work-log rule) | `~/.claude/CLAUDE.md` |
| Memory index (one line per fact; open the linked file for detail) | `~/.claude/projects/-Users-dansellars/memory/MEMORY.md` |
| This evaluation (baseline, rating, measurement gaps) | `~/.claude/projects/-Users-dansellars/memory/project_ai_vendor_eval_2026-11-28.md` |
| claude.gf.cx repo (this is where the work happens) | `~/Code/claude.gf.cx` (README.md, `functions/_middleware.ts`, `_redirects`, `.github/workflows/deploy.yml`, `wrangler.toml`) |
| The Worker currently on agent.gf.cx | `~/Code/agent-gf-cx` (CLAUDE.md, `wrangler.toml`, `src/`) |
| New-page starter (fonts, tokens, sky-wash band, page header, favicon, og card, made-with footer) | `curl -sL https://assets.gf.cx/new-page/template.html` (`-L` is required, or the body comes back empty) |
| Shared UI pieces (check before writing any CSS) | `~/Code/assets.gf.cx` (cards/, record-cards/, sortable-table/, status-pill/, …) |
| Page lint (blocks pushing a NEW page without the sky-wash band) | memory `reference_gfcx_page_lint_hooks_2026-11-25.md`, `~/bin/gfcx_page_lint.py` |
| Spend report, the source for /vendors/ | `~/Desktop/ai-spend-2026.pdf`, with the numbers in §5 below |

## 3. What's already true (verified 2026-11-28)

### claude.gf.cx: Cloudflare **Pages** project `claude-gf-cx` (this becomes agent.gf.cx)
- **Repos:** GitHub `xlab-co/claude-gf-cx`; local `~/Code/claude.gf.cx`.
- **Domains today:** `claude-gf-cx.pages.dev` and `claude.gf.cx`. No production env vars.
- **Content:** `index.html` (cockpit), `work/index.html` + `work/jobs.json` (work log), `ship/index.html`, `404.html`, `docs/`, `functions/` (`_middleware.ts`, `cf.ts`, `ip.ts`, `trace.ts`).
- **`_redirects`:** `/work-log*` → `/work…` (301). `ship/index.html` line 82 links `/` (labelled "claude.gf.cx") and `/work-log/`.
- **⚠️ Host lock:** `functions/_middleware.ts` allows **only** Host `claude.gf.cx` and returns 403 for everything else, including `pages.dev`. This is deliberate, because Access doesn't reliably cover `*.pages.dev` (memory `reference_pages_dev_access_gap_host_lock_middleware_2026-07-20`). **`agent.gf.cx` must be added to `ALLOWED_HOSTS` before the domain is moved,** or the new hostname returns 403.
- **Two deploy paths, and both publish `functions/`:**
  1. **Push to main → CI.** Ships `git archive HEAD` only: committed files, never the working tree.
  2. **`~/bin/claude_usage_dashboard.py --deploy`** (launchd, from Dan's Mac). Bakes the cockpit into `~/Code/claude.gf.cx/index.html` and runs `wrangler pages deploy` on the **working tree**. That's why `index.html` is always uncommitted.
  - ⚠️ So a CI push publishes the *committed* (older) cockpit until the next local bake. After every push to claude-gf-cx main, run `python3 ~/bin/claude_usage_dashboard.py --deploy` to put the fresh cockpit back. New pages (like `vendors/`) must be **committed**, or CI deploys will drop them (memory `reference_keyless_cutover_drops_dirty_tree_pages_2026-11-10`).
- **Cloudflare Access app:** `claude.gf.cx — owner only` (id `56ed38a3-e226-42f9-8b06-791538df9ffa`).

### agent.gf.cx today: Cloudflare **Worker** `agent-gfcx` (being removed from the domain)
- **Repos:** GitHub `xlab-co/agent-gf-cx`; local `~/Code/agent-gf-cx` (main, matches origin).
- ⚠️ **Do NOT edit `~/Code/agent.gf.cx`.** It's a second clone on the unmerged branch `mcp-transactive`, which already plans to "Retire price-watcher; scaffold MCP transactive Worker".
- **The Worker also runs a daily cron** (05:00 and 09:00 UTC): the Mac mini refurb price watcher, which alerts by Resend email. It keeps its KV history, secrets `RESEND_*` and `[observability]`.
- **Custom domain `agent.gf.cx`** is attached **out of band** (`wrangler.toml` has no routes block, and CI's `wrangler deploy` never touches it).
- **Cloudflare Access app:** `agent.gf.cx — owner only` (id `0103327d-f33a-4f28-8467-5caebb99500c`), policies Owner Only · claude-code-cli (service token) · Bypass trusted IPs. It's keyed to the **hostname**, so it keeps gating agent.gf.cx after the origin changes to Pages.
- **Account:** `2366f43fb08cc98065551599ad8e6e63`.

### Credentials
- **Cloudflare token:** `~/.config/dare/cf.env` (`CLOUDFLARE_API_TOKEN`). Load it with `set -a; . ~/.config/dare/cf.env; set +a`. **Never print it.**
  - Verified: it can read Access apps and service tokens, read the Pages project, and read Worker secrets.
  - It **cannot** edit zone rulesets ("request is not authorized").
  - **Unverified:** detaching a Worker custom domain, adding a Pages custom domain, editing DNS. If any call is refused, give Dan **one batched list of dashboard clicks** rather than trying variants (memory `feedback_passive_verify_over_admin_click_loops_2026-11-22`).
- **gf.cx zone id:** `9f9c927257fab0bc341ae80b3ecb8fa1`.
- **⚠️ Home IP bypasses Access** on both hosts. A `curl` 200 from Dan's Mac proves nothing about gating. Check the current IP with `curl -s4 api.ipify.org` (it was `108.52.141.41`), and verify gating **off-network** before declaring anything private.

## 4. The plan (order matters)

### ✅ Decided by Dan (2026-11-28): option (a), detach the domain only
Removing the page doesn't have to remove the Mac mini watcher. Dan chose **(a)**, so don't ask again. In step 2, detach `agent.gf.cx` from the `agent-gfcx` Worker and **don't** delete the Worker, its cron, its secrets or the KV namespace. After the move, check that the watcher still runs (`npx wrangler tail agent-gfcx` around 05:00/09:00 UTC, or hit its `*.workers.dev` URL `/api/check`).

- **(a) Detach the domain only (chosen).** The Worker keeps its cron and email alerts, reachable at its `*.workers.dev` URL or not at all. Retire it later with the `mcp-transactive` work.
- **(b) Retire the watcher too (not chosen).** Delete the Worker, its cron and its KV namespace (`1fb0d1fd40ef497d847b90f3791e7fea`). This can't be undone and the history is lost, so export `/api/history` first.

### Step 1: let the Pages project answer to agent.gf.cx
In `~/Code/claude.gf.cx/functions/_middleware.ts`, add `"agent.gf.cx"` to `ALLOWED_HOSTS` (keep `claude.gf.cx` for now; no redirect yet). Update the WHY comment.

Commit and push (CI deploys), then re-bake the cockpit (§3 ⚠️).

**Verify:** `claude.gf.cx` is unchanged, and `pages.dev` still returns 403.

### Step 2: move the custom domain
1. Detach `agent.gf.cx` from Worker `agent-gfcx`: dashboard → Workers & Pages → agent-gfcx → Settings → Domains & Routes, or the API (`GET /accounts/{acc}/workers/domains` to find the id, then `DELETE …/workers/domains/{id}`).
2. Add `agent.gf.cx` as a custom domain on Pages project `claude-gf-cx` (`POST /accounts/{acc}/pages/projects/claude-gf-cx/domains` with `{"name":"agent.gf.cx"}`). That needs a proxied CNAME `agent.gf.cx → claude-gf-cx.pages.dev` in the gf.cx zone. The Worker's domain record should go away when it's detached; check for a leftover record before adding.
3. Wait for the Pages domain status to become **active**. If the Pages UI says it "couldn't ascertain the final status", the domain may serve a stale or unpromoted deploy (memory `reference_cf_pages_unpromoted_deployment_couldnt_ascertain_2026-11-13`).
4. Flush Dan's resolver cache: `~/bin/gfcx_dns_unstick.sh agent.gf.cx`.

**Verify:**
- From the Mac, `https://agent.gf.cx/` shows the cockpit, and `/work/`, `/work/jobs.json` and `/ship/` return 200.
- **Off-network**, agent.gf.cx asks for the Access login.

There's a short window where agent.gf.cx is down. That's acceptable: it's an owner-only site.

### Step 3: redirect claude.gf.cx
In `_middleware.ts`, for Host `claude.gf.cx`, return a **301** to `https://agent.gf.cx` + the same path + query string. The `/work-log*` → `/work` rules in `_redirects` keep working on the new host. Leave `claude.gf.cx` attached to the Pages project, because the hostname has to stay routed for the redirect to fire.

Commit, push and re-bake.

**Verify:** `curl -sI https://claude.gf.cx/work/` gives 301 → `https://agent.gf.cx/work/`.

### Step 4: rename the visible text
**`~/bin/claude_usage_dashboard.py`:**
- Line 3 docstring.
- Lines 2102, 2106, 2110: `claude · usage cockpit` → `agent · usage cockpit`.
- Line 2603 nav, and line 2605 `<h1><em>claude</em> usage cockpit</h1>` → `<em>agent</em> usage cockpit`.
- Line 2671 label.
- `og:url` (around line 2105) → `https://agent.gf.cx/`.
- `og:image` (lines 2108/2112, `media.gf.cx/claude.gf.cx/og/card.png`): leave it, and note it for the og-capture pass.

**`~/bin/claude_jobs_render.py`:** the page title "work — claude.gf.cx" → "work — agent.gf.cx".

**`~/Code/claude.gf.cx/ship/index.html`:** line 82 nav label → `agent.gf.cx`, link → `/work/`.

**`~/Code/claude.gf.cx/404.html`:** retitle "Lost? · agent.gf.cx".

**Toolkit sync:** `~/bin` is a git clone of `xlab-co/toolkit`. Commit and push there, then `git -C ~/Code/xlab-co-toolkit pull --ff-only`.

Re-bake: `claude_usage_dashboard.py --deploy`.

### Step 5: `/vendors/` (§5)

### Step 6: point the probes at the new host
- `claude_gfcx_staleness_beacon.py` (`URL`) → `https://agent.gf.cx/`.
- `gfcx_status_hub_render.py` (`https://claude.gf.cx/work/jobs.json` around line 5231, and the `/work` link around line 5350) → agent.gf.cx.

Run both once and confirm they're green. Everything else in §7 keeps working through the redirect.

## 5. The /vendors/ page: `~/Code/claude.gf.cx/vendors/index.html` (static, committed)

- **Build it from** `https://assets.gf.cx/new-page/template.html`, **with the `.sky-wash` band**. That's Dan's standard for new pages, and the page lint will block a band-less new page. The old agent hub had the band reverted, but that hub is being removed.
- **Include** the made-with footer and the favicon tags (surface baseline, `~/.claude/CLAUDE.md`).
- **Read jobs client-side** from `/work/jobs.json` (same origin).

**Data.** Keep the spend and ratings in one `<script>` block at the top of the page.

| Month | Anthropic | Google |
|---|---|---|
| 2026-04 | 45.00 | 0 |
| 2026-05 | 139.37 | 0 |
| 2026-06 | 100.00 | 0 |
| 2026-07 | 100.00 | 0 |
| 2026-08 | 113.43 | 0 |
| 2026-09 | 120.10 | 0 |
| 2026-10 | 100.00 | 0 |
| 2026-11 | 100.00 | 0 |

- **Anthropic total:** $817.90, from 12 paid invoices:
  - Apr 26: $45.00
  - May 1: $94.37 · May 2: $45.00
  - Jun 1, Jul 1, Aug 1: $100.00 each
  - Aug 2: $13.43
  - Sep 1: $100.00 · Sep 16: $10.00 · Sep 17: $10.10
  - Oct 1, Nov 1: $100.00 each
  - Earlier invoices behind "Load more" in Claude billing aren't included.
- **Plan:** $100/mo is the price of the Max (5x) tier. The invoices don't name the plan.
- **Google:** $0 so far.
- **Overall ratings (Dan's, 1–5):** Anthropic **1/5** (2026-11-28); Google not yet rated.
- **Jobs shipped per month per vendor:**
  - Computed from `/work/jobs.json`: status `shipped`, grouped by `date` month and by `vendor`.
  - A missing `vendor` counts as `anthropic`.
  - Baseline: Jun 3, Jul 49, Aug 244, Sep 276, Oct 246, Nov 227 (to the 28th), total 1,045 of 1,086 entries.
- **Cost per shipped job:** spend ÷ shipped, per vendor per month. The Anthropic baseline is $0.61 over Jun–Nov and steady at about $0.44 since August. There are no logged jobs before June.
- **Per-job ratings** from §6a: monthly average per vendor, the count of ratings, and the latest note.

**Finish:** link `/vendors/` from the cockpit nav (in `claude_usage_dashboard.py`, line 2603). Verify in a real browser, including mobile width. Send Dan `https://agent.gf.cx/vendors/`.

## 6. Work-log, vendor attribution and measurement (this matters for the evaluation)

- **Log this job when it's done**, with **`--vendor google`**:
  ```
  ~/bin/claude_worklog_add.py --slug claude-gfcx-retire-into-agent --title "…" --status shipped \
    --problem "…" --shipped "…" --artifact "<surface>|<label>|https://agent.gf.cx/" \
    --commit "claude-gf-cx@<sha>" --tag agent --vendor google
  ```
  - `--vendor` was added 2026-11-28 (toolkit `a618a62`).
  - Allowed surfaces live in `SURFACES` in `~/bin/claude_jobs_render.py`. If `agent` isn't there, add it with a dated comment, as the other entries have.
  - `--dry-run` first.
  - The tool deploys with `wrangler pages deploy` from the working tree, which is fine.
- **Gemini isn't yet set up to log its jobs.** Without a `GEMINI.md` carrying Dan's rules plus the `--vendor google` logging step, Google's jobs-shipped column will undercount. Drafting `~/.gemini/GEMINI.md` from `~/.claude/CLAUDE.md` is a good early job; ask Dan first.
- **Google spend isn't being measured yet.**
  - Gemini CLI is signed in as `oauth-personal` (free quota), so it bills nothing.
  - Dan is on a pay-as-you-go plan. To bill and measure, switch `/auth` to a Gemini API key from project `gen-lang-client-0691789936` or `xlab-co`, both on billing account `xlab-co` (`003C9F-AC7F67-74ACF1`).
  - Count only Gemini lines (Generative Language API, Vertex AI), not Cloud Run or Secret Manager.
  - Store the key with a `seed_gemini.py` that Dan runs in his own terminal, per memory `feedback_interactive_hidden_paste_secret_seeding_2026-06-20`.
- **The cockpit only reads Claude Code session logs.** An honest *agent* cockpit also needs a Gemini usage source (`~/.gemini/`). Do that later.

## 6a. "How is <agent> doing?": ask Dan for a rating (Dan's request, 2026-11-28)

Dan wants to be **asked**, not left to remember. At the end of every substantial job, just before logging it, ask him one question:

> **How is Gemini doing? (1–5, plus an optional word on why)**

Use the vendor's own name ("How is Gemini doing?" / "How is Claude doing?"), so ratings for both firms are collected the same way.

- **Record it on the work-log entry**, so the rating and the job sit together and /vendors/ can average them. Add an optional `--rating 1..5` (and `--rating-note "…"`) to `~/bin/claude_worklog_add.py`, following the `--vendor` pattern from toolkit `a618a62`:
  - argparse `choices=range(1,6)`; validate the `--json` path too.
  - Mirror the validation in `claude_jobs_render.py` (optional, must be an int 1–5 if present).
  - Commit to `~/bin` and fast-forward `~/Code/xlab-co-toolkit`.
- **No answer means no rating.** Never invent or default a score.
- **Don't ask on trivial turns.** Ask once per logged job only.
- **Ask for this job too,** when you log it in §6.

## 7. Things that still say "claude" (leave working; rename later as a separate job)

- **Repo, project, folder:** `xlab-co/claude-gf-cx`, Pages project `claude-gf-cx`, `~/Code/claude.gf.cx`.

`~/bin` scripts with the hostname or path baked in:
- `claude_usage_dashboard.py` (`OUT_ROOT`)
- `claude_jobs_render.py` (`ROOT`)
- `claude_worklog_add.py` (`ROOT`, `PROJECT=claude-gf-cx`, `LIVE`)
- `claude_gfcx_staleness_beacon.py`
- `gfcx_status_hub_render.py`
- `claude_gate_reminder.py`
- `growth_rail_inject.py`
- `fastmail_trash_triage.py`
- `privacy_policy_audit.py`
- `dash_editorial_compose.py`
- `gfcx_status_hub_render_test.py`

Elsewhere:
- launchd `~/Library/LaunchAgents/cx.gf.active-jobs-progress.plist`
- `~/.claude/CLAUDE.md` (2 mentions of claude.gf.cx)

Renaming the repo, project and scripts is its own job. Do it in one pass, per memory `feedback_one_less_token_retire_orphans_2026-10-07`, and Gate it.

## 8. Guardrails (Dan's rules that apply here)

- **Gate before acting.** Before any deploy or delete, state intent, plan, assumptions, the one thing you're least sure of, and any fork with your pick (`~/.claude/CLAUDE.md`, top). Steps 2 and 3 are outward-facing, so Gate each one.
- **Two failed attempts at the same move means stop** and rethink. Don't try a third variant.
- **An empty search result means suspect the search** (path, filter) before concluding something doesn't exist.
- **Ship a visual change, then send Dan the live link.** The link is the deliverable.
- **Verify in a real browser**, including mobile width; `curl` 200 isn't verification for UI.
- **Never print secrets.** Never commit `.env` files or tokens.
- **Commit-and-push is fine without asking** for small, low-risk changes.
- **Save visual experiments** before tearing them down (memory `feedback_always_save_visual_experiments_2026-09-24`). Screenshot the old agent.gf.cx hub before the domain moves.
