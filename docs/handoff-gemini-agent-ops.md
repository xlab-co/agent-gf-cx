# Handoff brief: retire claude.gf.cx into agent.gf.cx

**For:** Gemini CLI (Google), as primary agent from 2026-11-28
**From:** Claude Code (Anthropic), outgoing
**Owner:** Dan · **Written:** 2026-11-28
**Status:** nothing in this brief has been changed yet. Everything below was checked read-only.

## 1. The goal

Dan is removing the "claude" brand from his portfolio. Anthropic becomes one *vendor* among others, so it no longer gets a dedicated site.

1. **claude.gf.cx redirects to agent.gf.cx** (301).
2. **agent.gf.cx hosts the agent-ops pages** next to its existing watcher cards:

   | New path | Serves | Old path |
   |---|---|---|
   | `agent.gf.cx/usage/` | the **agent usage cockpit** | `claude.gf.cx/` ("claude usage cockpit") |
   | `agent.gf.cx/work/` | the work log (owner-only job ledger) | `claude.gf.cx/work/` |
   | `agent.gf.cx/ship/` | the weekly ship notes | `claude.gf.cx/ship/` |
   | `agent.gf.cx/vendors/` | **NEW** page, see §5 | none |

3. **Visible text** changes from "claude usage cockpit" to "agent usage cockpit".
4. **Both sites stay owner-only.** Nothing may become publicly readable.

Dan's words: *"I am driving claude out of everything, the brand is now just a 'vendor'."* Also: *"rather than claude usage cockpit - agent usage cockpit"*.

## 2. Read these first (sources of truth)

| What | Where |
|---|---|
| Dan's global rules (the Gate, surface baseline, ops baseline, work-log rule) | `~/.claude/CLAUDE.md` |
| Memory index (one line per fact; open the linked file for detail) | `~/.claude/projects/-Users-dansellars/memory/MEMORY.md` |
| This evaluation (baseline, rating, measurement gaps) | `~/.claude/projects/-Users-dansellars/memory/project_ai_vendor_eval_2026-11-28.md` |
| agent.gf.cx operator notes | `~/Code/agent-gf-cx/CLAUDE.md` |
| agent.gf.cx hub-of-cards UI direction | memory `feedback_agent_gfcx_hub_of_cards_ui_vision_2026-05-26.md` |
| claude.gf.cx repo | `~/Code/claude.gf.cx` (README.md, `functions/_middleware.ts`, `_redirects`, `.github/workflows/deploy.yml`) |
| New-page starter (fonts, tokens, page header, favicon, og card, made-with footer) | `curl -sL https://assets.gf.cx/new-page/template.html` (`-L` is required, or the body comes back empty) |
| Shared UI pieces (check before writing any CSS) | `~/Code/assets.gf.cx` (cards/, record-cards/, sortable-table/, status-pill/, …) |
| Spend report, the source for /vendors/ | `~/Desktop/ai-spend-2026.pdf`, with its HTML source and numbers in §5 below |

## 3. What's already true (verified 2026-11-28)

### agent.gf.cx: a Cloudflare **Worker**, not a Pages project
- **Repos:** GitHub `xlab-co/agent-gf-cx`. **Work in `~/Code/agent-gf-cx`**: branch `main` at `a954a44`, matching `origin/main`.
- ⚠️ **Do NOT edit `~/Code/agent.gf.cx`.** It's a second clone on the unmerged branch `mcp-transactive` (`ee35b58`: "Retire price-watcher; scaffold MCP transactive Worker"). That branch will conflict with any change to `src/hub.ts` / `src/index.ts` on main; note this for Dan, don't resolve it.
- **Script name:** `agent-gfcx` (from `wrangler.toml`; the README's "agent-gf-cx" is wrong).
- **Account:** `2366f43fb08cc98065551599ad8e6e63`.
- **Deploy:** push to `main` deploys (`.github/workflows/deploy.yml`, keyless GitHub OIDC → GCP WIF → `workers-deploy@xlab-co` → `wrangler deploy`). Pushes that only touch `docs/**`, `*.md` or `tests/**` don't deploy.
- **Custom domain:** attached out of band; `wrangler.toml` has no routes block. Leave it that way.
- **Code:**
  - `src/index.ts` routes `/` (hub), `/mac-mini/` and `/api/*`.
  - `src/hub.ts` renders the card grid.
  - `src/modules.ts` is the card registry (1 live, 4 planned).
- **Existing Worker secrets:** `RESEND_API_KEY`, `RESEND_FROM`, `RESEND_TO`.
- **Cloudflare Access app:** `agent.gf.cx — owner only` (id `0103327d-f33a-4f28-8467-5caebb99500c`), policies Owner Only · claude-code-cli (service token) · Bypass trusted IPs.

### claude.gf.cx: a Cloudflare **Pages** project, `claude-gf-cx`
- **Repos:** GitHub `xlab-co/claude-gf-cx`; local `~/Code/claude.gf.cx`.
- **Domains:** `claude-gf-cx.pages.dev` and `claude.gf.cx`. No production env vars yet.
- **Content:** `index.html` (cockpit), `work/index.html` + `work/jobs.json` (work log), `ship/index.html`, `404.html`, `functions/` (`_middleware.ts`, `cf.ts`, `ip.ts`, `trace.ts`).
- **`_redirects`:** `/work-log`, `/work-log/`, `/work-log/*` → `/work…` (301). `ship/index.html` still links to `/work-log/`.
- **Internal links** are only `/`, `/work/` and `/work-log/`; no other root-relative assets. The cockpit is self-contained.
- **Cloudflare Access app:** `claude.gf.cx — owner only` (id `56ed38a3-e226-42f9-8b06-791538df9ffa`).
- **pages.dev returns 403. That's the host lock, not Access.** `functions/_middleware.ts` allows only Host `claude.gf.cx` and returns 403 for everything else. This is deliberate, because Access doesn't reliably cover `*.pages.dev` (memory `reference_pages_dev_access_gap_host_lock_middleware_2026-07-20`).
- **Two deploy paths, and both publish `functions/`:**
  1. **Push to main → CI.** Ships `git archive HEAD` only: committed files, never the working tree.
  2. **`~/bin/claude_usage_dashboard.py --deploy`** (launchd, from Dan's Mac). Bakes the cockpit into `~/Code/claude.gf.cx/index.html` and runs `wrangler pages deploy` on the **working tree**. That's why `index.html` is always uncommitted.
  - ⚠️ So a CI push publishes the *committed* (older) cockpit until the next local bake. After any push to claude-gf-cx main, run `python3 ~/bin/claude_usage_dashboard.py --deploy` to put the fresh cockpit back. Memory: `reference_keyless_cutover_drops_dirty_tree_pages_2026-11-10`.

### Credentials
- **Cloudflare token:** `~/.config/dare/cf.env` (`CLOUDFLARE_API_TOKEN`). Load it with `set -a; . ~/.config/dare/cf.env; set +a`. **Never print it.**
  - Can: read Access apps and service tokens, read and edit the Pages project, read Worker secrets.
  - **Cannot:** edit zone rulesets. The redirect-rule API returned "request is not authorized", which is why the redirect goes in the middleware (§4).
- **gf.cx zone id:** `9f9c927257fab0bc341ae80b3ecb8fa1`.
- **⚠️ Home IP bypasses Access** on both sites. A `curl` 200 from Dan's Mac does **not** prove anything is public or private. Check the current IP with `curl -s4 api.ipify.org` (it was `108.52.141.41`), and verify gating **off-network** (phone hotspot, or a remote fetch) before declaring anything private.

## 4. The plan (order matters: never break the live site mid-way)

### Step 1: shared secret
Generate it without printing: `openssl rand -hex 32`, kept in a shell variable.

Store it in two places:
- **Pages production secret** `AGENT_PROXY_SECRET` on `claude-gf-cx`: Cloudflare API `PATCH /accounts/{acc}/pages/projects/claude-gf-cx` with `deployment_configs.production.env_vars.AGENT_PROXY_SECRET = {type: "secret_text", value}`. ⚠️ **Pages secrets only take effect after a redeploy** (memory `reference_cf_pages_secret_needs_redeploy_2026-11-18`).
- **Worker secret** `AGENT_PROXY_SECRET` on `agent-gfcx`: `PUT /accounts/{acc}/workers/scripts/agent-gfcx/secrets` with `{name, text, type: "secret_text"}`. The token's write access to this endpoint is **unverified**. If it fails, Dan runs `npx wrangler secret put AGENT_PROXY_SECRET` in `~/Code/agent-gf-cx` in his own terminal.

### Step 2: claude.gf.cx middleware, phase A (no redirect yet)
In `~/Code/claude.gf.cx/functions/_middleware.ts`, alongside the existing `claude.gf.cx` allow:
- **Allow** Host `claude-gf-cx.pages.dev` **only** when header `x-agent-proxy` equals `env.AGENT_PROXY_SECRET`. Use a constant-time compare. Missing secret means deny.
- **Everything else** keeps the 403.

Commit and push (CI deploys, which also makes the Pages secret take effect). Then re-run the cockpit bake (§3 ⚠️).

**Verify:**
- `curl -s -o /dev/null -w '%{http_code}' https://claude-gf-cx.pages.dev/` gives **403**.
- The same request with `-H "x-agent-proxy: $SECRET"` gives **200**.
- `claude.gf.cx` is unchanged.

### Step 3: agent.gf.cx Worker routes
In `~/Code/agent-gf-cx/src/index.ts`, add `AGENT_PROXY_SECRET?: string` to `Env`, plus a proxy:

| agent.gf.cx path | Fetches from claude-gf-cx.pages.dev |
|---|---|
| `/usage`, `/usage/` | `/` |
| `/work`, `/work/`, `/work/*` (including `/work/jobs.json`) | same path |
| `/ship`, `/ship/` | same path |
| `/work-log*` | none: 301 → `/work/` on agent.gf.cx |

- Send the `x-agent-proxy` header on every proxied fetch.
- Pass through status and content-type, and set `cache-control: no-store`. Strip `set-cookie`.
- Use `redirect: "manual"` and rewrite any `Location` from `claude.gf.cx` / `claude-gf-cx.pages.dev` to `agent.gf.cx`.
- In proxied HTML, rewrite the cockpit's absolute `https://claude.gf.cx/` links to `https://agent.gf.cx/usage/`. The cockpit links `/work/` relatively, and that already works.
- Unknown paths keep the existing 404.

Add an **"Agent ops"** section to `src/hub.ts`, below the watch-list grid: four link cards (Usage cockpit, Work log, Ship notes, Vendors), using the same `.card` styles. They're not `MODULES` entries; those carry price-watch semantics.

Push to main (deploys). **Verify** from Dan's Mac:
- `/usage/`, `/work/`, `/work/jobs.json`, `/ship/` and `/vendors/` all return 200 with the right content.
- `/` still shows the watch-list cards and Mac mini.

### Step 4: middleware, phase B (the redirect)
In `_middleware.ts`, for Host `claude.gf.cx`, return a **301** to agent.gf.cx, keeping the query string:

| From claude.gf.cx | To agent.gf.cx |
|---|---|
| `/` | `/usage/` |
| `/work-log*` | `/work/` |
| anything else | same path |

Commit, push and re-bake the cockpit (§3 ⚠️).

**Verify:** `curl -sI https://claude.gf.cx/work/` gives 301 to `https://agent.gf.cx/work/`. Then do the **off-network** check: agent.gf.cx asks for the Access login, and `pages.dev` without the header returns 403.

### Step 5: rename the visible text
**`~/bin/claude_usage_dashboard.py`:**
- Line 3 docstring.
- Lines 2102, 2106, 2110: `claude · usage cockpit` → `agent · usage cockpit`.
- Line 2603 nav, and line 2605 `<h1><em>claude</em> usage cockpit</h1>` → `<em>agent</em> usage cockpit`.
- Line 2671 label.
- `og:url` around line 2105 → `https://agent.gf.cx/usage/`.

**`~/bin/claude_jobs_render.py`:** the page title "work — claude.gf.cx" → "work — agent.gf.cx".

**`~/Code/claude.gf.cx/ship/index.html`:** line 82 nav → `agent.gf.cx` and `/work/`.

**Toolkit sync:** `~/bin` is a git clone of `xlab-co/toolkit`. Commit and push there, then `git -C ~/Code/xlab-co-toolkit pull --ff-only` so both clones match.

Re-bake: `claude_usage_dashboard.py --deploy`; the work-log page re-renders on its next `claude_worklog_add.py` call.

**Do NOT rename** the scripts, repos, Pages project or `~/Code/claude.gf.cx` in this pass. 11 scripts and a launchd job depend on those names (§7). That retargeting is a later, separate job.

## 5. The /vendors/ page (new, rendered by the agent Worker)

A live version of the spend report: Anthropic vs Google, side by side.

**Data. Keep it in one place: `src/vendors.ts` with a `SPEND` table.**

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
- **Ratings (Dan's, overall, 1–5):** Anthropic **1/5** (2026-11-28); Google not yet rated.
- **Jobs shipped per month per vendor:**
  - Computed at render time from `/work/jobs.json`, fetched via the same proxy: status `shipped`, grouped by `date` month and by `vendor`.
  - A missing `vendor` counts as `anthropic`.
  - Baseline shipped counts: Jun 3, Jul 49, Aug 244, Sep 276, Oct 246, Nov 227 (to the 28th), total 1,045 of 1,086 entries.
- **Cost per shipped job:** spend ÷ shipped, per vendor per month. The Anthropic baseline is $0.61 over Jun–Nov and steady at about $0.44 since August. There are no logged jobs before June.

**Layout:**
- Match the agent.gf.cx hub's look (fonts, tokens, `assets.gf.cx/cards/cards.css`).
- ⚠️ The almanac `.sky-wash` masthead band is Dan's standard for new pages, **but** it was added to this hub and then **reverted** (`a954a44`). **Ask Dan** whether /vendors/ gets the band; don't guess.
- Include the made-with footer (`<div data-made-with>` + `https://assets.gf.cx/made-with/made-with.js`) and the favicon tags, per the surface baseline in `~/.claude/CLAUDE.md`.

## 6. Work-log, vendor attribution and measurement (this matters for the evaluation)

- **Log this job when it's done**, with **`--vendor google`**:
  ```
  ~/bin/claude_worklog_add.py --slug claude-gfcx-retire-into-agent --title "…" --status shipped \
    --problem "…" --shipped "…" --artifact "<surface>|<label>|https://agent.gf.cx/usage/" \
    --commit "agent-gf-cx@<sha>" --commit "claude-gf-cx@<sha>" --tag agent --vendor google
  ```
  - `--vendor` was added 2026-11-28 (toolkit `a618a62`).
  - Allowed surfaces live in `SURFACES` in `~/bin/claude_jobs_render.py`. If `agent` isn't there, add it with a dated comment, as the other entries have.
  - `--dry-run` first.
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

- **Record it on the work-log entry**, so the rating and the job sit together and the /vendors/ page can average them. Add an optional `--rating 1..5` (and `--rating-note "…"`) to `~/bin/claude_worklog_add.py`, following the `--vendor` pattern from toolkit `a618a62`:
  - argparse `choices=range(1,6)`; validate the `--json` path too.
  - Mirror the validation in `claude_jobs_render.py` (optional, must be an int 1–5 if present).
  - Commit to `~/bin` and fast-forward `~/Code/xlab-co-toolkit`.
- **No answer means no rating.** Never invent or default a score.
- **Don't ask on trivial turns.** Ask once per logged job only.
- **On /vendors/,** show each vendor's average rating per month, the count of ratings, and the latest note. Keep Dan's overall ratings (Anthropic 1/5 on 2026-11-28) as a separate "overall" line.
- **Ask for this job too,** when you log it with `--vendor google` in §6.

## 7. Things that point at claude.gf.cx (leave working; retarget later)

`~/bin`:
- `claude_usage_dashboard.py`
- `claude_jobs_render.py`
- `claude_worklog_add.py` (`ROOT`, `PROJECT=claude-gf-cx`, `LIVE`)
- `claude_gfcx_staleness_beacon.py` (`URL = https://claude.gf.cx/`; follows the 301, but its freshness check should then be re-tested)
- `gfcx_status_hub_render.py` (fetches `https://claude.gf.cx/work/jobs.json`, falling back to the local file, and links `/work`)
- `claude_gate_reminder.py`
- `growth_rail_inject.py`
- `fastmail_trash_triage.py`
- `privacy_policy_audit.py`
- `dash_editorial_compose.py`
- `gfcx_status_hub_render_test.py`

Elsewhere:
- launchd `~/Library/LaunchAgents/cx.gf.active-jobs-progress.plist`
- `~/.claude/CLAUDE.md` (2 mentions)

After the redirect, run the staleness beacon and the status hub once and confirm they still go green.

## 8. Guardrails (Dan's rules that apply here)

- **Gate before acting.** Before any deploy or delete, state intent, plan, assumptions, the one thing you're least sure of, and any fork with your pick (`~/.claude/CLAUDE.md`, top).
- **Two failed attempts at the same move means stop** and rethink. Don't try a third variant.
- **An empty search result means suspect the search** (path, filter) before concluding something doesn't exist.
- **Ship a visual change, then send Dan the live link** (e.g. `https://agent.gf.cx/vendors/`). The link is the deliverable.
- **Verify in a real browser**, including mobile width; `curl` 200 isn't verification for UI.
- **Never print secrets.** Never commit `.env` files or tokens.
- **Commit-and-push is fine without asking** for small, low-risk changes. Still Gate the redirect cutover (step 4), because it's outward-facing.
