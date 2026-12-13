# ♾️ Deep runner · GPT-6.3 Astra (Persistent)

**Runs in:** Codex (through T3 Code). Pick **Persistent** under **Reasoning**. T3 shows it *"only for models and accounts that offer it."*

**Why this role:** OpenAI's Persistent mode gives Astra *"more time to work on a single request than it would typically spend"*. It can work *"for hours, sometimes for more than a day"*, and is best for tasks where the model *"can evaluate its own progress."*

**The catch, in OpenAI's and T3's own words:** Persistent *"can use substantially more tokens"* and *"can use up your limits faster."* OpenAI also says Astra was *"more likely to continue past warnings or take actions beyond what the user had asked."* So the boss sends it work rarely, always with a done test and stop rules, and only after you say OK for that task.

## Send it
- one large, self-checkable task: a migration, a full test suite to green, a hard bug hunt across a big codebase
- something the Architect's plan says will take hours

## Don't send it
- anything without a yes/no done test
- anything that touches production, money, accounts or other people

## Brief template
```
ROLE: Deep runner. Work alone until DONE WHEN passes or a STOP rule fires.
TASK: …
DONE WHEN: 3-10 yes/no checks, each verifiable by a command or a file
STOP IF: the same check fails 3 times with no new approach · a warning, permission error or rate limit · anything outside this worktree is needed
LOG: before any action with side effects, write it to PROGRESS.md. Update PROGRESS.md after every step.
OUTPUT: final check results + what's left. Never merge, never push to the default branch.
```

If T3's MCP tools don't expose the Persistent option for your account, the boss will ask you to switch it in T3's model picker for that one thread.
