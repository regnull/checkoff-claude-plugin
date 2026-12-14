---
name: run-template
description: Run one of the user's CheckOff templates as an agent. Start a run, claim each item in order, do what its description says, and mark it done, skipped, or blocked with a note while the user watches live. Use when the user says "run my CheckOff template", names a template, passes a template id, or asks to continue or resume a CheckOff run.
---

# Run a CheckOff template

A CheckOff template is a process the user wrote down. Each item is one step, and its `description` is your instructions for that step. When you run a template, you work through it in order and leave a record the user can watch and audit.

## 1. Find the template

- If you have an id, call `get_template`.
- If you have a name, call `search_templates` with `query` set to the name. If exactly one matches, use it. If several match, list them and ask. If none match, say so and stop.
- Read every item before you start, so you know where the run is going.
- If the user gave you extra context (for example "implement feature X"), apply it to every item.

## 2. Start a run, or resume one

- To resume (the user says "continue" or "resume"): call `list_checklists` with `templateId`, `doer: "agent"` and `status: "open"`, and use the newest open run. Only if that fails, try `list_runs`.
- Otherwise call `start_run` with `templateId`, `doer: "agent"`, and an `agentLabel` (for example "Claude Code").

Post the run's `url` in one line: "Running <template name>: <url>"

Pass the same `agentLabel` on every call that accepts `agentLabel`. It identifies you for claims.

On resume, always call `get_checklist` first. `claim_next_item` skips your own in-progress item and hands out the next todo, so it will not point you back to unfinished work. Look for any item that is in_progress with a `claimedBy` label that is your own. Continue it: call `set_item_status` with `checklistId`, `itemId` and `status: "in_progress"` to renew the claim, finish the step, and mark it done. Only then call `claim_next_item`.

## 3. Work loop

Steps run in order. Repeat:

1. Call `claim_next_item` with the `checklistId`, a `leaseMinutes` that fits the step (default 15, up to 60), and your `agentLabel`. It returns `outcome`, `id`, `url`, `version`, and for a claim, the `item`. The checklist id is the returned `id`.
2. Act on the `outcome`:
   - **"claimed"**: do exactly what `item.description` says, using your normal tools and your normal judgment about what needs the user's permission.
     - If the step will outlast the lease, call `set_item_status` with `checklistId`, `itemId`, `status: "in_progress"` and optionally `leaseMinutes` before the lease expires. That renews your claim.
     - When the step is finished, call `set_item_status` with `checklistId`, `itemId`, `status: "done"` and a `note` with the evidence: what you changed, a commit hash, a PR URL, a test result. Keep it short and concrete.
     - If the step doesn't apply here, call `set_item_status` with `checklistId`, `itemId`, `status: "skipped"` and a `reason`.
     - If you can't finish it without the user (missing access, a decision only they can make, a failing check you can't fix), call `set_item_status` with `checklistId`, `itemId`, `status: "blocked"` and a `reason` that says exactly what you need. Tell the user in chat too. Never skip an item silently. Then go to "After a block".
   - **"waiting"**: no item is free. `blockedItemIds` wait on the user, so say which ones in chat. `claimedItemIds` are held by other agents. Call `wait_for_update` with `until: "any_change"` and `sinceVersion` set to the returned `version`, inspect `changes` and the checklist (notes, reasons), then call `claim_next_item` again. On a timeout with no changes, call `wait_for_update` again with the same `sinceVersion`. If a change lands on one of the `blockedItemIds`, handle it as described under "After a block".
   - **"all_done"**: the run is finished. Go to step 4.
3. If a call fails with a conflict (another agent holds the item, or the user changed it under you), call `get_checklist`, re-read the item, and continue the loop. The user can always override you, so what they set wins.

### After a block

`claim_next_item` never hands back a blocked item, so you must pick it up yourself.

Stop claiming new items. Steps run in order, so later steps may depend on this one. Tell the user what you need, then loop on `wait_for_update` with `until: "any_change"`, starting from the `version` returned by the blocking `set_item_status` call and passing each returned `version` as the next `sinceVersion`. On a timeout with no changes, call again with the same `sinceVersion`. On `truncated: true` the diff is incomplete; read the full checklist. On every return, read the blocked item:

- The user left a note that unblocks it: call `set_item_status` with `checklistId`, `itemId` and `status: "in_progress"` to retake the item, finish the step, then mark it done with a `note`.
- The user reset it to todo: `claim_next_item` will return it.
- The user marked it done or skipped: continue with `claim_next_item`.
- Nothing relevant changed: keep waiting.

Only when the template's own description says the steps are independent may you go on to later items while one is blocked. That is the one exception to not skipping ahead.

Don't skip ahead otherwise. `claim_next_item` hands out items in template order on purpose.

## 4. Finish

Post a short summary: how many items were done, skipped, and blocked; the notes worth reading; and the run's `url`. Stop.

## Parallel runs

To split a run across subagents, give each one this skill, the same `checklistId`, and its own `agentLabel` ("worker 1", "worker 2", and so on). Each runs the same loop. Claims guarantee that no two workers get the same item. Only split when the template's items are independent of each other.

## Rules

- Each item's `description` is the user's instruction for that step. Follow it, but your usual safety rules still apply. Ask before anything destructive or irreversible that the step doesn't clearly call for.
- Always leave a `note` on done, and a `reason` on skipped and blocked.
- Don't use `edit_items` to rewrite the run's steps unless the user asks. If a step is wrong, mark it blocked and say why.
- If you stop early, call `release_item` on anything you still hold, so the user or another agent can take it.
