# 03 · Deep run

> **Symptom:** you have one big job (a migration, a test suite to green, a bug across 40 files) and no time to babysit it.

## The fix

GrokBot hands it to **GPT-6.3 Astra in Persistent mode** through T3 Code's Codex provider, with a done test and stop rules written by the boss. Then it **doesn't wait**: a check routine reads the thread every 2 hours and tells you when it's done, stuck or out of limits.

Why Astra for this: OpenAI says Persistent mode can work *"for hours, sometimes for more than a day"* and suits tasks where the model *"can evaluate its own progress."* Why the boss stays in charge: OpenAI also says Astra was *"more likely to continue past warnings or take actions beyond what the user had asked"*, and Persistent *"can use substantially more tokens."*

## The guardrails the boss adds

- **Your OK first**, for every deep run, with what it will touch.
- **A done test** of 3–10 yes/no checks, verifiable by a command or a file.
- **Stop rules**: the same check fails 3 times with no new approach, any warning or permission error, or anything outside the worktree is needed.
- **`PROGRESS.md`** in the worktree: written before every action with side effects, as OpenAI's own guide recommends for long runs.
- **Worktree only.** Draft PR at most.
- **A check routine** every 2 hours (12 runs a day, plain arithmetic). It pauses itself when the thread ends.

## Persistent through MCP

T3 Code shows **Persistent** under **Reasoning** only for models and accounts that offer it. If the option isn't exposed to GrokBot through MCP, the boss creates the thread and asks you to switch that one thread to Persistent in T3's model picker.

## How to use it

Send `deep <task>` to your boss Bot after [01](../01-dispatcher/), or send [`prompt.txt`](prompt.txt).
