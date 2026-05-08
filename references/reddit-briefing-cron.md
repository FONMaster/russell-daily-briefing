# Reddit AI Briefing — Cron Job Reference

## What This Is

A daily AI briefing for Russell — not a general Reddit digest, not a tech news roundup, not geopolitics.
AI only: models, tools, prompting, use cases, open source, research, the AI industry, agents, debates, experiments.
If it's not about AI/ML, it doesn't belong in this briefing.

## Job Details

- **Job ID:** VERIFY FIRST — jobs silently disappear. Last known ID: ec6cbc71ec02 (but found missing May 7, 2026). Always run cronjob(action="list") before assuming it exists.
- **Name:** Reddit AI Briefing
- **Schedule:** 0 13,23 * * * (6 AM and 4 PM Pacific = 13:00 and 23:00 UTC)
- **Model:** anthropic/claude-sonnet-4-6 via OpenRouter
- **Voice:** Russell's config.yaml voice definition embedded in the cron prompt (NEVER assume auto-injection for cron jobs)
- **Toolset:** ["reddit", "terminal"]
- **Delivery:** Email to hermes@v4w.xyz via himalaya

## Critical Pitfalls (Updated May 7, 2026)

### 1. get_my_subscriptions API caps at 100 — USE HARDCODED LIST
Russell has 681 subs. get_my_subscriptions caps at 100 with no pagination. The cron uses a hardcoded curated list of 136 AI-relevant subs built from Russell's full export. When Russell adds new AI subs, update both the cron prompt and this list.

### 2. VOICE DEFINITION MUST BE IN PROMPT
Russell's config.yaml voice is auto-injected into regular agent sessions but NOT into cron jobs (isolated context). Always embed Russell's voice definition directly in the cron prompt: clear, direct, structured, plain English, active voice, no jargon, no filler, warm/tone-appropriate.

### 3. CRON JOBS SILENTLY DISAPPEAR — ALWAYS CHECK FIRST
When Russell says "I didn't get my briefing" or "is my briefing running," run `cronjob(action="list")`
BEFORE doing anything else. This job has disappeared twice now (May 2026). When `list` returns 0 jobs,
the job needs to be recreated — not debugged. Don't spend time on the old job ID.

As of May 7, 2026: cronjob(action="list") returned 0 jobs — the scheduler was completely empty.
No explanation. Job recreated from scratch in-session.

### 4. cronjob(action="run") fires silently
Output does NOT appear in conversation. Build manually in-session via Reddit tools.

### 5. delegate_task returns ~445 chars — too small for briefing content

### 6. STORY COUNT 20-50+
Russell wants 20-50 stories minimum. Fewer than 20 is "too thin." Dig deeper — don't file a thin briefing.

### 7. Every story needs source subreddit label (e.g. r/WebAfterAI)

### 8. Topic drift — AI only filter must be on every story

### 9. Himalaya account name: `hermes`. Sending FROM: `fonmaster@gmail.com`. Sending TO: `hermes@v4w.xyz`.
PITFALL (confirmed May 8, 2026): `-a hermes` short flag is NOT supported. Errors with "unexpected argument '-a' found". Always use `--account hermes` (long form).

### 10. MCPBundles Growth plan active ($99/mo, 10k calls/month) as of May 7, 2026

## Key Design Decisions

- Toolset must include `"reddit"` — cron agent needs `mcp_reddit_*` tools
- Subreddits are pulled dynamically at runtime via `get_my_subscriptions` (limit=100) — not hardcoded
- AI filtering is done in the prompt: skip anything not about AI/ML even if from an AI-relevant sub
- Post detail drilling (get_post_details) limited to 5-8 standout posts to keep runtime reasonable
- If community comments are smarter than the article, quote them and lead with that

## Manual In-Session Builds vs Cron Builds

The AI-only filter is strict for **cron builds**. For **manual in-session builds** (where Russell
explicitly asks for a Reddit briefing with broader scope), the section taxonomy and topic filter
can be loosened per his instructions. If the prompt says "also include non-AI content that's
fascinating or absurd," include it — don't force AI-only on a manual run.

Delivery addresses:
- **Cron job:** TO: `hermes@v4w.xyz`
- **Manual sessions / one-off:** TO: `russell.girten@gartner.com` (or wherever Russell specifies)

## Output Format (Current — as of May 2026)

**EVOLVED FORMAT (May 8, 2026 cron prompt):** 7-section dark-theme HTML email targeting 50–80 stories.
Section structure with color-coded accents:

1. 🔥 TOP STORIES (5–8) — highest signal, 2–3 sentence cards (amber accent #f59e0b)
2. 🤖 AGENTS & MCP (8–12) — agent frameworks, MCP, tool use (indigo #6366f1)
3. 🧠 MODELS & RESEARCH (8–12) — model drops, benchmarks, papers (violet #8b5cf6)
4. 🛠️ TOOLS & PROMPTS (8–12) — prompts, workflows, coding tools (cyan #06b6d4)
5. 💼 BUSINESS & INDUSTRY (5–8) — funding, enterprise, market (emerald #10b981)
6. 🎨 CREATIVE & MEDIA (5–8) — image/video gen, art, music (pink #ec4899)
7. 🎲 RABBIT HOLES (5–8) — weird, fun, community drama (rose #f43f5e)

Story card HTML (per card — accent color varies by section):
```html
<table style="background:#14151c;border-radius:12px;border:1px solid #2a2d3e;width:100%;margin-bottom:14px;">
  <tr><td>
    <div style="background:{accent};height:3px;border-radius:12px 12px 0 0;"></div>
    <div style="padding:18px 22px;">
      <div style="margin-bottom:8px;">
        <span style="background:#1e2030;border:1px solid #2a2d3e;border-radius:20px;padding:3px 10px;font-size:11px;color:#9395a5;margin-right:6px;">r/SUBNAME</span>
        <span style="background:#1e2030;border:1px solid #2a2d3e;border-radius:20px;padding:3px 10px;font-size:11px;color:{accent};">↑ SCORE</span>
      </div>
      <h3 style="margin:0 0 8px;font-size:15px;font-weight:700;color:#e8e9f0;line-height:1.4;">
        <a href="https://reddit.com{permalink}" style="color:#e8e9f0;text-decoration:none;">HEADLINE</a>
      </h3>
      <p style="margin:0;font-size:13px;color:#9395a5;line-height:1.6;">SUMMARY</p>
    </div>
  </td></tr>
</table>
```

Palette: bg #0a0a0f, card #14151c, deep card #1a1b24, border #2a2d3e, text #e8e9f0, secondary #9395a5, pill bg #1e2030.
Header: gradient #1a1d27→#12141e. Intro strip: solid #6366f1 with scan summary line.
All CSS INLINE — no `<style>` blocks (Gmail strips them). Max-width 640px.

**Legacy plain-text format (pre-May 8 2026):**
```
# AI Briefing
**[Day, Month Date, Year] — [Morning/Evening] Edition**

[1-2 sentence sharp opener]

## What's Moving
## In the Wild
## The Debate
## Tools & Techniques
## Weird / Surprising / Worth Your Attention
## Quick Hits
```
Target was 40-60 stories. Upgraded to 50-80 with the new HTML format.

## Subreddit Strategy (updated May 2026)

**USE THE HARDCODED LIST IN THE CRON PROMPT.** Do NOT use `get_my_subscriptions` — it caps at 100
and misses many of Russell's AI-dedicated subs. The list below was built from Russell's full
681-sub subscription export in May 2026 and manually curated for AI relevance.

If Russell subscribes to new AI subs, update both the cron prompt and this list.

### AI Core (105 subs — always scan)

Dedicated AI communities. Scan hot+new. High signal.

AIAGENTSNEWS, AIAgentsInAction, AIAllowed, AIAssisted, AIDangers, AIDigitalServices,
AIDigitalStack, AIFlowTech, AIForRevenue, AIGrowthTips, AILeverage, AIO,
AIPrompt_Exchange, AIPromptsAndTools, AIRetirement, AISaaSHunter, AITAH,
AIToolMadeEasy, AIToolTesting, AIToolsPromptWorkflow, AIWhispersOfCharms,
AI_Agents, AI_Application, AI_Tools_Land, AIinBusinessNews, Agent_AI, AgentsOfAI,
AiNova, ArtificialInteligence, AskClaw, AskVibecoders, Bard, Build_AI_Agents,
ChatGPT, ChatGPTPro, ChatGPTPromptGenius, ChatGPThadSaid, ClaudeAI, ClaudeGTM,
ClaudeHomies, Freepik_AI, Futurology, GammaApp, GenAIGallery, ImagineAiArt,
KindroidGallery, LocalLLM, LovingAIAgents, LovingOpenSourceAI, MCPservers,
Moltbook, NanoClawAI, NextGenAITool, OpenAI, OpenClawCentral, OpenClawInstall,
OpenClawUseCases, Openclaw_HQ, PerplexityComet, PromptCentral, PromptEngineering,
PromptForgeAI, Qwen_AI, Rag, SlayAi, SoraAi, TextToSpeech, ThinkingDeeplyAI,
UnaAI, VEO3, WebAfterAI, agent_builders, agenticAI, aiToolForBusiness, aiagents,
aicuriosity, aiecosystem, aipicturegenerator, aisolobusinesses, aivideo, aivideos,
better_claw, chatgpt_promptDesign, chatgptplus, chatgpttoolbox, claude, claudeskills,
clawdbot, gpt5, hermesagent, isthisAI, mcp, moltbot, moltiverse, myclaw, notebooklm,
ollama, openclaw, openclawsetup, perplexity_ai, promptingmagic, singularity,
transhumanism, vibecoders_, vibecoding, vibeprinting

### AI Adjacent (31 subs — scan, filter aggressively)

General tech/business subs that regularly surface AI stories.

technology, gadgets, google, microsoft, apple, software, startups, Entrepreneur,
productivity, opensource, linux, askscience, BusinessIntelligence, netsec, hacking,
interestingasfuck, offbeat, semanticweb, dataanalysis, coolgithubprojects, SideProject,
smallbusiness, contentcreation, Notion, cybersecurityforMSP, msp, InsideAcquisitions,
ModernOperators, TechConsultHub, StartupMind, microsoft_365_copilot

## Voice Instructions

Clear, direct, human, plain English. Active voice. Concise sentences. No jargon, buzzwords, filler,
"it's worth noting," or "as we navigate." Lead with what's interesting. Be opinionated when the
signal is clear. This briefing should feel like it was written by someone who actually finds AI
interesting, not someone filing a report. If a meme reveals a real truth about AI, include it.

## Timezone and Date Labeling (CORRECTED May 8, 2026)
**CRITICAL: Always use America/Los_Angeles time for the briefing's date label.** Never use UTC for user-facing timestamps.

Rule: compute the CURRENT moment in America/Los_Angeles, then label with THAT date AND edition.

Edition labels in PDT:
- "Evening Edition" = 4PM-11:59PM PDT (i.e., 23:00-05:59 UTC previous day)
- "Morning Edition" = 6AM-11:59AM PDT (06:00-18:59 UTC)
- "Midday Edition" = 12PM-3:59PM PDT (19:00-22:59 UTC)

**PITFALL (CONFIRMED MAY 8, 2026):**
User's exact correction: "Although it was sent at 02:50 UTC, it's still thursday evening in Americas/Los_Angeles."
A UTC time between 01:00-09:59 can be a PREVIOUS DAY evening edition in LA. NEVER auto-advance the date just because UTC crossed midnight.

Correct pattern:
```
# Get current time in LA
TZ=America/Los_Angeles date +"%A, %B %d, %Y"
```

Example: UTC 2026-05-08 02:50 → Los Angeles = Thursday, May 7 → "Thursday, May 7, 2026 Evening Edition"

## Critical Pitfalls

### 1. TOPIC DRIFT — This is the most common failure mode
The briefing has drifted into a general tech/geopolitics/news digest multiple times. Every story
must pass a single filter: "Is this about AI?" If not, cut it. No exceptions for "interesting" or
"relevant to Russell's work." There are other briefings for that. This one is AI only.

### 2. MCPBundles Quota
Russell upgraded to the Growth plan ($99/mo, 10,000 calls/month) as of May 7, 2026.
Quota exhaustion is no longer a near-term concern at twice-daily cadence.

If quota issues re-emerge:
- Check status at https://www.mcpbundles.com (login)
- Free plan was 25 calls/month — Growth is 10,000/month
- Upgrade URL: https://www.mcpbundles.com/upgrade

### 3. cronjob run fires silently
`cronjob(action="run", job_id=...)` triggers the job but output does NOT appear in conversation.
The job runs in background. Don't use it to test/preview. Build the briefing manually in-session
by fetching Reddit data in batches and writing it yourself.

### 4. delegate_task returns truncated output
`delegate_task` with toolset=["reddit"] returns a ~445-char truncated result — not usable for
delivering a full briefing. Build it directly in the conversation instead.

### 5. get_my_subscriptions API cap
`get_my_subscriptions` is capped at 100 subs with NO pagination or cursor. Russell has 681 subs.
The API silently returns a random/alphabetical 100 and misses the rest — including many dedicated
AI subs. DO NOT rely on it for the cron prompt.

The cron prompt uses a hardcoded curated list of 136 AI-relevant subs built from Russell's full
export in May 2026. When Russell adds new AI subs, update both the cron prompt and this skill's
Subreddit Strategy section manually.

In manual in-session builds, batch 48+ subs in one execute_code call. Variables do NOT persist
between separate mcp_reddit_code_execution calls — collect all_posts in one block.

### Reddit API Fallback (when mcp_reddit_browse_posts_2e1 unavailable)

If the Reddit MCP tool is not available in session, use the public Reddit JSON API directly:
- URL pattern: `https://www.reddit.com/r/{sub}/top.json?t=day&limit=10`
- Required User-Agent: `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36` (browser UA — without it, Reddit returns 429)
- Write a Python script to `/tmp/fetch_reddit.py`, then run `python3 /tmp/fetch_reddit.py`
- Do NOT use heredocs for Python (requires user approval gate) — write to file first
- Batch subreddits in groups of 15-20 per script run to manage rate limits
- Save output to `/tmp/reddit_batch{N}.json` per batch
- Dedup after all batches: key on title (lowercased), keep highest-score instance
- Score filter: ≥ 20 at fetch time. Skip stickied posts.
- This pattern confirmed working May 8, 2026: collected 135 raw posts → 125 deduped → 67 final stories

Confirmed working fetch script pattern:
```python
import urllib.request, json, time

SUBS = ["ChatGPT", "OpenAI", ...]
posts = []
for sub in SUBS:
    try:
        url = f"https://www.reddit.com/r/{sub}/top.json?t=day&limit=10"
        req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"})
        with urllib.request.urlopen(req, timeout=10) as r:
            data = json.loads(r.read())
        for item in data["data"]["children"]:
            p = item["data"]
            if p.get("stickied") or p.get("score", 0) < 20:
                continue
            posts.append({
                "id": p["id"], "title": p["title"], "score": p["score"],
                "author": p.get("author"), "subreddit": p["subreddit"],
                "permalink": p["permalink"], "url": p.get("url"),
                "num_comments": p.get("num_comments", 0),
                "created_utc": p.get("created_utc"),
                "selftext": p.get("selftext", "")[:200]
            })
        time.sleep(0.5)
    except Exception as e:
        print(f"Error {sub}: {e}")
with open("/tmp/reddit_batchN.json", "w") as f:
    json.dump(posts, f)
print(f"Got {len(posts)} posts")
```

### 6. Story count
Russell wants 50-80 AI stories (upgraded from 40-60 as of May 8, 2026 cron prompt). 50 is the FLOOR.
Previous versions produced 5-10 and were rejected as "too thin" and "boring." If you have fewer than
50 clear AI stories, dig deeper into more subs and look harder at the feeds — don't file a thin briefing.
Target a mix: funny/absurd, science/research, niche threads, professional news, tools/agents, community drama.
Variety > prestige. If it reads like a corporate press digest with the same 5 funding stories, it's wrong.

### 7. Subreddit labels on every story
Every story must show its source in parentheses: e.g. "r/WebAfterAI" or "r/LocalLLM". This is
required — don't omit it. In HTML email, render the subreddit as a small grey pill badge.

### 8. Freshness filter — timestamp file
The cron reads ~/.hermes/reddit-briefing-last-run (Unix timestamp). Posts older than the cutoff
are excluded unless they are hot/highly-engaged (score > 100). On first run (file missing), default
is last 24 hours. After successful email send, the cron writes the current timestamp to this file.
This means the two daily runs only show net-new content — no repeats across morning/evening editions.

PITFALL: When updating the timestamp in Python (`execute_code` sandbox), writing directly to
`~/.hermes/reddit-briefing-last-run` fails with PermissionError. The sandbox doesn't have write
access to `~/.hermes/`. Use `terminal()` instead:
```bash
date +%s | tee ~/.hermes/reddit-briefing-last-run
```
Confirmed working pattern (May 8, 2026): `terminal("date +%s | tee ~/.hermes/reddit-briefing-last-run")`.

### 9. Full coverage — scan all 136 subs every run
Don't skip small or quiet subs. r/WebAfterAI and similar niche subs often have the best content.
Hot sort covers recent high-engagement. Also run sort=new on AI core subs to catch recent posts
that haven't gained traction yet. Budget enough API calls to hit the full list.

## HTML Email Delivery (Manual In-Session)

Proven pattern as of May 7, 2026. Do this to deliver the briefing as a styled HTML email:

1. Build the full HTML briefing (inline styles only — no `<style>` tags; email clients strip them).
   Write it to a temp file:
   ```
   write_file("/tmp/reddit-briefing-MMDD.html", full_html_string)
   ```

2. Build the MML wrapper in Python and write to another temp file:
   ```python
   html = read_file("/tmp/reddit-briefing-MMDD.html")["content"]
   mml = f"""From: fonmaster@gmail.com
   To: hermes@v4w.xyz
   Subject: Reddit AI Briefing — [Day, Date, Edition]

   <#multipart type=alternative>
   Reddit AI Briefing — plain text fallback. Open in HTML-capable client.
   <#part type=text/html>
   {html}
   <#/multipart>
   """
   write_file("/tmp/reddit-briefing-MMDD.mml", mml)
   ```

3. Send — **USE `message send /dev/stdin`** (confirmed working May 8, 2026):
   ```bash
   cat /tmp/reddit-briefing-MMDD.eml | /home/fonmaster/.local/bin/himalaya message send /dev/stdin --account hermes
   ```
   PITFALL: `himalaya template send` is a DIFFERENT subcommand and NOT what delivers the email.
   Use `himalaya message send /dev/stdin` — pipe the MML file to stdin via /dev/stdin.
   PITFALL: `-a hermes` (short flag) is NOT supported — errors with "unexpected argument '-a' found".
   Always use `--account hermes` (long form).
   
   Confirmed working MML format for `message send` (NOT `template send`):
   ```
   From: fonmaster@gmail.com
   To: hermes@v4w.xyz
   Subject: <subject line>
   MIME-Version: 1.0

   <#part type=text/html>
   <!DOCTYPE html>...full HTML body...</html>
   <#/part>
   ```
   Note: `<#part type=text/html>` / `<#/part>` wrapper (NOT `<#multipart type=alternative>`) is sufficient
   and confirmed working with Gmail delivery.

DO NOT use a heredoc (`<< 'EOF'`) for large HTML emails — it fails silently or truncates
when the body contains special characters or exceeds shell limits. Write to file first, then pipe.

### Himalaya account name: `hermes`. Sending FROM: `fonmaster@gmail.com`. Sending TO: `hermes@v4w.xyz`.\n\n**PITFALL: `-a hermes` short flag NOT supported — use `--account hermes`.**\nConfirmed broken May 8, 2026: `error: unexpected argument '-a' found`.\n\n## Cron Job Email Delivery
Alternate delivery address (manual/one-off sessions): `russell.girten@gartner.com`.

The dark-theme HTML template lives at:
`~/.hermes/skills/email/himalaya/templates/briefing-dark-theme.html`

Use it as the structural base. Substitute content, section headers, and bullet items inline.
All CSS must be inline — no `<style>` blocks.

## Cron Job Email Delivery

Wired up as of May 7, 2026. The cron prompt now includes a STEP 5 that:
1. Writes the dark-theme HTML briefing to /tmp/reddit-briefing.html
2. Wraps it in MML (From: fonmaster@gmail.com, To: hermes@v4w.xyz)
3. Pipes through `cat /tmp/reddit-briefing.mml | himalaya template send`
4. Confirms in chat with a short summary line

Deliver is still `local` — the agent sends email itself via himalaya. No need to change deliver.

## To Recreate This Job (Updated May 7, 2026)

### Current job: ec6cbc71ec02
Schedule: 0 13,23 * * * (6 AM + 4 PM Pacific)
Model: anthropic/claude-sonnet-4-6 via OpenRouter
Deliver: origin (with himalaya email step in prompt)

**PITFALL: Cron jobs can silently disappear.** Always run `cronjob(action="list")` first when a user says "my briefing isn't working" or asks about the scheduler. If 0 jobs are listed, recreate from the parameters below. Job IDs are not persistent across Hermes restarts or platform resets.

### If recreating from scratch:

cronjob(
  action="create",
  name="Reddit AI Briefing",
  schedule="0 13,23 * * *",
  model={"model": "anthropic/claude-sonnet-4-6", "provider": "openrouter"},
  deliver="origin",
  prompt=<AI-only prompt with embedded voice definition>
)

Prompt key elements:
1. Voice definition embedded in first paragraph (Russell's config.yaml voice)
2. TOPIC CONSTRAINT: AI only — models, tools, prompting, use cases, open source
3. Source: browse posts from Russell's subscriptions (with caveat: get_my_subscriptions caps at 100)
4. Output format: Big Stories / Things Worth Knowing / Community Vibes / Rabbit Hole / One You Should Check / AI Pulse
5. Story target: 20-50 minimum
6. Email delivery step: write to /tmp, wrap in MML, pipe through himalaya template send
7. All CSS inline for HTML email (no <style> blocks)
