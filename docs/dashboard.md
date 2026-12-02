# The dashboard

The dashboard is a second layout for people who read and write mail in Gmail and want Chatterbuilt Mail for catching up: what needs a reply, what's drafted, what can wait, who owes you, what to read and what to clear. There's no inbox list. Your inbox is sorted into lanes of work, and a thread opens from a lane, one at a time.

![The dashboard: Reply, Drafts ready and Do or hand off on the left; Waiting on others, Worth reading and Clear out on the right](images/dashboard.webp)

*Screenshots use made-up data.*

## Turn it on

It's a setting in your copy. Ask Claude: *"switch my Chatterbuilt Mail to the dashboard layout"*, or set it in `CONFIG` and rebuild:

```js
layout: "dashboard",
```

`"list"` (the default) is the mail-client layout described in the other guides. Everything else works the same in both: Triage, the context panel, replying, Drafts, Route, Snooze, rules, Settings.

## Drafts only

With the dashboard, the page never sends mail. Replies, nudges and unsubscribe emails are saved to Gmail Drafts, and you send them from Gmail. The reply box has **Save draft** and no Send, the Drafts walkthrough has no Send, and forwarding a copy to another account is off. The page refuses every sending call, whatever asks for it. Set `draftOnly: false` in CONFIG to allow sending again.

## Three modes

A switch in the header moves between **Briefing**, **Triage** and **Sweep** (Tab from the page, or `1`, `2`, `3`). Next to it, the progress bar counts what you've processed today out of everything sorted, and how many are left.

Your sorted inbox falls into four buckets, each with its own progress (done today / total):

| Bucket | What's in it | Processed when |
|---|---|---|
| **Needs you** | Threads waiting on your reply, drafts in Gmail you haven't checked, and Later or Do steps | A reply draft is saved, a draft is checked, the step is done, or it's archived or snoozed |
| **Waiting** | Mail you sent that nobody has answered | A nudge draft is saved, or it's archived |
| **Skim** | Worth reading | Marked read or archived |
| **Sweep** | Clear out | Archived, filed, or what your rule says |

The count is of what's sorted, not your whole inbox; **Sort next** brings in older mail. "Done today" is kept on your devices (with sync, in the database) and starts again each day.

### Triage

![Triage: one email at a time, with the reply already written, bucket progress on the left and what's up next on the right](images/dashboard-triage.webp)

One email at a time. The card shows Claude's call, the latest message from the other side, and **Your reply**, already written in your voice: the current card and the next two are drafted in the background, two at a time (one Claude call each). Edit the text right on the card, then:

| Key | Does |
|---|---|
| `S` | **Save draft**: saves the reply to Gmail Drafts (nothing is sent) and goes to the next card. On a draft that's already in Gmail it's **Looks good**: marks it checked. On a Later or Do card it does the suggested step. |
| `E` | **Edit**: opens the full thread with the reply loaded in the reply box (or a Gmail draft in the Drafts editor). `Esc` comes back. |
| `H` | **Snooze**: tomorrow, Monday or in a week |
| `X` | **Not a reply**: moves it to Skim; Triage learns from it |
| `D` | **Done**: archives it, with Undo |
| `→` / `←` | Skip to the next card (the skipped one goes to the back) / back one |

The order is Needs you (replies, then drafts in Gmail, then Later or Do), then Waiting. **Up next** on the right shows the next three; click one to jump to it. When nothing is left, the card offers Sweep.

### Sweep

For now, Sweep shows **Clear out** and **Worth reading** as described under [The lanes](#the-lanes). Clusters with one action each are coming next.

### Briefing

For now, Briefing is the lanes below. The morning-memo briefing is coming next.

## Since you were last here

When mail has come in since your last visit, a short briefing sits at the top: three to six lines on what arrived, most important first (*Dana Ruiz wants to lock the gold sponsorship by Friday*), with routine mail grouped into one line. Click a line to open its threads: one opens straight away, several open as a lane of their own. **Dismiss** hides it until your next visit.

New threads also get a **new** mark on their row, and each lane and the strip under the date say how many are new.

![The briefing above the lanes, with new marks on the strip and the rows](images/dashboard-brief.webp)

It's one Claude call per visit, made after the new mail is sorted, with the sender, subject, preview and sort of each new thread (up to 40), on your triage model (`triageAI`). Your last visit is when you last opened the dashboard on any of your devices (see [Your sort on every device](#your-sort-on-every-device)). Turn it off in **Settings → Skills → Since you were last here**.

## The lanes

When the dashboard opens, it sorts any inbox threads it hasn't sorted yet (new ones, and ones with new messages since), the same way **Triage** does, then lays them out by what you'll do next:

| Lane | What's in it | Order |
|---|---|---|
| **Reply** | Threads where someone is waiting on you and the next step is a reply: Say yes, Decline, Ask a question, Offer a call, Follow up later | The last two weeks oldest first, with how many days each has waited. Older ones (from **Sort next** working back through your inbox) fold into **Show N older than 2 weeks** at the bottom, newest first, so a backlog never pushes this week's mail out of view. |
| **Drafts ready** | Every draft in Gmail, from the morning run or from you | Newest first |
| **Do or hand off** | Threads whose next step is a task, a Route action, a new contact, a snooze or a reminder. Without a task app, Route actions or contacts set up, this lane is called **Later** and holds snoozes and reminders. | Soonest date first |
| **Waiting on others** | Mail you sent that nobody has answered for a few days, with **Nudge** | Longest wait first |
| **Worth reading** | Worth a look, no reply expected | Newest first |
| **Clear out** | Notifications, promotions and receipts, plus anything Triage suggests archiving, filing, unsubscribing from or marking read | Newest first |

Starred threads go to the top of their lane. A thread with a draft waiting in Gmail shows under Drafts ready instead of Reply, and one where you sent the last message leaves Reply (it shows under Waiting once a few days pass). Archive a thread in Gmail and it's gone from the dashboard at the next refresh.

Each lane shows six rows; **Show all** opens the rest. The strip under the date jumps to a lane and shows each count. Empty lanes fold to one line.

Every row has its next step as a button, the same one Triage gives in the list layout, **✓ Done**, and an **Open in Gmail** link. Press the step to do it, or **×** to dismiss it (that teaches Triage, like it does in the list).

### Reply buttons draft into Gmail

**Say yes**, **Decline**, **Ask a question**, **Offer a call** and **Follow up later** don't open anything. Claude writes the reply in your voice (matched to how you write to that person) and saves it to Gmail as a draft on the thread. You stay on the dashboard, the row moves to **Drafts ready**, and the toast has **Open in Gmail** and **Undo** (which deletes the draft). Nothing is sent. Press several in a row and they draft side by side.

**Nudge** in Waiting on others does the same with a short follow-up.

To read the thread, see the context panel or use **3 options** and the pre-send check first, click the row instead of the button.

### Done

**✓ Done** archives the thread in Gmail, with Undo. It's the same as archiving in Gmail: either way it leaves the dashboard.

### Drafts ready

Each draft shows who it's to, its subject and its first line, with **Open in Gmail**. Click a row for the Drafts walkthrough: the message it answers, the editor, the checklist, Save and Send.

**Check all** runs the walkthrough's **Check it for me** on every draft, two at a time: Claude reads each one against the message it answers and your writing rules and goes through the checklist (answers everything, names and dates right, promises only what you mean, the right people, tone, nothing missing). Each row then says **Looks good** or what to look at, and that draft's checklist is filled in when you open it. It never changes a draft, and it runs only when you press it (one Claude call per draft).

![Drafts ready after Check all, and Clear out with one row unticked](images/dashboard-drafts.webp)

### Clear out

Everything here has a step that takes it out of the inbox: archive, file in a folder, or what one of your rules says. Suggestions waiting in Review show on their row (*Rule: Move to Finance*), so Review is part of this lane; **Tools → Review** still opens the whole queue.

Each row has a box, ticked. **Clear N** does each ticked row's own step after one confirmation, with one Undo. Untick anything you want to keep: when you clear, unticked rows move to Worth reading and Triage hears it as a correction. Unsubscribe suggestions have no box and stay out of Clear: each one needs its own click, because an unsubscribe can't be undone.

### Other section buttons

- **Worth reading → Mark N read.**
- **Drafts ready → Review one at a time** opens the Drafts walkthrough at the first draft.

## Working through a lane

Click a row and the thread opens on its own, with the context panel beside it and the reply box under it. The bar above it says where you are (*Reply · 2 of 5*), with **Prev** and **Next** (or `k` and `j`) to step through the lane and **‹ Dashboard** (or `Esc`, or `g`) to go back.

![A thread opened from the Reply lane: the lane bar with Dashboard, Prev and Next above the thread, context beside it](images/dashboard-thread.webp)

When you're done with a thread (archive, move, snooze, or send a reply), the next one in the lane opens. When the lane runs out, you're back on the dashboard.

From the dashboard, `j` opens the first thread of the first lane with something in it.

## Sorting

- The dashboard sorts new mail on its own each time the inbox loads or refreshes, up to your triage size (`triageMax`). It only sends threads it hasn't sorted yet. Turn this off in **Settings → Skills → Sort new mail on open**; then **Sort next** does it when you ask.
- When more of your inbox isn't sorted yet (a long backlog, or older mail not loaded), a line above the lanes says so, with **Sort next**. Each press takes the next batch, loading older mail as needed.
- Sorting results are kept in your browser for 14 days, as in the list layout. A thread whose sort expired is sorted again.

## Your sort on every device

The dashboard keeps its sort (each thread's lane, reason and next step) and the time of your last visit in the artifact's own database, under a private path that belongs to you. So a thread sorted on your laptop is already in its lane on your phone, nothing is sorted twice, and "since you were last here" counts from your last visit anywhere. Nobody else who can open the artifact can read it.

The sort also stays in your browser for 14 days, so the page shows it at once while the database answers.

If the database isn't available where you open the page, the dashboard falls back to Gmail labels: each sorted inbox thread gets `CB/Sorted/Reply`, `CB/Sorted/Read` or `CB/Sorted/Skip`, so the category follows you even though the reason and next step stay in that browser. These are the only labels it adds on its own, and only in that case. Read-only mode turns them off.

To keep the sort in each browser only, set `syncTriage: false` in CONFIG.

## Search

The search box sits in the header. A search shows its results as a lane at the top of the dashboard, so the other lanes stay as they are. **Close ×** puts it away. Switch on **Ask** in the box to ask a question about your mail instead.

![A search: its results as a lane above the others](images/dashboard-search.webp)

## The header

Your account (and the account switcher, with several Gmail accounts through Composio), search and Ask, **Tools** (Review, Pre-draft, Rules, Sweep, Ask), **Refresh**, **Commands** (⌘K), **Settings** and the connection status.

## On a phone

The lanes stack in one column. The lane strip sticks to the top as you scroll and jumps to a lane; tap a lane's name to fold or open it (lanes with more than three rows start folded, except Reply and Drafts ready). Tap a row to open the thread full-screen, with the lane bar above it. The tab bar has **Dashboard**, **Search** and **Tools**.

<img src="images/phone-dashboard.webp" alt="The dashboard on a phone" width="260">

## What it touches

- **Gmail:** reads the inbox, your sent mail (for Waiting) and your drafts. Nothing changes until you press something. Reply buttons and Nudge create a draft (`create_draft`); Undo deletes it (`delete_draft`). Done, Clear, Mark read and a rule's suggestion change labels, with Undo. Nothing is ever sent from the dashboard itself; sending happens in Gmail, or from a thread or the Drafts walkthrough.
- **The artifact's database:** your sort and the time of your last visit, under your own private path (`data/users/<you>/`). Nothing else.
- **The AI:** the briefing sends the sender, subject, preview and sort of each new thread. Sorting sends the sender, subject and preview of each unsorted inbox thread, as Triage does. A reply button sends the thread and, with *My tone with them* on, a few of your earlier emails to that person. Check all sends each draft and the message it answers.
- Only when the database isn't available: `CB/Sorted/…` labels on sorted inbox threads (see above).
- Read-only mode blocks every one of these Gmail writes.

## Related

- [Reading and triage](reading-and-triage.md): what Triage decides and how it learns
- [Drafts](drafts.md): the one-at-a-time drafts walkthrough
- [Following up](following-up.md): Waiting and Nudge
- [Configuration](configuration.md): `layout` and the triage settings
