# TechNewsAgent — agent / maintainer guide

Single Node script (`tech_news_agent.ts`) pulls RSS (+ NBA.com Timberwolves embedded JSON), calls Gemini for studio output, emails via Resend. Slide stills are captured manually (Safari Reader, etc.) — not automated.

## Run modes

- **Auto editor (default):** `npm start` — Gemini picks the lineup from the full filtered candidate pool (Bitcoin-only, editorial scope, repeat cooldown all applied), then writes ON AIR / SOCIAL.
- **Manual picker (`PICK_MODE=1`):** `npm run pick` — fetches the same feeds, applies **only** freshness + same-run de-dupe (Bitcoin-only / editorial-scope / cooldown become **advisory badges**, nothing is dropped), then opens a **local web picker** (`lib/article_picker.ts`, `http://127.0.0.1:<port>/`). You cherry-pick the stories (checkboxes + clickable links; **selection order = on-air / slide order**), click **Generate script**, and the agent forces your picks as `<<<SOURCES>>>` and runs Gemini + email + blog for exactly those. **Flexible count** (pick any number; ~3–5 recommended) — word budget and structure validation scale to the count (`pickModeWordBounds` / `validatePickModeOutput`). Picks with no URL are dropped (can't build source links). Composition guardrails (section caps, one-Wolves-max, skate cadence, sports placement) are **skipped** in pick mode — you're the editor.
- **Local one-and-done (recommended for hand-pick): `npm run pick:publish`.** Runs the browser picker (`PICK_MODE=1`), writes the script + email + site files, then runs `scripts/publish-instakyle.ts` to **commit & push** the Instakyle repo so `instakyle.tech/news` updates — same result as the CI auto-push, but with real checkboxes and your click order = on-air / slide order. Requires **`TECHNEWS_INSTAKYLE_NEWS_DIR`** to point at a cloned **Instakyle-clean** repo's `public/news` (the push uses that repo's `origin`). Set **`TECHNEWS_INSTAKYLE_PUSH=0`** to commit locally without pushing. `npm run publish:instakyle` runs just the commit/push step (e.g. after a plain `npm run pick`). No-ops cleanly when nothing changed.
- **Hand-pick from CI (no browser, e.g. phone / GitHub app): `LIST_CANDIDATES` + `PICK_URLS`.** The local web picker can't run in GitHub Actions, so CI hand-pick is a **two-phase, URL-keyed** flow (indices change between runs as feeds refresh, so picks are matched on **URL**, not number):
  - **Phase 1 — list:** `LIST_CANDIDATES=1 npx tsx tech_news_agent.ts` fetches the same fresh pool (advisory badges, nothing dropped), prints a numbered list **with URLs** to the log + the GitHub **job summary** (`GITHUB_STEP_SUMMARY`), then **exits before Gemini/email**. In Actions: **Run workflow** with **list_candidates = true**.
  - **Phase 2 — pick:** set `PICK_URLS` to the article URLs you want, **comma- or newline-separated, in on-air / slide order**. The agent matches each URL to a fresh candidate (host+path, ignoring `www.`/query/trailing slash), forces them as `<<<SOURCES>>>` in that order, and runs the same pick-mode path (advisory rules, scaled word budget, guardrails skipped). In Actions: **Run workflow** with **pick_urls** filled (leave **list_candidates** unchecked). Any URL that doesn't match a current candidate **fails fast** (it likely aged out — re-run phase 1 for fresh URLs). `pick_urls`/`PICK_URLS` implies pick mode, so you do **not** also set `PICK_MODE=1`.

## Automation (GitHub Actions)

**Daily Tech News Agent** runs on a daily cron and can also be started by hand; **Publish Tech News to Instakyle** is **manual-only** (`workflow_dispatch`). Trigger via **Actions → Run workflow**. Everything else about the workflows (Instakyle publish, backfill, YouTube sync) is unchanged.

## Editorial scope

- **Tech:** Software, AI/ML, hardware & gadgets, gaming (news + industry), developer ecosystem, security when it’s tech news. Sources are listed in `tech_news_agent.ts` (`techFeeds` / `hardwareFeeds`).
- **Repair:** Tech repair/right-to-repair/serviceability/teardown beats. Tagged as **Tech Repair** on the blog and prioritized first in the on-air rundown when fresh (`repairFeeds`).
- **Sports:** Timberwolves — Canis Hoopus RSS + `nba_wolves_news.ts` (NBA.com index). Tagged **[LOCAL]** in prompts; blog JSON uses section label **Timberwolves**.
- **Skate:** Thrasher, Jenkem, Free Skate Mag, Skateboarding.com, The Berrics (best-effort). Tagged **[SKATE]**.
- **Close:** Linden Hills neighborhood color + **required** one spoken mention of the chosen local business name (from `LOCAL_BIZ_NAME` or `local_businesses.ts` rotation), organic not a hard sell; Gemini prompt treats this as **non-negotiable** in ON AIR before the fixed sign-off.
- **Digital assets:** **Bitcoin-only** on-air and in headlines (`passesBitcoinOnlyCurrencyRule`). No altcoins, stablecoins, NFT/DeFi/Web3 industry beats. Set `BITCOIN_ONLY_CURRENCY_RULE=0` to disable filtering.

## Freshness

Default max age (overridable per section):

| Section   | Default hours | Env override                    |
|----------|---------------|----------------------------------|
| TECH     | 18            | `MAX_STORY_AGE_HOURS_TECH`       |
| REPAIR   | 18            | `MAX_STORY_AGE_HOURS_REPAIR`     |
| HARDWARE | 18            | `MAX_STORY_AGE_HOURS_HARDWARE`   |
| SKATE    | 72            | `MAX_STORY_AGE_HOURS_SKATE`      |
| LOCAL    | 18            | `MAX_STORY_AGE_HOURS_LOCAL`      |

Items **without a parseable `pubDate` / Atom date** are **dropped** unless `ALLOW_UNDATED_FEED_ITEMS=1` (escape hatch for broken feeds).

## Email layout (precision)

Order: **Ticker** → **ON AIR** (ALL CAPS) → **SOCIAL** caption → **YOUTUBE** (one-line `TND-YYYY-MM-DD` token — paste into the Short’s **description** so **Publish Tech News to Instakyle** can verify + sync the upload) → **SOURCE LINKS**.

Markers in model output: `<<<ON_AIR>>>`, `<<<SOURCES>>>` (one line of comma-separated 1-based story numbers = same numbers as the **numbered list** in the prompt — **which** stories are in the segment), then `<<<SOCIAL>>>` (short Threads-style body; the script prepends the title line and one hashtag line).

**SOURCE LINKS order (default):** indices follow the model’s **`<<<SOURCES>>>`** line (same order as slide / VO beats). Set **`USE_ON_AIR_SOURCE_REORDER=1`** to re-sort by hostname/title hits in **`<<<ON_AIR>>>`** (legacy heuristic).

**Blog / Instakyle story rows:** Always the same order as the email and **`<<<SOURCES>>>`** / teleprompter (keeps `VIDEO PROMPT` **STORY** blocks aligned 1:1). Post JSON includes **`segmentOrder`** (1-based VO position) and **`storyIndex`** (daily feed pool # — useful when naming manual slide grabs, e.g. `03-headline.jpg`). **Sort the UI by `segmentOrder` or JSON array order, not by `storyIndex`.** When building web rows, each story’s **`storyIndex`** must stay paired with its feed row (do not zip against `<<<SOURCES>>>` indices after dropping items with empty URLs).

Post JSON includes **`seoKeywords`** (neighborhood + business + story tokens) and optional **`localSpotlight`** (**Local Spotlight** — business URL link) when `LOCAL_BIZ_WEBSITE` or the rotation entry has a **`website`** URL.

The **daily email** also includes a **Local spotlight** block (name + URL) and **injects** the business name into **ON AIR** if Gemini omitted it. Sync URLs from [lindenhills.org/directory](https://www.lindenhills.org/directory) via **`npm run directory:sync`**; **`LOCAL_BIZ_WEBSITE`** (repo var / `.env`) overrides when set. **Rotation:** default **`LOCAL_BIZ_ROTATION_POOL=all`** cycles the full directory; set **`LOCAL_BIZ_ROTATION_POOL=websites`** to limit picks to URL rows only (legacy). Default **`LOCAL_BIZ_ROTATION_ORDER=shuffled`** uses a year-seeded deterministic shuffle so consecutive calendar days are not always consecutive directory rows; **`list`** restores strict directory order by day-of-year.

If the email looks truncated or missing a column, check Gemini `maxOutputTokens` and API errors; markers must be exact.

## Slide stills (manual)

The agent does **not** capture or attach JPEGs. Grab article stills yourself (Safari Reader, etc.) and import into your slide deck; **`storyIndex`** in SOURCE LINKS / post JSON matches the numbered filenames you use (`01-…`, `02-…`, …). Legacy Playwright helpers remain in **`screenshot_sources.ts`** if you ever want to experiment locally — they are not wired into the daily run or CI.

## Voiceover length (~90s desk)

Target **one take ~90s** (**~85–95s** window; prompt budgets **~175–215 spoken words** between fixed START/END). **3 stories in `<<<SOURCES>>>` typical, 4 maximum.** Story list in the prompt is **newest-first** so the model favors fresh headlines. Best practice: **one beat → one point → one proof** on main stories; optional skate/Wolves kept to **one sentence** when both appear. Close stays short (neighborhood + sign-off). Gemini prompt steers **away** from hype / podcast clichés — calm bench voice, not trailer energy. Both prompts also carry a shared **no-AI-slop** block (`antiSlopRules` in `tech_news_agent.ts`, adapted from [realrossmanngroup/no_ai_slop_writing_rules](https://github.com/realrossmanngroup/no_ai_slop_writing_rules)) that bans contrast clichés ("it's not X, it's Y"), hollow profundity / inflated symbolism, empty intensifiers, marketing verbs/adjectives, and rhetorical colon hooks — for **ON AIR and social** — and pushes beats to end on a concrete detail.

## CI schedule

`.github/workflows/daily_news.yml` runs daily (`0 10 * * *` ≈ **5:00 AM America/Chicago** during **CDT**; ≈ **4:00 AM** during **CST**) and on **Actions → Run workflow**. GitHub disables a public repo's schedule after 60 days without repo activity, and scheduled runs don't count, so the **`keep_schedule_on`** job re-enables the workflow on every scheduled run. GitHub doesn't document that this restarts the clock. If episodes stop, check whether the workflow shows as disabled in **Actions** and click **Enable workflow**; the job can't revive one that is already off. The workflow sets **`actions: write`** on the `GITHUB_TOKEN` (in addition to `contents: read`) so **`upload-artifact` succeeds**; a `permissions` block with only `contents: read` leaves `actions` at `none` and artifact upload will fail. **Do not use `secrets` inside step `if:`** (GitHub rejects the workflow); gate steps with a small shell step that sets `GITHUB_OUTPUT` from `env: INSTAKYLE_PUSH_TOKEN: ${{ secrets.INSTAKYLE_PUSH_TOKEN }}`.

With **`INSTAKYLE_PUSH_TOKEN`** set, the workflow checks out **Instakyle-clean** (to seed **`manifest.json`** when needed), runs the agent, then always uploads a **`news-site-bundle`** artifact (retention 5 days). Episode JSON includes **`sourceWorkflowRunId`** / **`sourceWorkflowRunUrl`** so you can match **instakyle.tech/news** to the exact Actions run (and the email from that run).

**Backfill several days (e.g. April 1–7)**  
Run **Daily Tech News Agent** from **Actions → Run workflow** seven times (or once per missing day). Set optional input **`chicago_date`** to each **`YYYY-MM-DD`** in Chicago. Each run regenerates that day’s feeds/Gemini output and writes **`posts/{slug}.json`** (full agent cost per day). If a slug **already exists** on Instakyle and you mean to replace it, set **`NEWS_SITE_FORCE_REPUBLISH=true`** for that run. Locally: `TECHNEWS_CHICAGO_DATE=2026-04-01 npx tsx tech_news_agent.ts` (still need Resend + web dirs as usual).  

**One live post per Chicago day (auto push)**  
If **`public/news/posts/YYYY-MM-DD.json`** already exists on the Instakyle default branch, the **auto** push step **skips** (no second post for the same calendar day). Set repository variable **`NEWS_SITE_FORCE_REPUBLISH=true`** on a rerun to replace that day’s files.

**`NEWS_SITE_PUBLISH_MODE` (repo variable)**  
- **`auto`** (default): after email, push Instakyle `public/news` when not blocked by the rule above.  
- **`manual`**: after email, **no push** — only the artifact. Copy **`manifest.json`** from the live site into staging first so the merged manifest keeps older episodes. Run workflow **Publish Tech News to Instakyle** when you’re ready (e.g. after filming); it needs **no inputs** (newest episode from **`manifest.json`** + YouTube auto-discovery).

**Secrets / vars for site publish**

| Name | Required | Purpose |
|------|----------|---------|
| `INSTAKYLE_PUSH_TOKEN` | For site + artifact | PAT on **Instakyle-clean** (contents read/write). Omit for **email-only** CI. |
| `NEWS_SITE_PUBLISH_MODE` | Optional | `auto` or `manual` (see above). |
| `NEWS_SITE_FORCE_REPUBLISH` | Optional | `true` to allow replacing today’s post on auto push. |
| `TECHNEWS_SITE_ORIGIN` | Optional | e.g. `https://instakyle.tech` — absolute `imageUrl` when you add images to post JSON manually. |
| `TECHNEWS_INSTAKYLE_SCREENSHOTS` | Optional | Legacy — agent no longer writes `posts/images/…`; leave off unless you add images yourself. |
| `TECHNEWS_VIDEO_URL` | Optional secret | That day’s video link on the post page. |
| `YOUTUBE_API_KEY` | For optional YouTube verify/sync in **Publish Tech News to Instakyle** | Google Cloud: enable **YouTube Data API v3**, restrict key to that API. Repo **Actions secret**; used to read `videos.list` and `search.list`. |
| `YOUTUBE_CHANNEL_ID` | Optional but recommended | Repo variable (e.g. `UC...`) to constrain YouTube search to your channel during auto-discovery. |

**YouTube embed + verified link**

- Post JSON from `web_publish` includes **`episodeVerificationToken`** (`TND-{Chicago slug}`) and, after sync, **`youtubeVideoId`** + **`videoUrl`**. Re-running the daily agent the same day **preserves** synced `youtubeVideoId` / `videoUrl` when `TECHNEWS_VIDEO_URL` is unset.
- **`web/technews.html`** shows a responsive embed when `youtubeVideoId` or a parseable `videoUrl` is present.
- Workflow **Publish Tech News to Instakyle** handles **YouTube sync only** (post JSON is already published by the daily flow). It runs in three ways:
  - **Manual (was a daily cron):** the **`'15 13 * * *'`** auto cron was removed — this workflow is now `workflow_dispatch`-only. Trigger it after you upload the Short. (If you want the cron back: `'15 13 * * *'` UTC ≈ **8:15 AM Chicago during CDT**; `'15 14 * * *'` for 8:15 AM during CST. It targets the newest `manifest.json` slug with **`--allow-missing`** + **`YOUTUBE_DISCOVERY_ATTEMPTS=15`** / **`YOUTUBE_DISCOVERY_SLEEP_MS=60000`**, waiting ~15 min for YouTube to index, exiting clean on miss. Idempotent — if today's post already has the video synced, the commit step is a no-op.)
  - **Manual after filming:** **Actions → Run workflow** with the **slug** field **blank** — uses the newest manifest slug + auto-discovery (strict mode; fails on miss so you can rerun).
  - **Backfill an older episode** (e.g. you uploaded the Short late or replaced it): **Actions → Run workflow** and set **slug** = **`YYYY-MM-DD`** (Chicago). The workflow validates the slug format and that **`public/news/posts/{slug}.json`** exists on Instakyle-clean before calling the sync script. For a **specific** slug locally or to pin an explicit YouTube URL, use the `npm run youtube:sync` commands below.

Local (explicit URL): `YOUTUBE_API_KEY=... npm run youtube:sync -- --youtube-url "…" --news-dir /path/to/public/news`
Local (auto-discover by token): `YOUTUBE_API_KEY=... npm run youtube:sync -- --news-dir /path/to/public/news --allow-missing`

## Secrets / env

Resend, Gemini, `RESEND_TO`, optional `FEED_ITEM_LIMIT`, `GEMINI_MODEL`, optional `USE_ON_AIR_SOURCE_REORDER`, `LOCAL_BIZ_WEBSITE`, etc. Never commit `.env`.

### Culture slot override (Skate vs Timberwolves)

By default, the show prefers a **SKATE** beat when a fresh skate story exists, with **Timberwolves** as fallback.

**Hard rule:** a single episode may include **at most one** Timberwolves story in `<<<SOURCES>>>` (prevents double-Wolves posts on the blog).

To force one lane for a run (and prevent “swap-back” by the model), set:

- `CULTURE_SECTION_MODE=SKATE` — fetch **skate** feeds only (no Wolves candidates).
- `CULTURE_SECTION_MODE=LOCAL` — fetch **Wolves** feeds only (no skate candidates).

## TechNews web bundle (optional)

Set **`TECHNEWS_WEB_DIR`** to an absolute or relative path; after a **successful Resend send** the agent writes **`latest.json`** and **`technews.html`** (static shell; disable with `TECHNEWS_WEB_HTML=0`). Talking-point text per story is parsed from the **VIDEO PROMPT** **STORY** blocks (legacy **`##`** Markdown still supported). Optional **`TECHNEWS_PUBLIC_BASE_URL`** (no trailing slash) adds absolute `imageUrl` fields if you host images separately. Deploy the folder to any static host (S3/Cloudflare R2 website, Netlify, Vercel static, etc.) or sync from CI; the page loads `latest.json` via `fetch` (needs HTTP(S), not `file://`).

### Instakyle site (`/news`)

Set **`TECHNEWS_INSTAKYLE_NEWS_DIR`** to the **Instakyle** repo path **`public/news`** (e.g. clone sibling + absolute path). After email succeeds, each run writes **`manifest.json`** (episode list) and **`posts/YYYY-MM-DD.json`** (Chicago date slug). Posts include story links and **Local Spotlight** URL when the rotation row has a **`website`** (sync via **`npm run directory:sync`**). The React app serves **`/news`** (index) and **`/news/:slug`** (episode). Optional **`TECHNEWS_VIDEO_URL`** = that day’s YouTube/Instagram/etc. link (shown as “Watch the video”). Optional **`TECHNEWS_SITE_ORIGIN`** (no trailing slash, e.g. `https://instakyle.tech`) fills **`imageUrl`** when you add images to JSON yourself. You can set **`TECHNEWS_WEB_DIR`** and **`TECHNEWS_INSTAKYLE_NEWS_DIR`** together or only one of them.

**Instakyle episode layout:** the Short (or watch link) and a **numbered source list** (headline + domain + favicon) share a split column on wide viewports. Optional **`videoStartSec`** per story is still written by **`WEB_VIDEO_START_SECS`** / merge for possible future use; it is not required for the current site UI.
