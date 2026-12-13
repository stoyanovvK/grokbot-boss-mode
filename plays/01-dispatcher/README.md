# 01 · Dispatcher

> **Symptom:** every new model launch, you switch apps, re-explain your project, and forget which model was good at what.

## The fix

GrokBot becomes the one place you ask. It writes a brief, picks the worker, launches a T3 Code thread, checks the result and reports in 5 lines. You stop thinking about models.

| Task looks like | Worker | Why |
|---|---|---|
| a normal fix, feature, test | **Builder** · Opus 5.5 | Anthropic's recommended starting point for most coding |
| a plan, a review, a task the Builder failed twice | **Architect** · Fable 5.2 | Anthropic: for work that outgrows Opus |
| "read all of this and explain", a second opinion | **Reader** · Gemini 4 Neon | 1M context, the lowest API price of the three |
| one huge self-checkable job, hours of work | **Deep runner** · Astra Persistent | OpenAI: built for long unsupervised runs. Needs your OK each time |

This table follows each vendor's own positioning, not a benchmark. Change it in `/workspace/boss-mode/TEAM.md` if your experience differs.

## How to use it

The [installer](../../GROKBOT.md) sets this up. By hand: send [`prompt.txt`](prompt.txt) to your main Bot after the T3 Code connector works.

## How to check it worked

Send `brief add a dark mode toggle`. You should get a brief and a worker choice back, and nothing launched. Then send `do add a dark mode toggle`.
