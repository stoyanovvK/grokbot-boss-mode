# 06 · Budget guard

> **Symptom:** one busy night, and three subscriptions plus your GrokBot week are gone.

## Where the usage goes

| Meter | What spends it | Where to see it |
|---|---|---|
| GrokBot weekly usage | every routine run and every Bot reply, including messages between Bots | GrokBot **Settings → Usage & billing** |
| ChatGPT / Codex limits | Astra threads. Persistent *"can use up your limits faster"* (T3 docs) | T3 Code (with a Codex CLI sign-in) or ChatGPT |
| Claude limits | Fable and Opus threads | Claude Code / your Claude plan |
| Google AI Pro / Ultra limits | Neon threads | T3 **Usage → Limits** (Antigravity with a Google sign-in) |

## The rules

- **Max 3 worker threads at once.** Max 1 deep run at a time.
- **Persistent only with your OK, per task.**
- **Cheapest worker first.** Builder before Architect, Architect before Deep runner.
- **Triggers, not timers.** Issue → PR runs on a GitHub event, not every 15 minutes.
- **A limit message is a stop sign.** The boss stops sending that provider work and reports the reset time.
- **A weekly line.** Every Sunday the boss counts threads per worker and routine runs, in 5 lines, so you can see where the week went.
- **Hard ceiling (your setting):** with GrokBot's on-demand usage off, GrokBot *"stops when weekly usage runs out and resumes when weekly usage resets"* (FAQ).

## How to use it

Send [`prompt.txt`](prompt.txt) to your boss Bot.
