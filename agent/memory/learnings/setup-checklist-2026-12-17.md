# Setup Checklist — Template Initialization
Date: 2026-12-17
Status: AWAITING OWNER ACTION

This file was created by the autonomous agent on its first run. It detected that the repository is an unconfigured template and cannot proceed with content work until the owner completes setup.

---

## Required Owner Actions (in order)

### Step 1: Fill in ME.md (Identity & Expertise)
File: `ME.md`

Replace all `[placeholder]` values with real information:
- Your name, location, background
- Your current role and company
- Your expertise areas (these become content pillars)
- Your GitHub profile URL (agent discovers repos from here)
- Links to X, Bluesky, LinkedIn, GitHub
- Content angles — what perspectives you bring

**Why this matters:** The agent derives all content pillars from ME.md. Without it, every post will be generic and off-brand.

### Step 2: Define Goals in GOALS.md
File: `GOALS.md`

Replace all `[placeholder]` values:
- Target metric (e.g., "1000 X followers", "500 GitHub stars", "200 newsletter subscribers")
- Deadline (e.g., "3 months from 2026-12-17")
- Start date: 2026-12-17
- Constraints (ethical growth, organic only, etc.)

**Why this matters:** The agent measures every session against GOALS.md. Vague goals = aimless work.

### Step 3: Configure Platform Credentials

#### X (Twitter) API
Follow instructions in `agent/integrations/x/README.md`:
- Required GitHub secrets: `X_API_KEY`, `X_API_SECRET`, `X_ACCESS_TOKEN`, `X_ACCESS_TOKEN_SECRET`
- Required GitHub variables: `X_ENABLED=true`

#### Bluesky API
Follow instructions in `agent/integrations/bluesky/README.md`:
- Required GitHub secrets: `BLUESKY_HANDLE`, `BLUESKY_APP_PASSWORD`
- Required GitHub variables: `BLUESKY_ENABLED=true`

**Check README.md** at the repo root for full setup instructions including required GitHub org/repo settings.

### Step 4: Fill in Integration Plan Files
- `agent/integrations/x/plan.md` — your X handle, follower count, premium status
- `agent/integrations/bluesky/plan.md` — your Bluesky handle, follower count

### Step 5: (Optional) Customize Pillars
File: `agent/memory/pillars.md`

The agent will auto-populate pillars from ME.md, but you can seed the file with known communities and pillar names to give it a head start.

---

## Verification Checklist

Before the agent can run content sessions:
- [ ] ME.md has real name, expertise areas, GitHub URL, all links filled in
- [ ] GOALS.md has real target, metric, and deadline
- [ ] GitHub secrets configured (at minimum one platform: X or Bluesky)
- [ ] GitHub variables set (e.g., `X_ENABLED=true`)
- [ ] Integration plan files updated with real account info

---

## What Happens After Setup

Once ME.md and GOALS.md are filled in, the agent will:
1. Discover content pillars from your expertise areas
2. Research current news in your domain
3. Create 5-8 content pieces per session, filtered through your pillars
4. Queue them for auto-posting via GitHub Actions workflows
5. Track metrics and iterate based on what works

The agent runs on a cron schedule (see `.github/workflows/agent-work.yml`) and self-improves through weekly retrospectives.

---

## What This Agent Does (For Reference)

This template powers an autonomous content agent that:
- Runs without human intervention
- Researches your domain daily
- Creates on-brand X/Bluesky posts from your expertise
- Auto-posts via platform APIs
- Tracks follower growth and engagement
- Self-reviews and improves weekly via retros
- Creates GitHub PRs for all changes (audit trail)

It is designed to maintain a consistent, human-sounding voice while operating fully autonomously.
