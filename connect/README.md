# Connect GrokBot to T3 Code

GrokBot is the boss. T3 Code is the office where the workers sit: it runs Codex, Claude Code and Antigravity on a machine you control, and it opens an MCP server that outside agents can drive. GrokBot connects to that server like any other app.

```
GrokBot (cloud) ──MCP over https──► T3 Connect ──► T3 Code on your machine ──► Codex · Claude Code · Antigravity
```

## 1 · Install T3 Code on a machine that stays on

Install it from [t3.codes](https://t3.codes) or GitHub ([pingdotgg/t3code](https://github.com/pingdotgg/t3code)) on a Mac, a Linux box, Windows or a VPS. For work while you're away, run the background service (`t3 up`). Per T3's docs, on macOS you *"keep the Mac logged in and awake for unattended access."*

## 2 · Sign in to the workers you have

**Settings → Providers** in T3 Code. Sign-in always happens on that machine.

| Worker | Provider | Notes from the docs |
|---|---|---|
| GPT-6.3 Astra | **Codex** | sign in with your ChatGPT account. *Persistent* shows under **Reasoning** only for models and accounts that offer it |
| Fable 5.2 · Opus 5.5 | **Claude Code** | Claude subscription or Anthropic Console. Anthropic: `/model fable` needs Claude Code 2.1.321 or later |
| Gemini 4 Neon | **Antigravity** | sign in with Google. Models come from your Antigravity account; Neon is for paid Google AI Pro and Ultra subscribers |

You don't need all three. One is enough to start.

## 3 · Turn on T3 Connect

**Settings → Sharing & access → T3 Connect**, or run `t3 up --connect`. GrokBot runs in the cloud, so it needs T3 Connect, and OAuth only works over `https://` (T3 docs). Free accounts can link up to 3 host machines.

Recommended: turn on **Require approval for new devices** in the same screen.

## 4 · Copy the MCP URL

Press `Cmd/Ctrl+K` and choose **Use T3 Code in another app (MCP)**. If GrokBot is in the list, follow its prompts. If it isn't, copy **MCP URL** from **Settings → Sharing & access**. It looks like `https://<your-environment>/mcp`.

## 5 · Add it to GrokBot

Send your main Bot:

```text
Add this MCP server as a custom connector called "T3 Code": https://<your-environment>/mcp
It uses OAuth. Show me the Connect card.
```

Or do it yourself: **Connect apps → Add a custom connector → Remote HTTPS**, paste the URL, leave the OAuth fields empty (GrokBot supports Dynamic Client Registration) and **Add plugin**.

## 6 · Approve, with the right access level

T3 shows a sign-in page. Approve it, and pick an access level:

| Level | What GrokBot can do | Boss Mode |
|---|---|---|
| Read only | see projects, threads, providers, models | enough for the installer's first check |
| **Supervised** | also launch, message and stop threads | ✅ use this |
| Full access | also approval-skipping modes and workflow runs | ❌ not needed |

Sign-ins last 30 days. Revoke them anytime in **Settings → Sharing & access**.

## Check it worked

Ask your GrokBot: *"Using T3 Code, list my projects and the providers and models you can see. Don't launch anything."* You should get a list back.

## If it doesn't connect

- **GrokBot can't reach the URL**: T3 Connect is off, or you copied a `localhost` / LAN address. Use the T3 Connect address.
- **Sign-in never finishes**: open the Connect card again in GrokBot and finish within about 10 minutes.
- **The host went to sleep**: T3 Code must be running. Check the background service with `t3 status`.
- **Your team blocks custom connectors**: a GrokBot team admin's MCP policy can block the server. Ask your admin.
