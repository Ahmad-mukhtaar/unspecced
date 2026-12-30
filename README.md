<h1 align="center">Unspecced</h1>

<p align="center">
  <strong>See the choices your prompt left open.</strong><br>
  An agent skill that explains what your AI chose, why, and what you can change.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#examples">Examples</a> ·
  <a href="#try-it-in-chat">Try it in chat</a> ·
  <a href="SKILL.md">Read the skill</a> ·
  <a href="LICENSE">MIT</a>
</p>

**You asked for a Share button. Who decided a forwarded link should work?**

![A Share dialog with two annotated choices. D1 gives access to anyone with the link. D2 lets them view but not edit.](assets/share.svg)

With Unspecced, you can say **“Keep D2. Change D1. Only invited clients should get in.”** Your agent can revisit access, flag what happens to existing links and leave editing permissions alone.

## Install

```sh
npx skills add Ahmad-mukhtaar/unspecced
```

Choose your agent and installation scope in the [Skills CLI](https://github.com/vercel-labs/skills). Start a new session and try a prompt.

**Codex**

```text
$unspecced full Design a document sharing flow for clients who don’t have accounts.
```

**Claude Code**

```text
/unspecced review Look at the current diff. Which defaults changed, and who will notice?
```

<details>
<summary><strong>Manual install</strong> · Codex, Claude Code, Cursor, Gemini CLI and GitHub Copilot</summary>

Choose **Code → Download ZIP**, extract the archive and name the folder `unspecced`. Place it in one of the directories below. Make sure `SKILL.md` sits directly inside `unspecced/`. Check for an existing copy before replacing anything.

| Host | This project | All projects |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/), [Cursor](https://cursor.com/docs/context/skills) | `.agents/skills/` | `~/.agents/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.gemini/skills/` | `~/.gemini/skills/` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | `.github/skills/` | `~/.copilot/skills/` |

For a smaller manual install, copy just the runtime files from the extracted directory. This macOS/Linux example stops if the destination already exists.

```sh
dest="$HOME/.agents/skills/unspecced"
mkdir -p "$(dirname "$dest")" &&
  mkdir "$dest" &&
  cp -R SKILL.md LICENSE agents references "$dest/"
```

Restart the session and pick Unspecced. Discovery varies by client. To undo a manual install, remove only the `unspecced` folder you copied.

</details>

## Examples

These fictional conversations show how to question a default, challenge a claim and change a recommendation.

### What happens to the 600 links we already sent?

> **You** · Let clients review documents without creating an account.

**First proposal** · Send a view-only link. Anyone who receives it can open the document.

| Decision | Why pick it? | What do you give up? |
| --- | --- | --- |
| **D1 · Anyone with the link** | Clients can open the draft in one click. | A forwarded link works for the next person, too. |
| **D2 · View only** | The original stays untouched. | Clients have to send feedback elsewhere. Comment access would keep it next to the draft. |

> **You** · Keep D2. Change D1 to invited clients only. We’ve already sent out 600 links. Still no accounts.

**Revised proposal** · Keep the old URLs as entry points. Before showing a draft, send a one-time code to an invited address and ask the visitor to enter it. Clients have an extra step, but forwarding the URL alone won’t grant access.

- **D1 changed** · Each document needs an invitation list. The original proposal never needed one.
- **D3 added** · For drafts with no invite list, ask the owner to confirm recipients before reopening access. Leaving old links public would avoid interruptions but break the new rule.

**Before shipping, one question matters** — Do we know who received each link, or only who created it?

### The average improved. Both channels got slower.

> **You** · Our new routing system cut first-response time in half. Write a headline for the board.

| Support channel | Before | After |
| --- | ---: | ---: |
| Chat | 200 tickets × 2 min | 800 tickets × 3 min |
| Email | 800 tickets × 12 min | 200 tickets × 13 min |
| **Average across all tickets** | **10 min** | **5 min** |

**Suggested headline** · “Average wait fell from 10 minutes to 5 as more customers used chat. Both channels took a minute longer.”

> **You** · Why did you leave out the routing system?

The average really did halve. But apply the old mix of tickets to the new response times and you get **11 minutes**. The table shows that more tickets went through the faster channel. It can’t tell us whether the new system caused that shift.

<details>
<summary><strong>Engineering</strong> · The printer timed out. Is it safe to retry?</summary>

> **You** · Retry failed shipping-label prints three times. Staff are losing labels.

**Agent** · A timeout can mean the printer never got the job. It can also mean the label printed and the acknowledgment got lost. Three blind retries could leave four identical labels on the bench.

- **D1 · Retry confirmed failures.** Retry when the printer explicitly says it never accepted the job. Mark an ambiguous timeout as “Check printer” instead. That costs staff a manual check but avoids silently printing duplicates.
- **D2 · Keep the job ID.** If the printer supports status lookup, use the same ID to check what happened. Generating a fresh ID for every attempt makes it harder to reconcile the jobs.

> **You** · The printer has no job history. Does that change D1?

**Agent** · Keep D1. Drop the lookup part of D2. The app can still record a job ID for staff, but its log can’t prove a physical label came out. Offer a deliberate **Reprint** action after the operator checks the tray.

</details>

<details>
<summary><strong>Everyday decisions</strong> · The cheapest venue could put the event over budget</summary>

> **You** · We expect 120 people at a zine fair. One hall charges £600. The other charges £4 per visitor. Which would you book?

**Agent** · At 120 visitors, I’d take the per-person hall. It costs £480, saving £120. The two prices meet at 150 visitors.

> **You** · Admission is free. We have £700 for the venue, can’t turn people away, and last year 190 showed up.

**Agent** · Book the £600 hall if it can fit the crowd. At 190 visitors the other hall costs £760. My first answer optimised for expected cost. Your hard limit makes the cost of a busy day more important. I’d reconsider if the second hall offered a £700 cap.

</details>

<details>
<summary><strong>Writing</strong> · A friendlier cancellation policy that quietly changes the deal</summary>

> **You** · Make this warmer. “Refund requests received at least 48 hours before the workshop will be reviewed.”

**Draft** · “If your plans change, please make sure we receive your refund request at least 48 hours before the workshop. We’ll review it.”

- **D1 · Keep “review”.** “We’ll refund you” sounds warmer but turns a promise to consider the request into a promise to pay.
- **D2 · Keep the exact cutoff.** “Two days before” could sound like any time on Wednesday for a Friday morning event.

> **You** · What did you leave out?

**Agent** · I left out what happens inside the 48-hour window. The policy doesn’t say whether late requests are refused or handled as exceptions.

</details>

## Choose the detail

| Mode | Try saying |
| --- | --- |
| **Auto** · default | “Explain the choices I might want to change.” |
| **Brief** | “Give me the deciding factor and what would flip your answer.” |
| **Full** | “Include the small choices, what you left out and the alternatives.” |
| **Review** | “Inspect this without editing it. Separate what you can see from what you’re inferring.” |

Ask **“Why D2?”**, **“Challenge D1”** or **“Reverse D3 and check what depends on it.”** IDs stay useful while the conversation is in context. A request for JSON only still gets JSON only.

## Try it in chat

No skill support? Copy this shorter version into a chat, then add your task.

```text
Give me the result first. Track the choices I left open.
Explain the ones I might want to change, why you picked them
and what the alternatives would cost or improve.
Flag assumptions that could change the answer.
Label multiple decisions D1, D2, etc. Keep those IDs on follow-ups.
When reviewing existing work, separate evidence from guesses.
Skip extra commentary for simple questions and exact-output requests.
```

## How to check it

Try the same prompt with and without the skill. Can you spot an assumption you’d change? Can you change it without explaining the entire task again?

[50 evaluation prompts and five development trials](evals/README.md) · [More examples](references/examples.md) · [Contribute a case](CONTRIBUTING.md)

Unspecced is a Markdown [Agent Skill](https://agentskills.io/specification). It has no runtime dependencies, tracking code or separate decision database. Your host’s data settings still apply. Check explanations against the actual work, especially when reviewing someone else’s decisions.

---

Inspired by [Thariq’s post on X](https://x.com/trq212/status/2136923689232855137) about the design choices a prompt leaves open. Released under the [MIT license](LICENSE).
