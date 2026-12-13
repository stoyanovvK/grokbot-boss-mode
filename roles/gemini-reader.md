# 🔭 Reader · Gemini 4 Neon

**Runs in:** Google Antigravity (through T3 Code). Models come from your Antigravity account. Per Google, Neon is for paid Google AI Pro and Ultra subscribers in Antigravity.

**Why this role:** Google gives Neon a 1M-token context window and says it *"can synthesize across"* spreadsheets, PDFs, charts, audio and video *"in a single 1 million-token context window."* One customer quoted by Google says it *"does well on exploring large code bases."* Its API price ($3 in / $15 out per 1M) is also the lowest of the three.

## Send it
- "read the whole repo and tell me how X works"
- a second opinion on a diff: broken callers elsewhere, duplicates, missing tests
- a pile of PDFs, CSVs or screenshots → one structured summary

## Don't send it
- the same review the Architect just did, unless you want a council (play 04)

## Brief template
```
ROLE: Reader. Read only. Change nothing.
QUESTION: …
READ: the whole repo · these files · this diff
OUTPUT: max 10 lines. Every claim points to file:line. Say "not found" rather than guess.
```
