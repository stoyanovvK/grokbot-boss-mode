# 04 · Model council

> **Symptom:** a big decision (architecture, a library, a risky migration), and one model's answer doesn't feel like enough.

## The fix

`council <question>` sends the same question to **three different workers**, read-only, in parallel. GrokBot then gives you one page:

```
COUNCIL · "Postgres or SQLite for the sync server?"
AGREE      all 3: SQLite is fine below ~1 writer; WAL mode; back up the file
DISAGREE   Fable: Postgres now (multi-region later) · Neon + Astra: SQLite, migrate when needed
EVIDENCE   Neon: src/sync/db.ts:40 already assumes one writer
VERDICT    SQLite now, with a migration note in ARCHITECTURE.md
CONFIDENCE medium: the split is about future scale, not about today
```
*(example, illustrative)*

GrokBot says which model said what, never averages away a disagreement, and labels its own verdict as its own.

## Why it's cheap enough

Three short read-only threads (T3's **Plan** mode or a "read only, change nothing" brief), no code, no worktree changes. Astra runs at normal reasoning here, not Persistent.

## How to use it

Send [`prompt.txt`](prompt.txt) to your boss Bot once, then `council <question>` whenever you need it.
