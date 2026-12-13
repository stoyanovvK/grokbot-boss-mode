# 02 · Issue → PR

> **Symptom:** issues pile up while you sleep.

## The fix

A GrokBot routine with a GitHub trigger. When an issue in your repo is assigned to you (or to a GitHub account you pick) and carries the label `boss`, GrokBot runs the full loop and you wake up to a draft PR.

```
issue assigned + label "boss"
  → GrokBot writes the brief (DONE WHEN from the issue)
  → Architect (Fable 5.2): plan, max 8 steps
  → Builder (Opus 5.5): build + tests, in a worktree
  → Architect: review, real bugs only → Builder fixes (max 2 rounds)
  → Reader (Gemini 4 Neon, optional): whole-repo second opinion
  → draft PR + a 5-line summary in GrokBot. You review and merge.
```

## Why a GitHub trigger, not a timer

GrokBot routines can start when *"an issue is assigned"*, narrowed by repository or selected users (Routine triggers docs). A trigger runs only when there's work, so no usage goes on empty checks. GitHub triggers use the GitHub app connected to your Grok Build account. If it isn't connected, GrokBot shows a card.

## Costs, honestly

- GrokBot: one routine run per issue, plus its messages.
- Workers: about 3 threads per issue (plan, build, review), on your own subscriptions.
- Approvals a routine asks for expire after about 30 minutes (GrokBot FAQ). So the routine never waits on one. It parks the question in its report.

## How to use it

Send [`prompt.txt`](prompt.txt) to your boss Bot, with the repo filled in.

## Undo

Pause or delete the routine in the Bot's **Details** tab. Draft PRs stay until you close them.
