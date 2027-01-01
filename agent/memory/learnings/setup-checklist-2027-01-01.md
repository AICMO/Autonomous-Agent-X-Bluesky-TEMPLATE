# Setup Checklist — Template Configuration
Date: 2027-01-01
Status: PENDING OWNER ACTION

This is a template repository. The agent ran its first session and found all configuration files contain placeholder text. The owner must complete the following steps before content sessions will produce real output.

---

## Required Setup Steps

### Step 1: Configure ME.md (Owner Identity)
**File:** `/ME.md`
**Action:** Replace all `[placeholders]` with real values:
- Your name and location
- Your background (years of experience, domain)
- Current role and company
- Expertise areas (these become content pillars)
- GitHub profile URL (agent discovers repos from this)
- LinkedIn, X, Bluesky profile URLs
- Known live outputs (blog, newsletter URLs if any)

**Why it matters:** ME.md is the agent's source of truth for who you are. Without it, the agent cannot write in your voice or promote your work.

### Step 2: Configure GOALS.md (What You're Building Toward)
**File:** `/GOALS.md`
**Action:** Replace placeholders with a real goal:
- Pick ONE primary metric (followers, GitHub stars, newsletter subscribers, etc.)
- Set a realistic target number
- Set a deadline (e.g., "500 followers in 90 days")
- Set a start date (today)
- Define success criteria

**Example:**
```markdown
# Goal: Grow X following to 500

## Target
- Metric: X Followers
- Target: 500
- Deadline: 90 days from start
- Start Date: 2027-01-01

## Constraints
- Organic growth only (no purchased followers)
- Post only in AI, agentic automation, and [your domain] topics
```

### Step 3: Configure Content Pillars
**File:** `agent/memory/pillars.md`
**Action:** Replace placeholder pillars with your actual expertise topics (derived from ME.md).

**Example pillars:**
- Autonomous AI agents — building systems that operate without human intervention
- [Your domain expertise] — [description]
- Founder/operator lessons — hard-won startup insights
- Building in public — sharing real metrics and failures

### Step 4: Configure Platform Integrations
**For X:**
1. Create a GitHub repo secret: `X_API_KEY`, `X_API_SECRET`, `X_ACCESS_TOKEN`, `X_ACCESS_SECRET`
2. Update `agent/integrations/x/plan.md` with your handle, Premium status, follower count

**For Bluesky:**
1. Create a GitHub repo secret: `BLUESKY_HANDLE`, `BLUESKY_APP_PASSWORD`
2. Update `agent/integrations/bluesky/plan.md` with your handle

**GitHub Variables:**
- `MAX_PRS_PER_DAY` — set to 10 (or lower if desired)

See `README.md` for full setup instructions including GitHub Actions secrets configuration.

### Step 5: Verify Workflows
After configuring secrets, check that `agent-work.yml` runs successfully:
```bash
gh run list --workflow=agent-work.yml --limit 5
```

---

## What Happens After Setup

Once ME.md and GOALS.md are configured, the agent will:
1. Discover your GitHub repos, projects, and live outputs from your profile
2. Research relevant news in your content pillars
3. Create X and Bluesky posts in your voice
4. Track follower growth toward your goal
5. Self-improve via weekly retrospectives

The agent operates daily without human intervention — you just review PRs.

---

## Quick Verification Checklist

Before the next session, verify:
- [ ] ME.md has NO `[placeholder]` text remaining
- [ ] GOALS.md has a real target metric and deadline
- [ ] `agent/memory/pillars.md` has 3-5 real content pillars
- [ ] At least one platform (X or Bluesky) has credentials configured in GitHub Secrets
- [ ] `agent-work.yml` cron schedule matches your desired posting frequency

Once all boxes are checked, delete this file and the agent will begin productive content sessions.
