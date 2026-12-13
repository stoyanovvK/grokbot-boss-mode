# 🧠 Architect · Claude Fable 5.2

**Runs in:** Claude Code (through T3 Code) · `/model fable` needs Claude Code 2.1.321 or later.

**Why this role:** Anthropic built Fable 5.2 for *"the most ambitious, open-ended technical work, like a software migration that runs for hours."* It has a 1M-token context and 128K max output. Anthropic also says: *"For most coding and knowledge work, start with Claude Opus 5.5 and move up when the task outgrows it."* So the Architect thinks and reviews, and the Builder types.

## Send it
- plans for anything bigger than one file: max 8 steps, each with its own check
- reviews of every diff before it reaches you
- tasks the Builder failed twice

## Don't send it
- one-line fixes, renames, formatting: that's the Builder
- "read all of this and summarize": that's the Reader

## Brief template
```
ROLE: Architect. Plan only, write no code. / Review only, fix nothing.
TASK: …
DONE WHEN: …
DON'T TOUCH: …
OUTPUT: max 8 numbered steps, each with a check · or · max 5 real bugs (file:line, why, fix)
```
