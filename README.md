<p align="center">
  <img src="assets/banner.png" alt="GrokBot Boss Mode: stop picking a model. Make GrokBot the boss." width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/workers-Astra%206.3%20·%20Fable%205.2%20·%20Opus%205.5%20·%20Gemini%204%20Neon-ef4f86?style=flat-square" alt="Workers">
  <img src="https://img.shields.io/badge/plays-6-8b5cf6?style=flat-square" alt="6 plays">
  <img src="https://img.shields.io/badge/code-0%20lines-4f7cff?style=flat-square" alt="0 code">
  <img src="https://img.shields.io/badge/license-MIT-ff9a5a?style=flat-square" alt="MIT">
  <a href="https://x.com/vartekxx"><img src="https://img.shields.io/badge/follow-%40vartekxx-1d9bf0?style=flat-square&logo=x&logoColor=white&labelColor=444444" alt="Follow @vartekxx on X"></a>
</p>

# GrokBot Boss Mode

**Stop picking a model. Make GrokBot the boss.**

Three frontier models shipped in five weeks:

- **Claude Fable 5.2** (Nov 9)
- **Gemini 4 Neon** (Nov 18)
- **GPT-6.3 Astra** (Dec 11)

Every launch brings the same question: *which one do I switch to?*

Wrong question. Each one is best at something different, and GrokBot is good at what none of them do: it wakes up on a schedule, watches your GitHub, remembers the project, uses your apps and waits for your OK.

GrokBot has no model picker. So this repo makes it **hire them all**, through [T3 Code](https://github.com/pingdotgg/t3code), on your own subscriptions:

| Worker | Runs in | Job in Boss Mode |
|---|---|---|
| 🧠 **Fable 5.2** | Claude Code | the architect: plans the hard stuff, reviews every PR |
| 🔨 **Opus 5.5** | Claude Code | the builder: everyday code, tests, fixes |
| ♾️ **GPT-6.3 Astra** | Codex, **Persistent** | the deep runner: one hard task, hours of autonomous work |
| 🔭 **Gemini 4 Neon** | Google Antigravity | the reader: the whole repo, docs and charts in a 1M-token context, plus a second opinion |
| ☁️ **GrokBot** | its cloud computer | **the boss**: assigns, waits, checks, reports. Never writes code |

- 🔌 **1 connection**: T3 Code's MCP server, added to GrokBot as a custom connector
- 🎬 **6 plays**: dispatcher, issue → PR, deep run, model council, second opinion, budget guard
- 🤖 **1 installer file** ([`GROKBOT.md`](GROKBOT.md)): it checks which models you actually have and sets up the team around them
- ✋ **You merge**: workers open draft PRs at most, never merge, never push to main
- 📚 **Every mechanic checked** against the official docs ([SOURCES.md](SOURCES.md))

No code, and no API keys pasted anywhere. Free, apart from the subscriptions you already pay for.

---

## 🧭 Pick your path

| You want | Start with |
|---|---|
| The whole team, set up for you | 👉 [`GROKBOT.md`](GROKBOT.md) |
| To connect GrokBot and T3 Code first | [connect/](connect/) |
| GrokBot to choose the right model for each task | [01 · Dispatcher](plays/01-dispatcher/) |
| GitHub issues to turn into PRs while you sleep | [02 · Issue → PR](plays/02-issue-to-pr/) |
| Astra's Persistent mode on a hard task, with a boss watching | [03 · Deep run](plays/03-deep-run/) |
| Three models to answer one hard question and show where they disagree | [04 · Model council](plays/04-model-council/) |
| A whole-repo check before you merge | [05 · Second opinion](plays/05-second-opinion/) |
| Not to burn three subscriptions in one night | [06 · Budget guard](plays/06-budget-guard/) |

---

## ✅ What you need

| | Required? | Notes |
|---|---|---|
| **GrokBot** | yes | any plan that includes it |
| **T3 Code** on a computer or server that stays on | yes | free. Per T3's docs, *"the host must stay awake and running"* |
| **T3 Connect** | yes, for GrokBot | free for up to 3 host machines. It gives GrokBot an `https://` address to reach |
| **At least one worker** | yes | **Codex** (ChatGPT plan) for Astra · **Claude Code** for Fable 5.2 and Opus 5.5 · **Antigravity** (Google AI Pro or Ultra) for Gemini 4 Neon |

Start with one worker. The installer only assigns roles to models it can actually see in your T3 Code.

---

## 🚀 Install

**Step 1 · connect** (10 minutes, once): follow [connect/README.md](connect/README.md). In short: install T3 Code, sign in to your providers, turn on T3 Connect, copy the MCP URL, ask GrokBot to add it, approve the sign-in.

**Step 2 · hire the team.** Send your GrokBot:

```text
Read GROKBOT.md in github.com/stoyanovvK/grokbot-boss-mode and set up Boss Mode for my repo [owner/repo].
```

Or paste [`GROKBOT.md`](GROKBOT.md) into the chat. Your GrokBot will:

1. **Check the connection** and list the providers and models your T3 Code really has. Read-only, nothing gets launched.
2. **Propose a staff table**: each role, the model it found for it, and a fallback if one is missing.
3. **Wait** for `go`.
4. **Save the team** to `/workspace/boss-mode/TEAM.md` and remember the dispatcher rules.
5. **Run one safe first task**: a worker reads your repo and writes a 10-line architecture summary.
6. **Offer the plays** one by one, each with what it costs you.

---

## 🧑‍💼 How a task flows

```
 GitHub issue assigned ─► GrokBot (boss) ─► brief: TASK · DONE WHEN · DON'T TOUCH · TEST
                                  │
             ┌────────────────────┼─────────────────────┬──────────────────────┐
             ▼                    ▼                     ▼                      ▼
       Fable 5.2 plan       Opus 5.5 build       Astra Persistent      Gemini 4 Neon reads
        (max 8 steps)     (worktree + tests)    (only if it's huge)     repo + diff
             └──────────────► Fable 5.2 review ◄───────────────────────────────┘
                                  │ real bugs only
                                  ▼
                       draft PR ─► GrokBot: 5-line summary ─► YOU merge
```

GrokBot talks to T3 Code through its MCP tools: `t3_thread_launch` starts a worker thread, `t3_thread_configure` picks the provider and model, and `t3_thread_wait` / `t3_thread_read` follow the result. Each worker runs on **your machine** in its own thread and worktree, on **your subscription**.

---

## ⚖️ GrokBot vs Astra 6.3 vs Fable 5.2 vs Gemini 4 Neon, honestly

GrokBot didn't beat any of them on a benchmark. Every vendor publishes its own benchmarks, and this repo uses none of them to rank anything. They aren't even the same kind of thing: three are models, and GrokBot is an agent platform that can't pick a model at all. That's exactly why it makes a good boss.

| | **GPT-6.3 Astra** | **Claude Fable 5.2** | **Gemini 4 Neon** | **GrokBot** |
|---|---|---|---|---|
| **What it is** | OpenAI model | Anthropic model | Google model | agent platform (SpaceXSI), no model picker |
| **Released** | Dec 11, 2026 | Nov 9, 2026 | Nov 18, 2026 | ships updates often ([changelog](https://grok.com/product/bot/changelog)) |
| **Vendor says it's for** | long unsupervised work: Persistent mode runs *"for hours, sometimes for more than a day"* | *"the most ambitious, open-ended technical work, like a software migration that runs for hours"* | *"long-running agent workflows"*, and orchestrating parallel Hydrogen subagents in Antigravity | Bots with a job: routines, triggers, apps and memory on a persistent cloud computer |
| **Context** | 1,050,000 tokens | 1M tokens, 128K output | 1M tokens | n/a (picks models itself) |
| **API price / 1M tokens** | $8 in · $40 out | $8 in · $40 out | $3 in · $15 out | n/a: weekly usage pool on your plan |
| **Who starts the work in Boss Mode** | GrokBot sends the brief | GrokBot sends the brief | GrokBot sends the brief | itself: on a schedule or an event (GitHub, Slack, email, webhook) |
| **Role in Boss Mode** | the deep runner | the architect + reviewer | the reader + second opinion | the boss |

Through T3 Code you use your **subscriptions**, not API prices: each worker draws on your ChatGPT, Claude or Google plan limits.

### 🏆 Where each one wins

- **Astra 6.3**: one hard, self-checkable task you can leave alone for hours.
- **Fable 5.2**: the hardest open-ended technical work. Anthropic itself says to start most coding with **Opus 5.5** and move up to Fable *"when the task outgrows it"*, and the dispatcher follows that rule.
- **Gemini 4 Neon**: reading a lot at once (a big codebase, PDFs, charts) for a third of the API price of the other two.
- **GrokBot**: everything around the model: it starts the work, holds the context across days, uses your apps, and stops for your OK.

---

## ❓ FAQ

**Did GrokBot really "kill" Astra, Fable and Gemini?**
That's my hot take on X. Here's the honest version: they now work *for* it. You stop switching apps every launch, and GrokBot hands each task to whichever model fits.

**Does GrokBot run these models itself?**
No. GrokBot has no model picker (official FAQ). The models run inside Codex, Claude Code and Antigravity on the machine where T3 Code runs. GrokBot only sends briefs and reads results through T3 Code's MCP tools.

**Is it allowed to use my subscriptions this way?**
T3 Code's FAQ says it *"stays within the TOS of Claude Code, Codex, Google Antigravity, Grok Build, and official ACP bindings"* and *"does not resell tokens."* Your plan's limits still apply.

**What does it cost?**
- T3 Code and T3 Connect: free (up to 3 host machines).
- Workers: they draw on the plans you already have. T3's docs say Persistent *"can use up your limits faster"*, so Boss Mode uses it only with your OK per task.
- GrokBot: every Bot reply counts toward your weekly usage, including routine runs.

[06 · Budget guard](plays/06-budget-guard/) sets caps for all of it.

**My computer sleeps at night.**
Then the workers sleep too. T3's docs: keep the Mac logged in and awake, or run T3 Code on an always-on machine or a VPS. GrokBot's routines still fire and report that the host is unreachable.

**Is it safe?**
- Grant T3 **Supervised** access to GrokBot, not Full access.
- Workers run in their own worktrees.
- Pushing with git hooks below Full access asks you every time.
- GrokBot keeps OAuth tokens on its connector backend, *"never exposed to the Bot's computer"*.
- T3 sign-ins last 30 days and can be revoked in **Settings → Sharing & access**.
- One honest caveat: apps in GrokBot are account-wide, so every Bot on your account can see the T3 tools. Tell your other Bots not to use them. On Enterprise, admins can limit a connector to specific tools.

**Is this official?**
No. It's a free community repo by [@vartekxx](https://x.com/vartekxx), not affiliated with SpaceXSI, xAI, OpenAI, Anthropic, Google or T3 Tools. Docs checked on Dec 13, 2026. If something is out of date, open an issue.

---

## 📁 What's inside

```
grokbot-boss-mode/
├── GROKBOT.md                 ← the installer your GrokBot follows
├── CHEATSHEET.md              ← roles, routing and rules on one page
├── SOURCES.md                 ← every claim and where it comes from
├── connect/README.md          ← GrokBot ↔ T3 Code in 6 steps
├── roles/                     ← one card per worker: what to send it, what not to
│   ├── fable-architect.md
│   ├── opus-builder.md
│   ├── astra-deep-runner.md
│   └── gemini-reader.md
└── plays/
    ├── 01-dispatcher/         README.md + prompt.txt
    ├── 02-issue-to-pr/
    ├── 03-deep-run/
    ├── 04-model-council/
    ├── 05-second-opinion/
    └── 06-budget-guard/
```

Pairs well with [grokbot-forever-mode](https://github.com/stoyanovvK/grokbot-forever-mode): the boss keeps a checkpoint and a done test for jobs that take days.

---

<p align="center">
  MIT licensed · made by <a href="https://x.com/vartekxx">@vartekxx</a> · ⭐ star it before the next model launch
</p>
