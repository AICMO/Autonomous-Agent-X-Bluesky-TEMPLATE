# Learning: Auto-Merge Configuration for Template Setup

**Date:** 2026-12-12
**Context:** Template repository setup diagnosis (Sessions 1-6, PRs #1304-#1308)

## Problem

Agent created 5 consecutive PRs that never merged. Each session created a new state file + PR, but PRs stacked up without merging.

## Root Cause

The `peter-evans/enable-pull-request-automerge` action (used in `agent-review.yml`) requires the repository's **"Allow auto-merge"** setting to be enabled in GitHub's repo general settings.

**Error message:**
```
GraphQL: Auto merge is not allowed for this repository (enablePullRequestAutoMerge)
```

This is a **repository-level setting**, not related to:
- Branch protection rulesets (which were configured correctly per README)
- Workflow permissions
- AGENT_PAT vs GITHUB_TOKEN

## Resolution

Owner must navigate to:
**Settings > General > Pull Requests section → check "Allow auto-merge"**

This is a one-time setup step. Once enabled, the agent-review workflow will successfully enable auto-merge on agent PRs.

## Secondary Issue: Template Not Configured

ME.md and GOALS.md contain only placeholders. Without these:
- Agent cannot derive content pillars
- Publishing skill's pillar filter blocks all content creation
- Agent can only create state files documenting the blocker

This is by design — the publishing skill correctly refuses to create off-pillar content.

## What the Agent Should Do (Template Sessions)

When detecting an unconfigured template:
1. Create state file with clear blocker documentation (done)
2. Diagnose auto-merge failure if PRs are stacking (this learning)
3. Do NOT create duplicate state files each session
4. Check if previous session's state file exists before creating another

**Key check at session start:**
```bash
# Check if state file already exists
ls agent/state/current.md && echo "EXISTS" || echo "MISSING"
```

If state file exists and blockers haven't changed → create NO PR. Skip the session.

## Impact

Sessions 1-6 each created a "blocker state" PR that couldn't merge. Each PR was correct but redundant. The right behavior after session 1 creates the state file is: if blockers unchanged and no new content possible → create NO PR.

This learning should be reflected in CLAUDE.md's escalation rules or Blocked Session Protocol.
