---
name: handoff
description: Use when you need the user to do two or more manual steps you can't do yourself (dashboard clicks, DNS, secrets, approvals, device actions), or when the user asks to put steps on CheckOff. Creates a CheckOff checklist for them, shares the link, and continues as they check items off.
---

# Hand steps to the user on CheckOff

Use this when you need the user to do things you can't: sign in to a dashboard, create a DNS record, paste back a token, approve a deploy, plug in a device. One manual step can go in chat. Two or more go on a checklist, so the user can work through them at their own pace (often on their phone) while you follow along.

## 1. Write the checklist

- One item per action the user can finish and verify. Start each name with a verb: "Create the CNAME record", not "DNS".
- Put everything needed to do it in the item `description` (markdown): exact values, commands, links, where to click, what success looks like.
- If you need something back (a value, a choice, a URL), say so in the description: "Paste the token in the note." Don't ask for secrets you shouldn't hold. Tell the user where to put them instead.
- Order the items the way the user should do them.
- The checklist `description` says why: one or two sentences about what you're doing and what happens when they finish.

## 2. Create it

Call `create_checklist` with `doer: "human"`, the `name`, `description`, and `items`. Pass `agentLabel` if several agents work in the session, for example "Claude Code – api refactor".

Keep the returned `id`, `url`, and `version`.

## 3. Send the link, once

Post one short message, then wait:

> I made a checklist for you: <url>
> I'll keep going as soon as you check items off. Leave a note on any item if something looks off.

Continue any work that doesn't depend on the user. Don't repost the link.

## 4. Follow progress

Loop on `wait_for_update`:

- `checklistId`: the id
- `sinceVersion`: the `version` from your last response
- `until`: leave it at the default, `"any_change"`, so blocked items and notes wake you immediately. Use `{ "itemIds": [...] }` or `"all_done"` only if you care about nothing but completion. A blocked item or a note never satisfies those two values, so they will not tell you about problems.
- `timeoutSeconds`: 45 (the maximum is 50)

On every return, including timeouts, inspect `changes` and the checklist itself (item notes, blocked and skipped reasons) and react.

- **Timeout with no changes**: call again with the same `sinceVersion`.
- **Anything else**: pass the returned `version` as the next `sinceVersion`.
- **`truncated: true`**: the diff is incomplete and the full checklist came back instead. That does not mean your condition was met. Read the checklist state and continue from there.
- **Changes arrived**: read each entry in `changes` and the matching item:
  - done: read the item's `note` and use any value the user left. Continue the work that depended on it.
  - skipped: read the item's `statusReason`. Adjust your plan, or explain what can't happen without it.
  - blocked: read the item's `statusReason`. Help right away: answer the question, fix what you can on your side, or use `edit_items` to add or clarify steps. Tell the user in chat what you changed, and use `add_note` on the item to leave your answer next to it.
  - note only: read it and reply in chat or with `add_note` if it asks something.

Keep a short heartbeat, without the url (the url is posted only once):

- After about 10 minutes with no change, post one line listing the open items: "Still waiting on: <open item names>." Post it at most once per 10 minutes.
- After about 30 minutes with no change, ask the user whether you should keep waiting.

Stop when everything you depend on is done, or when the checklist `status` is done. If the user interrupts, stop waiting and answer them.

## Rules

- Never mark the user's items done, skipped, or blocked yourself. Only the user checks off a handoff checklist. You may edit item text and add items with `edit_items`, and leave notes with `add_note`.
- Never delete a handoff checklist with `delete_checklist`. It's the user's record of what they did.
- One checklist per handoff. If you need more from the user later, make a new one rather than reopening a finished one.
- If the user says they'd rather do it in chat, drop the checklist and continue in chat.
