# 🔨 Builder · Claude Opus 5.5

**Runs in:** Claude Code (through T3 Code).

**Why this role:** Anthropic recommends Opus 5.5 as the starting point for most everyday coding and knowledge work, and Fable 5.2 only when the task outgrows it. That makes it the default worker.

## Send it
- one step of the Architect's plan at a time, in its own worktree
- bug fixes with a failing test to make pass
- tests, small features, refactors with a clear done test

## Don't send it
- the same failing check a third time: escalate to the Architect

## Brief template
```
ROLE: Builder. Work only in this worktree.
TASK: step N of the plan: …
DONE WHEN: [test command] passes · …
DON'T TOUCH: …
OUTPUT: what changed (files), test result, open questions. Open a draft PR only if asked. Never merge, never push to the default branch.
```
