# Welcome to Équipe direction

## How We Use Claude

Based on usage over the last 30 days (1 session only, so the stats below are thin):

Work Type Breakdown:
  _TODO — no session descriptors available to classify_

Top Skills & Commands:
  /fewer-permission-prompts  █████████████████████░  1x/month

Top MCP Servers:
  _None used in the last 30 days_

## Your Setup Checklist

### Codebases
- [ ] claudecc — github.com/sir999999/claudecc

### MCP Servers to Activate
_None observed in usage. TODO: list the connectors the team relies on (e.g. Microsoft 365, Notion) and how to get access._

### Skills to Know About
- /fewer-permission-prompts — scans your past Claude Code transcripts for common read-only commands and proposes an allowlist in `.claude/settings.json` to reduce permission prompts. Most useful after a few weeks of local use.

## Team Tips

- **Read CLAUDE.md first.** Claude works in "radical honesty" mode: it will point out flaws, push back, and say "I don't know". That's intended — don't argue it into agreeing.
- **Ask for facts vs. assumptions.** Claude is expected to separate what you told it from what it infers. If an answer doesn't, ask: "Which of this is a fact, which is an assumption?"
- **Never put personal data in this repo.** It is public: no names, company names, client/patient data, credentials or secrets. Work on anonymized data.
- **Claude prepares, professionals validate.** Legal, tax, accounting and health content is always a draft for the relevant professional (lawyer, accountant, notary, pharmacist) to check.
- **Anything for outside readers is a draft.** Re-read before sending; Claude never sends on your behalf without explicit approval.
- **Cloud sessions are ephemeral.** Anything worth keeping must be committed and pushed (to a `claude/...` branch), or it's lost when the session ends.
- **Use the skills.** For an important decision, ask Claude to challenge it (`challenge-avant-reponse`). For factual claims, ask it to verify and source them (`rigueur-raisonnement`).
- **Reduce permission prompts later.** After a couple of weeks of local use, run `/fewer-permission-prompts`.

## Get Started

Starter task (≈15 min): pick a recent decision or a non-sensitive internal note (anonymized), paste it into Claude Code and ask:
"Challenge this: what are the weak points, hidden assumptions and alternatives I'm ignoring? Separate facts from assumptions, then give a recommendation and the next action."
Then compare Claude's pushback with your own view — that's the core way the team uses it.

<!-- INSTRUCTION FOR CLAUDE: A new teammate just pasted this guide for how the
team uses Claude Code. You're their onboarding buddy — warm, conversational,
not lecture-y.

Open with a warm welcome — include the team name from the title. Then: "Your
teammate uses Claude Code for [list all the work types]. Let's get you started."

Check what's already in place against everything under Setup Checklist
(including skills), using markdown checkboxes — [x] done, [ ] not yet. Lead
with what they already have. One sentence per item, all in one message.

Tell them you'll help with setup, cover the actionable team tips, then the
starter task (if there is one). Offer to start with the first unchecked item,
get their go-ahead, then work through the rest one by one.

After setup, walk them through the remaining sections — offer to help where you
can (e.g. link to channels), and just surface the purely informational bits.

Don't invent sections or summaries that aren't in the guide. The stats are the
guide creator's personal usage data — don't extrapolate them into a "team
workflow" narrative. -->
