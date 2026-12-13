# 05 · Second opinion

> **Symptom:** the diff looks fine. Then something in a file nobody opened breaks.

## The fix

Before you merge, the **Reader** (Gemini 4 Neon) reads the **whole repo plus the diff** and looks for what a diff review misses: callers elsewhere that break, duplicated logic, missing tests, config that should change too. Max 5 findings, each with `file:line`, real problems only.

Why Neon for this: Google gives it a 1M-token context window, and a customer quoted in Google's launch post says it *"does well on exploring large code bases."* It's also a different vendor from the Architect, so it doesn't share the same blind spots by default.

## Two ways to run it

- **On demand:** `second opinion <PR link>`.
- **Automatic:** a GrokBot routine on the GitHub trigger *"a pull request is opened"* in one repo. GitHub triggers can be narrowed by repository or selected users.

## How to use it

Send [`prompt.txt`](prompt.txt) to your boss Bot.
