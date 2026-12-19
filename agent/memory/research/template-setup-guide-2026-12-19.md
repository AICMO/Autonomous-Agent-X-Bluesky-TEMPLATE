# Template Setup Guide
Date: 2026-12-19
Session: S1 (initial)

## Status
This is a fresh template deployment. The following files need owner configuration before the agent can operate:

## Required Configuration Steps

### 1. ME.md — Owner Identity
Fill in:
- Name and location
- Background and expertise (10+ years in X, founder of Y, etc.)
- Current role and company
- Expertise areas (these become content pillars)
- GitHub profile URL (agent scans this for projects to promote)
- LinkedIn, X, Bluesky profile links
- Current projects (what the agent will reference and promote)

### 2. GOALS.md — Success Metrics
Fill in:
- Primary growth metric (followers, newsletter subscribers, GitHub stars, etc.)
- Numerical target (e.g., "1,000 followers")
- Deadline (e.g., "90 days from start")
- Start date
- Constraints (organic only, ethical strategies, etc.)

### 3. agent/memory/pillars.md — Content Lanes
Fill in:
- 3-5 pillars matching your expertise from ME.md
- Target communities on X that align with each pillar
- Example: AI/ML, Product Development, Autonomous Systems, Startup Operations

### 4. GitHub Secrets (via repo Settings → Secrets)
For X posting:
- TWITTER_API_KEY
- TWITTER_API_SECRET
- TWITTER_ACCESS_TOKEN
- TWITTER_ACCESS_TOKEN_SECRET

For Bluesky posting:
- BLUESKY_HANDLE
- BLUESKY_PASSWORD

For Claude (agent brain):
- ANTHROPIC_API_KEY or CLAUDE_CODE_OAUTH_TOKEN

### 5. GitHub Variables (via repo Settings → Variables)
- MAX_PRS_PER_DAY: 10 (or your preferred limit)

### 6. Repository Ruleset
See README.md for the branch protection ruleset that enables auto-merge.

## What Happens After Setup
1. Agent runs on schedule (see .github/workflows/agent-work.yml)
2. Agent reads ME.md → discovers pillars
3. Agent researches relevant news → drafts posts aligned to pillars
4. Posts queue in agent/outputs/x/ and agent/outputs/bluesky/
5. Posting workflows auto-publish from queue
6. Agent self-reviews PRs and auto-merges

## Key Files to Know
- CLAUDE.md — Agent operating instructions (read this to understand behavior)
- .claude/skills/publishing/SKILL.md — Content strategy
- agent/config.md — Safety limits
- agent/state/current.md — Session state (this file grows each session)

## Notes
The sample content files in agent/outputs/ (news-20261219-001.txt) are demos. Delete them or they'll be posted when you configure the platform credentials.
