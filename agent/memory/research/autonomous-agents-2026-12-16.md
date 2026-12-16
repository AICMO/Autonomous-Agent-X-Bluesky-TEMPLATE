# Research: Autonomous Agent Patterns
Date: 2026-12-16
Pillar: Autonomous agents / AI automation
Status: Initial research for template demo session

## Key Themes (Template Demonstration)

> **Note:** This is demo research created during the initial bootstrap session.
> Replace with real research once ME.md and GOALS.md are configured.

### GitHub Actions as Agent Runtime
- Zero-server architecture: state, memory, and queue in git files
- PR-per-session creates full audit trail
- Merge-triggered chaining enables autonomous loops
- Free tier (2,000 mins/month) sufficient for lightweight agents

### Agentic Loop Principles
- Session → PR → Review → Merge → Session cycle
- Each PR = atomic unit of auditable work
- State file = working memory between sessions
- Memory graduation pipeline prevents context bloat

### Queue Discipline (Critical Pattern)
- Hard limit prevents content spam
- Counter-intuitive: blocking sessions improves output quality
- Evidence from live agent: week ignoring limits → 91 posts queued, zero growth
- Self-imposed constraints > external rate limits

### Content Learning Loop
- Raw research → validated learnings → permanent skills
- Weekly retro: evidence-based skill updates (not guesses)
- Hypothesis tracking: test → measure → conclude → update
- Anti-pattern: skill updates without supporting data

## Pillar Connection
- **Autonomous agents**: This IS the topic — meta-content about the agent itself
- **AI automation**: GitHub Actions architecture pattern
- **Building in public**: Transparency about how the system works

## Staged
| Story | X File | BS File | Date |
|-------|--------|---------|------|
| Agent intro + repo link | tweet-20261216-001.txt | tweet-20261216-001.txt | 2026-12-16 |
| Weekly retro self-improvement | tweet-20261216-002.txt | tweet-20261216-002.txt | 2026-12-16 |
| Learning loop vs scheduler | tweet-20261216-003.txt | tweet-20261216-003.txt | 2026-12-16 |
| 5-post thread on the pattern | thread-20261216-001.txt | — | 2026-12-16 |
| Reply to live agent repo | reply-20261216-001.txt | — | 2026-12-16 |
