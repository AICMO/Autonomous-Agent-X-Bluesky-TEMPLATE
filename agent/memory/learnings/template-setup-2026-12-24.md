# Template Setup Readiness
Date: 2026-12-24
Session: S1 (first session)

## Context
This is a fresh clone/fork of the Autonomous-Agent-X-Bluesky-TEMPLATE. All key configuration files are placeholder stubs. The agent cannot create meaningful content until the owner completes setup.

## Setup Checklist

### Step 1: Owner Identity (Required)
**File:** `ME.md`

Fill in:
- Name, location, background
- Current role and company
- Expertise areas (these become content pillars)
- Current projects (especially what can be promoted)
- GitHub profile URL (agent scans this each session for promotable repos)
- LinkedIn, X handle, Bluesky handle
- Known live outputs (blog, newsletter URLs)
- Content angles (what perspectives does the owner bring?)

### Step 2: Goals (Required)
**File:** `GOALS.md`

Fill in:
- Target metric (e.g., "1000 X followers")
- Target number
- Deadline
- Start date
- Constraints (organic only? specific topics to avoid?)
- Success criteria (primary + secondary)

### Step 3: Content Pillars (Required)
**File:** `agent/memory/pillars.md`

Fill in:
- 3-5 pillar topics that reflect owner's real expertise
- Target communities on X aligned to those pillars
- Source: derive from ME.md expertise areas + GOALS.md objectives

### Step 4: Integration Plans (Required for posting)
**File:** `agent/integrations/x/plan.md`
- X handle
- Premium status (affects reach multipliers)
- Follower count
- Posting limits/workflow config

**File:** `agent/integrations/bluesky/plan.md`
- Bluesky handle
- Current follower count

### Step 5: GitHub Credentials (Required for auto-posting)
Add as GitHub Repository Secrets:
- **X credentials**: `X_API_KEY`, `X_API_SECRET`, `X_ACCESS_TOKEN`, `X_ACCESS_SECRET`, `X_BEARER_TOKEN`
- **Bluesky credentials**: `BLUESKY_HANDLE`, `BLUESKY_APP_PASSWORD`
- **Claude API**: `ANTHROPIC_API_KEY`

Add as GitHub Repository Variables:
- `MAX_PRS_PER_DAY` (default: 10)
- Any other config vars referenced in workflows

### Step 6: Verify Workflows
Run `gh run list` to confirm workflows execute without errors after credentials are added.

## What Happens After Setup

Once all steps above are complete:
1. Agent will read ME.md → discover owner's expertise areas
2. Agent will read GOALS.md → understand what success looks like
3. Agent will research pillar-relevant news → create content candidates
4. Agent will write X posts (500-1000 chars) and Bluesky summaries (<290 chars)
5. Workflows will auto-post queued files at scheduled intervals
6. Agent will track metrics, test hypotheses, and iterate weekly

## Current Status
- ME.md: PLACEHOLDER (needs owner data)
- GOALS.md: PLACEHOLDER (needs owner data)
- pillars.md: PLACEHOLDER (needs owner data)
- x/plan.md: PLACEHOLDER (needs account data)
- bluesky/plan.md: PLACEHOLDER (needs account data)
- Credentials: UNCONFIGURED (needs GitHub Secrets)

## Note for Future Sessions
Until ME.md and GOALS.md are populated with real owner data, the agent should:
1. Skip content creation (no meaningful content possible without pillars)
2. Update this doc if setup progresses
3. Verify credentials with `gh variable list` to check if setup occurred between sessions
4. Once setup is detected, begin normal content session flow
