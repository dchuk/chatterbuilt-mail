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

## The lanes

When the dashboard opens, it sorts any inbox threads it hasn't sorted yet (new ones, and ones with new messages since), the same way **Triage** does, then lays them out by what you'll do next:

| Lane | What's in it | Order |
|---|---|---|
| **Reply** | Threads where someone is waiting on you and the next step is a reply: Say yes, Decline, Ask a question, Offer a call, Follow up later | Oldest first, with how many days it's waited |
| **Drafts ready** | Every draft in Gmail, from the morning run or from you | Newest first |
| **Do or hand off** | Threads whose next step is a task, a Route action, a new contact, a snooze or a reminder. Without a task app, Route actions or contacts set up, this lane is called **Later** and holds snoozes and reminders. | Soonest date first |
| **Waiting on others** | Mail you sent that nobody has answered for a few days, with **Nudge** | Longest wait first |
| **Worth reading** | Worth a look, no reply expected | Newest first |
| **Clear out** | Notifications, promotions and receipts, plus anything Triage suggests archiving, filing, unsubscribing from or marking read | Newest first |

Starred threads go to the top of their lane. A thread with a draft waiting in Gmail shows under Drafts ready instead of Reply, and one where you sent the last message leaves Reply (it shows under Waiting once a few days pass). Archive a thread in Gmail and it's gone from the dashboard at the next refresh.

Each lane shows six rows; **Show all** opens the rest. The strip under the date jumps to a lane and shows each count. Empty lanes fold to one line.

Every row has its next step as a button, the same one Triage gives in the list layout, and an **Open in Gmail** link. Press the step to do it, or **×** to dismiss it (that teaches Triage, like it does in the list). Reply steps open the thread and draft the reply for you to edit; nothing is sent.

Section buttons:

- **Clear out → Clear N** archives each row, or files it in the folder Triage suggested, after one confirmation, with one Undo. Unsubscribe suggestions are left out: each one needs its own click, because an unsubscribe can't be undone. **Review N** opens the suggestions waiting in Review.
- **Worth reading → Mark N read.**
- **Drafts ready → Review one at a time** opens the Drafts walkthrough.

## Working through a lane

Click a row and the thread opens on its own, with the context panel beside it and the reply box under it. The bar above it says where you are (*Reply · 2 of 5*), with **Prev** and **Next** (or `k` and `j`) to step through the lane and **‹ Dashboard** (or `Esc`, or `g`) to go back.

![A thread opened from the Reply lane: the lane bar with Dashboard, Prev and Next above the thread, context beside it](images/dashboard-thread.webp)

When you're done with a thread (archive, move, snooze, or send a reply), the next one in the lane opens. When the lane runs out, you're back on the dashboard.

From the dashboard, `j` opens the first thread of the first lane with something in it.

## Sorting

- The dashboard sorts new mail on its own each time the inbox loads or refreshes, up to your triage size (`triageMax`). It only sends threads it hasn't sorted yet. Turn this off in **Settings → Skills → Sort new mail on open**; then **Sort next** does it when you ask.
- When more of your inbox isn't sorted yet (a long backlog, or older mail not loaded), a line above the lanes says so, with **Sort next**. Each press takes the next batch, loading older mail as needed.
- Sorting results are kept in your browser for 14 days, as in the list layout. A thread whose sort expired is sorted again.

## Search

The search box sits in the header. A search shows its results as a lane at the top of the dashboard, so the other lanes stay as they are. **Close ×** puts it away. Switch on **Ask** in the box to ask a question about your mail instead.

![A search: its results as a lane above the others](images/dashboard-search.webp)

## The header

Your account (and the account switcher, with several Gmail accounts through Composio), search and Ask, **Tools** (Review, Pre-draft, Rules, Sweep, Ask), **Refresh**, **Commands** (⌘K), **Settings** and the connection status.

## On a phone

The lanes stack in one column, with the lane strip at the top. Tap a row to open the thread full-screen, with the lane bar above it. The tab bar has **Dashboard** and **Tools**.

<img src="images/phone-dashboard.webp" alt="The dashboard on a phone" width="260">

## What it touches

- **Gmail:** reads the inbox, your sent mail (for Waiting) and your drafts. Nothing changes until you press a row's step, a section button, or an action on a thread; those work exactly as they do in the list layout, with Undo where the list has it.
- **The AI:** sorting sends the sender, subject and preview of each unsorted inbox thread, as Triage does.

## Related

- [Reading and triage](reading-and-triage.md): what Triage decides and how it learns
- [Drafts](drafts.md): the one-at-a-time drafts walkthrough
- [Following up](following-up.md): Waiting and Nudge
- [Configuration](configuration.md): `layout` and the triage settings
