---
name: nfr-prospector
description: >-
  Daily prospecting for the NFR Management Framework with no code to run. When
  the user wants their morning prospecting digest, lead or signal listening,
  social selling for the NFR framework, or a scheduled "find me threads to engage"
  run, dispatch one subagent per social network — by default Hacker News, dev.to,
  Lobsters, Stack Overflow, and GitHub (Reddit, Bluesky, X/Twitter, and LinkedIn
  are optional lanes, run only on request) — and have
  each find up to 15 conversations where teams are hitting non-functional-
  requirement pain (tech debt, outages, scalability, security, maintainability,
  Agile process gaps), then draft a value-first comment for each, merge everything
  into one ranked report, post a summary to Slack, and publish the full report as a
  Notion sub-page. Trigger this
  even if the user just says "run my prospecting", "today's NFR leads", or "find
  me threads". Built to run on a schedule in Cowork or Claude Code. Uses web search
  and connected tools only — no scripts, no config files, no API keys.
---

# NFR Prospector

Find live conversations where the **NFR Management Framework** is genuinely
useful, and draft comments that lead with value. The framework helps Agile teams
manage non-functional requirements — scalability, security, performance,
maintainability — and the process gaps that let those needs slip past feature
work. A thread is a good target when the author is *feeling that pain*.

This skill is **directive-only**: no code, no config file, no API keys. You work
by searching each network with the built-in tools (web search, web fetch, and any
connected MCP connectors), judging relevance yourself, and writing the drafts.

## How it runs: one subagent per network

Dispatch **one subagent per network**, in parallel where the environment supports
it (Cowork and Claude Code have subagents; plain Claude.ai does not — there, work
the networks one at a time in a single pass).

**Default networks (run these every time, including the scheduled digest):**

`Hacker News` · `dev.to` · `Lobsters` · `Stack Overflow` · `GitHub`

These five are the high-yield lanes: keyword-searchable, promo-tolerant enough to
engage, and consistently productive. The daily run uses **only these** — it's
faster and avoids dead lanes.

**Optional lanes (run only when explicitly asked):**

`Reddit` · `Bluesky` · `X/Twitter` · `LinkedIn`

Skip these on the default/scheduled run. Add them when the user asks (e.g. "include
Reddit and LinkedIn today"). Why they're opt-in: **Reddit** is blocked from the
cloud/CLI environment (no verifiable results without an authenticated browser or a
Reddit-API connector); **Bluesky** post text renders client-side and rarely
surfaces in search; **X/Twitter** and **LinkedIn** are best-effort search-only and
always `manual` (you post by hand) — valuable for social selling, but pointless on
an unattended run. Recipes for all four are kept below for on-request use.

Give each subagent the **same brief** (below), specialized with that network's
search recipe. Each returns **up to 15** signals. The orchestrator then dedupes,
ranks across all networks, assembles the report, posts a summary to Slack, and
publishes the full report to Notion. Default-run yield is up to ~75 signals/day
(all nine lanes ~135), but **quality beats volume** — a subagent that
honestly finds 6 strong signals should return 6, not pad to 15.

## The signal taxonomy (how to judge relevance)

Score each candidate by how directly it hits the framework's pain. Strongest
first:

1. **Explicit NFR talk** — "non-functional requirements", "quality attributes",
   "ilities". Highest intent; they already use the vocabulary.
2. **Reliability / incidents** — outages, post-mortems, on-call burnout, SLO/SLA,
   error budgets. Reliability treated as an afterthought.
3. **Security / compliance** — breaches, CVEs, SOC 2, pen tests, audits, GDPR.
4. **Tech debt / rewrite** — "technical debt", legacy, "we should refactor",
   "ship fast and fix later".
5. **Performance / scalability** — "doesn't scale", latency, p99, bottleneck,
   load testing without a target.
6. **Agile process gap** — Definition of Done, acceptance criteria, backlog,
   sprint planning that ignores non-functional work. (The framework's core wedge.)
7. **Maintainability / quality** — "hard to maintain", test coverage, brittle,
   tight coupling.
8. **Growth / scaling org** — hypergrowth, Series A/B, "scaling the team".

**Rank a candidate higher when it:** trips more than one category (rich pain);
is fresh (posted within ~48h, still live); and has engagement (replies/upvotes =
more eyes on your comment). **Drop** false positives like "performance review"
(HR), "stock performance", or off-topic keyword collisions. Skip anything older
than a few days unless the thread is clearly still active.

## Per-subagent brief

Each network subagent must:

1. Search its network for current threads matching the taxonomy (recipe below).
2. Keep only genuine matches; judge relevance, don't keyword-match blindly.
3. Return **up to 15**, ranked, each as a record with:
   - **Title** and **direct URL**
   - **Network** and rough **age** (e.g. "~6h", "2d")
   - **Why it matters** — which taxonomy categories it hits
   - **Engagement** — upvotes/replies if visible
   - **Draft comment** — 3–6 sentences, value-first, per the playbook below
   - **Mention here?** — `yes` / `soft` / `no` / `manual`, per that network's etiquette

## Network search recipes

The first five are the **default** lanes; the last four are **optional** (run only
on request — see "How it runs" above).

- **Hacker News** — search `hn.algolia.com/?dateRange=pastWeek` (or web search
  `site:news.ycombinator.com`) for: non-functional requirements, technical debt,
  outage post-mortem, reliability SLO, "doesn't scale", definition of done.
  Etiquette: most promo-allergic — insight only, **mention = no**.
- **Reddit** *(optional lane)* — search within r/ExperiencedDevs, r/devops, r/sre,
  r/agile, r/softwarearchitecture, r/programming, r/scrum for the taxonomy terms.
  Many subs ban self-promo — **mention = no/soft**, disclose if you mention
  anything you made. Note: blocked from cloud/CLI — needs an authenticated browser
  or a Reddit-API connector to return results.
- **dev.to** — search dev.to (tags: architecture, devops, agile, testing) for
  recent posts/comments. More promo-tolerant — **mention = soft**.
- **Lobsters** — search lobste.rs (tags: practices, devops, testing, security).
  Small and high-signal — **mention = no**, insight only.
- **Stack Overflow** — search recent questions tagged architecture, scalability,
  performance where the asker is stuck on a non-functional concern. Answer the
  real question; **mention = soft**, only as supporting material with disclosure.
- **GitHub** — search issues and discussions for "non-functional requirements",
  "flaky tests", "technical debt", reliability. Technical perspective only;
  **mention = no**.
- **Bluesky** *(optional lane)* — search bsky.app for technical debt, non-functional
  requirements, reliability incident, scaling pain. Conversational — **mention =
  soft**. Note: post text renders client-side and rarely surfaces in search.
- **X/Twitter** *(optional lane)* — see the best-effort note below. Best-effort,
  search-only, **mention = manual**.
- **LinkedIn** *(optional lane)* — see the best-effort note below. Best-effort,
  search-only, **mention = manual**.

## Best-effort lanes: X/Twitter and LinkedIn — read before promising results

Neither network offers an open way to keyword-search public posts: **X's search
API is paywalled** and logged-out access is restricted, and **LinkedIn has no
post-search API** with most content behind a login wall. So these two subagents do
**best-effort discovery only** via web search:

- X/Twitter: queries like `site:x.com technical debt`, `site:twitter.com
  "non-functional requirements"`, or dev hashtags (#SRE, #devops, #softwarearchitecture).
- LinkedIn: queries like `site:linkedin.com/posts technical debt`, `linkedin
  "non-functional requirements" post`.

Expect these to be the **thinnest** lanes — often only a handful of results,
sometimes none. Hard rules for both:
- **Do not** log in, bypass an auth wall, or scrape. If a fetch hits a login
  page, record the public URL and move on.
- Return whatever public posts surface, with drafted comments, but mark every one
  **manual** — the user posts these by hand. Never auto-engage on X or LinkedIn.
- If results are thin, say so plainly in the report rather than padding.

## Comment playbook (how to draft without getting flagged)

**The one rule:** every comment must be useful even if the reader never clicks
anything. If deleting the framework mention would gut the comment, rewrite it.

Structure each draft as: (1) one sentence showing you actually read their
situation — no "Great post!" filler; (2) one concrete, usable idea from the NFR
approach they can act on today; (3) optional, only if it truly helps and the
network allows, a soft pointer to the framework/free guide — never a hard sell;
(4) disclosure if you mention anything you built.

Keep it 3–6 sentences, plain peer-to-peer engineer voice, one link maximum, no
buzzwords. **Never lead with the framework.** Don't reuse the same comment across
threads — each is bespoke. Don't argue to look smart; add, don't subtract. Don't
invent experience or stats.

## Assemble, summarize, and deliver

The summary goes to **Slack** (seen first, triggers action); the long report goes
to **Notion** (a clean, persistent, browsable page — better than a chat thread for
a daily report that runs long).

1. Collect all subagent records. **Dedupe** by URL and near-identical title.
2. **Rank** across networks by signal strength (taxonomy weight + multi-category
   + freshness + engagement).
3. Build the **executive summary** (the "summary on top"): total signals found,
   per-network counts, the **top 3–5 highest-value threads** as one-liners
   (network + why it matters + link), and any caveats (e.g. X or LinkedIn thin
   today).
4. Build the **full report**: one section per item — title, link, network, age,
   why-it-matters, engagement, the draft comment, and the mention-here flag.
5. **Publish the full report to Notion.** Create a **child sub-page** under the
   existing page **"Signals about NFR"** (TRENDev teamspace) using the
   create-pages tool with `parent: { page_id:
   38d1ee3b-16d7-805d-9768-ef25070b41fd }` (URL:
   https://app.notion.com/p/38d1ee3b16d7805d9768ef25070b41fd). Title it
   `NFR Prospecting Digest — YYYY-MM-DD`; body is the full ranked report, one
   section per network. The parent page stays a clean, browsable index of daily
   digests. Capture the new sub-page's URL to link from Slack.
6. **Post the executive summary to Slack** via the send-message tool, to the
   user's chosen channel (default `#nfr-prospecting`) or self-DM. This is what
   they read first — put a **link to the Notion sub-page at the top**.
7. **Fallbacks (in order), if Notion isn't connected/available:**
   - Post the **full report as Slack threaded replies** under the summary message
     (chunked by network, each within Slack's ~5000-char-per-message limit). Do
     **not** use a Slack Canvas — it is unavailable on free Slack plans
     (`not_supported_free_team`).
   - If Slack itself isn't connected, fall back to a **Gmail draft** (subject
     `NFR Prospecting Digest — DATE`, summary then full report) and tell the user
     to connect Notion + Slack for true hands-off delivery.
8. **Never auto-post comments.** Drafts are for the user's review and manual
   posting unless they've explicitly approved auto-posting for a specific network
   (X and LinkedIn are always manual).

## Scheduling (the hands-off part)

**Use a remote Routine, not a local or Cowork scheduled task.** Local and Desktop
tasks only fire while the app is open and the computer is awake — a sleeping or
closed laptop skips the run. A **remote Routine** runs on Anthropic's cloud even
when the machine is off, brings your connected MCP connectors (including Slack)
along by default, and supports the multi-subagent pattern this skill uses.

Set it up one of these ways, with schedule `0 8 * * *` and your timezone:
- Claude Desktop → **Schedule** (sidebar) → **New task** → **New remote task**
  (NOT "New local task").
- Or **claude.ai/code/routines** → create.
- Or **`/schedule`** in the Claude Code CLI (creates a scheduled routine).

**Recommended setup — attach this repo so the skill is the single source of truth.**
A cloud routine clones the repositories you configure and can read files from that
clone (it has no access to your laptop's local files). Attach the
`trendev/nfr-prospector` GitHub repo to the routine and let the prompt say "read
`.claude/skills/nfr-prospector/SKILL.md` and follow it exactly" — then editing this
file and committing to `main` updates the scheduled run automatically, with nothing
to change in the routine itself. Two more must-dos:

- **Enable the Slack and Notion connectors AND pre-authorize their tools.** An
  unattended run has nobody to click "allow," so every connector tool call will
  otherwise block on a permission prompt. Set each connector's `permitted_tools`
  (e.g. Slack: `slack_search_channels`, `slack_send_message`; Notion:
  `notion-create-pages`, `notion-fetch`, `notion-search`). Native tools
  (`Task`, `WebSearch`, `WebFetch`, `Read`, `Bash`) go in the session's
  `allowed_tools`.
- **Keep the Notion page URL in the prompt** (the routine can read SKILL.md, but
  the prompt is the most reliable place for the "Signals about NFR" target).

Ready-to-paste routine prompt:

> You are running the NFR Prospector workflow for the trendev/nfr-prospector repo.
> First read `.claude/skills/nfr-prospector/SKILL.md` and `CLAUDE.md` and follow
> SKILL.md exactly. Dispatch one subagent per **default** network — Hacker News,
> dev.to, Lobsters, Stack Overflow, GitHub — each finding up to 15 current
> conversations where teams are hitting non-functional-requirement pain (explicit
> NFR talk, reliability/incidents, security, tech debt, performance/scalability,
> Agile process gaps, maintainability, growth). (Skip the optional lanes — Reddit,
> Bluesky, X/Twitter, LinkedIn — unless this prompt says to include them.) For each,
> draft a value-first comment (3–6 sentences, never lead with the framework,
> disclose affiliation, one link max, per the skill's per-network etiquette). Dedupe
> and rank across all networks. Publish the full ranked report as a new Notion
> sub-page under "Signals about NFR"
> (https://app.notion.com/p/38d1ee3b16d7805d9768ef25070b41fd), titled "NFR
> Prospecting Digest — <today's date>". Then post to my Slack [#channel-or-DM] an
> executive summary message (totals, per-network counts, top 3–5 threads as
> one-liners, plus any caveats) with a link to that Notion page at the top. If
> Notion is unavailable, fall back to posting the full report as Slack threaded
> replies, then a Gmail draft. Never auto-post any comment.

Notes: Routines are a paid-plan feature (research preview). Each run is a fresh,
stateless session — fine for a daily digest. Runs share your usage quota and may
start a few minutes late due to a consistent per-routine stagger. If you'd rather
keep it local, you must keep the computer awake (Desktop app → General → "Keep
computer awake"), but closing the lid still sleeps it — so the remote routine is
the reliable choice.

## Tuning

Everything here is a directive you can edit in place — change the networks, the
search terms per network, the per-network mention rules, the taxonomy weights, the
15-per-network cap, or the delivery target (the Slack channel and the Notion
"Signals about NFR" page ID both live in the delivery section above). No file other
than this one to touch.
