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

> **“Keep D1. Can we drop D2?”**

You asked for pagination. Your agent picked a cursor (**D1**) and put the event ID in it (**D2**). Unspecced gives those choices names so you can question one without reopening the whole design.

![Illustrated terminal demo. Removing the ID from the cursor skips event 41 when three events share a timestamp.](assets/demo.svg)

<p align="center"><em>20-second illustrated example</em> · <a href="#examples">Read the SQL and reproduce the bug</a></p>

## Install

```sh
npx skills add Ahmad-mukhtaar/unspecced
```

Choose your agent and installation scope in the [Skills CLI](https://github.com/vercel-labs/skills). Start a new session and try a prompt.

Prefer to inspect it first? Read [SKILL.md](SKILL.md) and its [worked examples](references/examples.md). The [v1.0.0 release](../../releases/tag/v1.0.0) includes a small ZIP for manual installation.

**Codex**

```text
$unspecced full Add cursor pagination to GET /events. Include a test for tied timestamps.
```

**Claude Code**

```text
/unspecced review Read the diff. Which API clients could break even if CI passes?
```

<details>
<summary><strong>Manual install</strong> · Codex, Claude Code, Cursor, Gemini CLI and GitHub Copilot</summary>

Extract `unspecced-1.0.0.zip` from the release. You can also use **Code → Download ZIP** and rename the extracted folder `unspecced`. Place it in one of the directories below. Make sure `SKILL.md` sits directly inside `unspecced/`. Check for an existing copy before replacing anything.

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

These six fictional exchanges show how to challenge a choice, change a requirement or review a diff.

### Backend · Page two skips an event

> **You** · Paginate `GET /events` for an infinite scroll feed. Newest first.

**Agent** · Return the last row’s `(created_at, id)` as the cursor. Fetch the next page with this query.

```sql
SELECT id, created_at
FROM events
WHERE (created_at, id) < (:last_time, :last_id)
ORDER BY created_at DESC, id DESC
LIMIT :page_size;
```

**Decisions**

- **D1 · Cursor pagination.** A new event at the top won’t push the last item from page one onto page two. Offsets make it easier to jump straight to page 50.
- **D2 · Break ties with the ID.** A timestamp alone makes the cursor smaller, but events can share a timestamp. This assumes a unique ID and a non-null creation time that never changes.

> **You** · Keep D1. Can we drop the ID from D2? We store milliseconds.

**Agent** · I’d keep it. Insert three events in the same millisecond `T`, with IDs `43`, `42` and `41`. Set the page size to two. Page one returns `[43, 42]`.

| Next-page filter | Page two | What happened? |
| --- | --- | --- |
| `created_at < T` | `[]` | Event 41 disappears. |
| `created_at <= T` | `[43, 42]` | Page one repeats. |
| `(created_at, id) < (T, 42)` | `[41]` | Every event appears once. |

If the database guarantees unique timestamps, we can revisit D2.

<details>
<summary><strong>Reproduce it</strong> · Paste into SQLite to compare both cursors</summary>

```sql
WITH events(id, created_at) AS (
  VALUES (43, 1000), (42, 1000), (41, 1000)
)
SELECT 'timestamp only' AS cursor_type, count(*) AS rows_left, max(id) AS next_id
FROM events WHERE created_at < 1000
UNION ALL
SELECT 'timestamp and ID', count(*), max(id)
FROM events WHERE (created_at, id) < (1000, 42);
```

The first filter returns zero matching events. The second keeps one, ID `41`.

</details>

### Frontend · A search result appears after the user clears the box

> **You** · Review this diff. Does it fix out-of-order responses?

```diff
+ let latest = 0
  async function search(query) {
    if (!query) return render([])
+   const request = ++latest
    const hits = await fetchHits(query)
-   render(hits)
+   if (request === latest) render(hits)
  }
```

**Agent** · It handles two nonempty searches. Clearing the box still leaves a race.

1. Type `rust`. Request 1 starts.
2. Clear the input. The early return empties the list and leaves `latest` at 1.
3. Request 1 resolves. The check passes and the cleared list fills with stale suggestions.

**Suggested fix** · Move `const request = ++latest` above the early return. Test it by holding the first promise open, clearing the input, then resolving the promise. The final render should still be `[]`.

> **You** · Why didn’t the author just cancel the request?

**Agent** · I can’t tell from the diff. Does `fetchHits` support cancellation? If so, cancelling could save work. The counter alone lets us control which result reaches the UI.

<details>
<summary><strong>Distributed systems</strong> · Two webhook deliveries, one credit</summary>

> **You** · A provider retries webhooks if we take too long to respond. How do we keep a customer from getting credited twice?

**Agent** · If the credit lives in our database, record the provider’s stable event ID and apply the credit in one transaction. Enforce uniqueness on `(provider, event_id)`. Only the transaction that inserts the event gets to credit the account. Acknowledge after commit.

**Decisions**

- **D1 · Claim the event with a unique insert.** Two workers can both pass a separate “have we seen this?” check before either writes.
- **D2 · Commit both writes together.** Recording the ID first in a separate transaction is simpler, but a crash between commits can leave a payment marked as processed with no credit.

> **You** · Change one assumption. A remote billing API applies the credit.

**Agent** · **D2 changes.** In the same transaction, save the event and a pending credit. Have a worker call the API with a stable idempotency key derived from `(provider, event_id)`. If the worker crashes after the API succeeds, it must be safe to repeat that call. Can the API deduplicate retries with the same key, and for how long? Without that guarantee, flag an uncertain outcome for reconciliation before retrying.

</details>

<details>
<summary><strong>Reliability</strong> · The canary got faster. Should we roll it out?</summary>

> **You** · We split traffic evenly at random. The canary cut p95 latency by 40%. Ship it?

| Version | Requests | p95 for successful requests | HTTP 5xx |
| --- | ---: | ---: | ---: |
| Stable | 10,000 | 500 ms | 10 |
| Canary | 10,000 | 300 ms | 400 |

**Agent** · Hold the rollout. The 5xx rate went from 0.1% to 4%. The latency chart excludes those failures. If slow requests started timing out, p95 could improve even if no individual request got faster.

> **You** · What would you measure instead?

**Agent** · Compare the share of **all** requests that succeed within the latency target. We need the target and counts below it for both versions. Those two p95 values can’t give us the answer.

</details>

<details>
<summary><strong>Machine learning</strong> · The test set contains machines the model has already seen</summary>

> **You** · We have hourly sensor readings from 80 machines. How should we split the data to predict failures on new installations?

**Agent** · Hold out entire machines. A random row split can put readings from the same machine on both sides, so the model could use a machine’s baseline vibration to recognize it. Check the split before fitting.

```python
assert set(train.machine_id).isdisjoint(test.machine_id)
```

> **You** · Actually, we’re predicting next month’s failures on the existing fleet.

**Agent** · Switch to a time cutoff across the fleet. Now it makes sense for the same machine to appear on both sides. If each label looks seven days ahead, exclude training rows whose label window reaches into the test month. That costs a week of training examples and keeps next month’s failures out of training.

</details>

<details>
<summary><strong>API design</strong> · Should a forwarded link return 200 OK?</summary>

> **You** · Add a Share button for document reviewers.

Unspecced gives each decision an ID. Here, **D1** lets anyone with the link open the document to save a sign-in step. **D2** keeps it read-only to protect the original.

![A Share dialog with two annotated choices. D1 gives access to anyone with the link. D2 lets them view but not edit.](assets/share.svg)

> **You** · Change D1 to invited users only. Keep D2. What tests need to change?

**Agent** · Change the read test for a signed-in user with no invitation. Keep both viewer tests.

```diff
- GET   /shares/abc   uninvited user   → 200
+ GET   /shares/abc   uninvited user   → 403
  GET   /shares/abc   invited viewer   → 200
  PATCH /shares/abc   invited viewer   → 403
```

</details>

## Choose the detail

| Mode | Try saying |
| --- | --- |
| **Auto** · default | “Explain the choices I might want to change.” |
| **Brief** | “Give me the deciding factor and what would flip your answer.” |
| **Full** | “Include the small choices, what you left out and the alternatives.” |
| **Review** | “Inspect this without editing it. Separate what you can see from what you’re inferring.” |

Ask **“Why D2?”**, **“Challenge D1”** or **“Reverse D2 and check what depends on it.”** IDs stay useful while the conversation is in context. A request for JSON only still gets JSON only.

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

[50 evaluation prompts and five development trials](evals/README.md) · [Writing and everyday examples](references/examples.md) · [Contribute a case](CONTRIBUTING.md)

Unspecced is a Markdown [Agent Skill](https://agentskills.io/specification). It has no runtime dependencies, tracking code or separate decision database. Your host’s data settings still apply. Check explanations against the actual work, especially when reviewing someone else’s decisions.

---

Inspired by [Thariq’s post on X](https://x.com/trq212/status/2136923689232855137) about the design choices a prompt leaves open. Released under the [MIT license](LICENSE).
