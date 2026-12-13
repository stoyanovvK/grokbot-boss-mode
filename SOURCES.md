# Sources

Checked on **Dec 13, 2026** (OpenAI pages on Dec 12, 2026). Everything ships fast. If a page changed, open an issue.

## T3 Code (github.com/pingdotgg/t3code, `docs/user/`)

| Claim | Source |
|---|---|
| T3 Code drives Claude Code, Codex, Grok Build, Google Antigravity and other harnesses; bring your own subscription; doesn't resell tokens | [docs/user/README.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/README.md) |
| Outside agents connect over MCP at `https://<environment-address>/mcp`; **Use T3 Code in another app (MCP)** in the command palette; cloud assistants need T3 Connect; OAuth needs `https://` or `localhost` | [outside-agents.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md) |
| Access levels Read only, Supervised, Full access; sign-ins last 30 days; revoke in Settings → Sharing & access | outside-agents.md |
| Tools `t3_thread_launch`, `t3_thread_wait`, `t3_thread_read`, `t3_thread_configure` (provider and model per thread) | outside-agents.md |
| Codex: sign in with ChatGPT; **Persistent** under Reasoning, *"can use up your limits faster"*, shown *"only for models and accounts that offer it"* | [providers-codex.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-codex.md) |
| Claude: Claude subscription or Anthropic Console sign-in | [providers-claude.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-claude.md) |
| Antigravity: models and thinking levels come from your Antigravity account; Usage → Limits shows allowances with a Google sign-in | [providers-antigravity.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-antigravity.md) |
| Permission modes incl. Supervised, Auto, Full access; push with git hooks below Full access always asks; Plan mode | [permission-modes.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/permission-modes.md) |
| The host must stay awake and running; keep a Mac logged in and awake for unattended access | [remote-access.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md) · [background-service.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/background-service.md) |
| T3 Connect free for up to 3 host machines; stays within the TOS of Claude Code, Codex, Antigravity, Grok Build | [faq.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/faq.md) |

## GrokBot (docs.grok.com)

| Claim | Source |
|---|---|
| No model picker; GrokBot picks the model per task | [FAQ → Can I pick the model?](https://docs.grok.com/grok-bot/faq) |
| Custom connector: Remote HTTPS with Server URL, optional headers and OAuth Client ID; a Bot can add an MCP server by URL; apps are account-wide | [Use the computer and apps](https://docs.grok.com/grok-bot/computer-and-apps) |
| OAuth 2.1 + PKCE with pre-registered clients or Dynamic Client Registration; tokens stay on the connector backend, never on the Bot's computer | [MCP support](https://docs.grok.com/grok-bot/mcp) |
| GitHub triggers: PR opened/updated/merged/closed, review events, comments, an issue is assigned, CI passes or fails; narrow by repository or users; use apps connected to your Grok Build account | [Routine triggers](https://docs.grok.com/grok-bot/routine-triggers) |
| Each routine run spends usage; every Bot reply counts, including messages between Bots | [Skills and routines](https://docs.grok.com/grok-bot/skills-routines-and-automations) · [Message and collaborate](https://docs.grok.com/grok-bot/chat-and-collaboration) |
| Approvals from routines expire after about 30 minutes; with on-demand off GrokBot stops at the weekly limit and resumes at reset | FAQ |

## The workers

| Claim | Source |
|---|---|
| **Fable 5.2**: Nov 9, 2026; *"the most ambitious, open-ended technical work, like a software migration that runs for hours"*; *"For most coding and knowledge work, start with Claude Opus 5.5 and move up when the task outgrows it"*; `/model fable` in Claude Code 2.1.321+; 1M context, 128K output; $8 / $40 per 1M | [Claude changelog](https://claude.com/changelog/claude-fable-5-2-and-mythos-5-2) · [Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-2) |
| **Gemini 4 Neon**: Nov 18, 2026; $3 / $15 per 1M, 1M context; for paid Google AI Pro and Ultra subscribers in Antigravity; *"long-running agent workflows"*, orchestrator for parallel Hydrogen subagents; customer quote on exploring large code bases | [Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) |
| **GPT-6.3 Astra**: Dec 11, 2026; Persistent mode *"for hours, sometimes for more than a day"*; *"more likely to continue past warnings…"*; *"can use substantially more tokens"*; $8 / $0.40 cached / $40 per 1M; 1,050,000 context | [OpenAI announcement](https://openai.com/index/introducing-gpt-6-3-astra/) · [Codex what's new](https://developers.openai.com/codex/whats-new/gpt-63-astra) · [Model page](https://developers.openai.com/api/docs/models/gpt-6.3-astra) |
| Record operations in durable storage before side effects (long runs); best when the model can evaluate its own progress | [Persistent reasoning guide](https://developers.openai.com/api/docs/guides/persistent-reasoning) |

## Not from the docs

- **"GrokBot just killed Astra 6.3, Fable 5.2 and Gemini"** is the author's hot take on X. The repo claims no benchmark win. Nobody ran one.
- **The role table** (Architect, Builder, Deep runner, Reader) follows each vendor's own positioning. It's an opinionated default, not a measurement. Change it in `TEAM.md`.
- **Vendor benchmarks** (Terminal-Bench, FrontierCode, and others) are deliberately not used to rank anything.
- **Whether GrokBot shows up by name** in T3's "Use T3 Code in another app" list can change. The connect guide covers both cases.
- **Whether T3's MCP tools expose Persistent** for your account isn't documented. The deep-run play handles both cases.
- **Examples** marked *(example, illustrative)* are made up to show the format.
- **Prompts** are by @vartekxx, built from the T3 Code + Opus + Fable + Gemini setup and grokbot-forever-mode.
