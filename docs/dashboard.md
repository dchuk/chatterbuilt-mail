# The dashboard

The dashboard is a second layout for people who read and write mail in Gmail and want Chatterbuilt Mail for catching up. There's no inbox list. Your sorted inbox is worked through in three modes: **Briefing** reads it to you like a short memo, **Triage** takes what needs your judgment one email at a time, with the reply already written, and **Sweep** clears the low-stakes rest in a few decisions.

![Briefing: a headline, a paragraph per bucket with its buttons, and what's left to process](images/dashboard.webp)

*Screenshots use made-up data.*

## Turn it on

It's a setting in your copy. Ask Claude: *"switch my Chatterbuilt Mail to the dashboard layout"*, or set it in `CONFIG` and rebuild:

```js
layout: "dashboard",
```

`"list"` (the default) is the mail-client layout described in the other guides. The thread view, the context panel, Drafts, Route, Snooze, rules and Settings work the same in both.

## Drafts only

With the dashboard, the page never sends mail. Replies, nudges and unsubscribe emails are saved to Gmail Drafts, and you send them from Gmail. The reply box has **Save draft** and no Send, the Drafts walkthrough has no Send, and forwarding a copy to another account is off. The page refuses every sending call, whatever asks for it. Set `draftOnly: false` in CONFIG to allow sending again.

## Buckets and progress

When the dashboard opens, it sorts any inbox threads it hasn't sorted yet (new ones, and ones with new messages since), then puts each in one of four buckets:

| Bucket | What's in it | Processed when |
|---|---|---|
| **Needs you** | Threads waiting on your reply, drafts in Gmail you haven't checked, and things to do or hand off (a task, a Route action, a contact, a snooze or reminder) | A reply draft is saved, a draft is checked, the step is done, or it's archived or snoozed |
| **Waiting** | Mail you sent that nobody has answered for a few days | A nudge draft is saved, or it's archived |
| **Skim** | Worth reading, no reply expected | Marked read, or swept |
| **Sweep** | Notifications, promotions, receipts, and anything Triage suggests archiving or filing | Swept |

The header shows a switch for the three modes (Tab from the page, or `1`, `2`, `3`) and the progress bar: what you've processed today out of everything sorted, and how many are left. Each mode shows the same four buckets with their own progress. The count is of what's sorted, not your whole inbox: when older mail isn't sorted yet, a line says so, with **Sort next**. "Done today" is kept on your devices and starts again each day.

## Briefing

The inbox as a short memo. A headline says whether anyone is waiting on you and about how long clearing the rest takes. Then a paragraph for each bucket that has something in it, each starting with its count in bold, then Claude's sentence or two on who and what, with the people as chips and its buttons:

- **Needs you:** **Review one by one** (opens Triage), **Draft all N** (Claude writes each reply in your voice and saves it to Gmail Drafts; nothing is sent), **Open Gmail Drafts** when drafts are waiting.
- **Waiting:** **Draft N nudges**, or **One by one** in Triage.
- **Skim:** the gist in a few lines, **Mark all read**, and **Star** for the ones worth keeping when Claude picks some out.
- **Sweep:** what can go, **Sweep them** (opens Sweep) or **Clear all now** (each one's suggested step at once, with Undo).

The card on the right shows what's left and a checklist of the four buckets. Claude writes the briefing in one call, redone when the mix of mail changes; **Update** redoes it now. With **Settings → Skills → Written briefing** off, it reads from the counts alone.

Search sits in the header: results show at the top of the Briefing, and **Close ×** puts them away. Switch on **Ask** in the box to ask a question about your mail instead.

## Triage

![Triage: one email at a time, with the reply already written, bucket progress on the left and what's up next on the right](images/dashboard-triage.webp)

One email at a time: Needs you first (replies, then drafts waiting in Gmail, then things to do), then Waiting. The card shows Claude's call, the latest message from the other side, and **Your reply**, already written in your voice: the current card and the next two are drafted in the background, two at a time (one Claude call each). Edit the text right on the card, then:

| Key | Does |
|---|---|
| `S` | **Save draft**: saves the reply to Gmail Drafts (nothing is sent) and goes to the next card. On a draft that's already in Gmail (the card shows the whole draft and the message it answers) it's **Looks good**: marks it checked, for you to send from Gmail. On a to-do card it does the suggested step. |
| `E` | **Edit**: opens the full thread with the reply in the reply box, the context panel beside it (or a Gmail draft in the Drafts editor). `Esc` comes back. |
| `H` | **Snooze**: tomorrow, Monday or in a week |
| `X` | **Not a reply**: moves it to Skim; Triage learns from it |
| `D` | **Done**: archives it, with Undo |
| `→` / `←` | Skip (the skipped one goes to the back) / back one |

**Up next** on the right shows the next three; click one to jump to it. Triage only holds what needs your judgment: when it's empty, it offers Sweep.

## Sweep

![Sweep: clusters on the left, the selected cluster's emails as a checklist with its action](images/dashboard-sweep.webp)

Skim and Sweep mail go to Claude once (sender, subject, preview and sort) and come back as a few clusters, such as *Receipts & renewals* or *Newsletters*, each with a one-line reason and one action:

- **Mark read & archive**
- **Star, mark read & archive**, for things to look back at, like security notices
- **Archive**
- **Move to** a folder you already have
- **Archive & unsubscribe**

The clusters are on the left with their progress. The selected one shows its emails as a checklist. Change the cluster's action from the menu at the top right, untick anything you want to keep, then:

| Key | Does |
|---|---|
| `A` | **Approve** the ticked emails in this cluster, then go on to the next cluster |
| `⇧A` | **Approve all remaining**, across every cluster (press twice to confirm) |
| `T` | **Send unticked to Triage**: they move to Needs you, and Triage learns from it |
| `X` | Tick or untick the highlighted email (`j` and `k` move the highlight) |
| `]` / `[` | Next / previous cluster |

Unticked emails stay in your inbox. Every action takes the approved mail out of the inbox; **Undo** puts a batch back until you close the page. After **Archive & unsubscribe**, the cluster lists each sender with its unsubscribe: a link to open, or an unsubscribe email saved to Gmail Drafts for you to send. Each needs its own click, because an unsubscribe can't be undone.

When new mail arrives after the clusters were made, a line says how many, with **Group again**.

## Opening a thread

**Edit** in Triage, a search result or a briefing button opens the full thread: the context panel beside it, the reply box under it with **Save draft**. The bar above it goes back (**‹ Triage**, `Esc` or `g`).

![A thread opened from Triage with the drafted reply in the reply box, context beside it](images/dashboard-thread.webp)

## Sorting

- The dashboard sorts new mail on its own each time the inbox loads or refreshes, up to your triage size (`triageMax`). It only sends threads it hasn't sorted yet. Turn this off in **Settings → Skills → Sort new mail on open**; then **Sort next** does it when you ask.
- **Sort next** takes the next batch of older inbox mail, loading it as needed.
- Sorting results are kept in your browser for 14 days, as in the list layout. A thread whose sort expired is sorted again.

## Your sort on every device

The dashboard keeps its sort (each thread's bucket, reason and next step), what you've done today and the time of your last visit in the artifact's own database, under a private path that belongs to you. So a thread sorted on your laptop is already sorted on your phone, nothing is sorted twice, and the progress is the same everywhere. Nobody else who can open the artifact can read it.

If the database isn't available where you open the page, the dashboard falls back to Gmail labels: each sorted inbox thread gets `CB/Sorted/Reply`, `CB/Sorted/Read` or `CB/Sorted/Skip`, so the category follows you even though the reason and next step stay in that browser. These are the only labels it adds on its own, and only in that case. Read-only mode turns them off.

To keep it all in each browser only, set `syncTriage: false` in CONFIG.

## On a phone

<p>
<img src="images/phone-briefing.webp" alt="Briefing on a phone" width="220">
<img src="images/phone-dashboard.webp" alt="Triage on a phone: what's left, a progress ring, the card and the Skip, Snooze and Save draft bar" width="220">
<img src="images/phone-sweep.webp" alt="Sweep on a phone: clusters as chips over the checklist" width="220">
</p>

The mode switch sits under the header. In Triage, the top shows what's left and a progress ring; swipe a card right to save the draft (or the card's main step) and left to skip, or use the **Skip**, **Snooze** and **Save draft** bar at the bottom. In Sweep, the clusters are chips above the checklist, with **Approve all** under it. The tab bar has **Dashboard**, **Search** and **Tools**.

## What it touches

- **Gmail:** reads the inbox, your sent mail (for Waiting) and your drafts. Nothing changes until you press something. Saving a reply or nudge creates a draft (`create_draft`); Undo deletes it (`delete_draft`). Done, Snooze, Sweep, Mark read and Star change labels, with Undo. Nothing is ever sent.
- **The artifact's database:** your sort, what you've done today and the time of your last visit, under your own private path (`data/users/<you>/`). Nothing else.
- **The AI:** sorting sends the sender, subject and preview of each unsorted inbox thread, as Triage does. Drafting a reply sends the thread and, with *My tone with them* on, a few of your earlier emails to that person. Sweep's grouping sends the sender, subject, preview and sort of the Skim and Sweep mail. The briefing sends the same for the sorted mail.
- Only when the database isn't available: `CB/Sorted/…` labels on sorted inbox threads (see above).
- Read-only mode blocks every one of these Gmail writes.

## Related

- [Reading and triage](reading-and-triage.md): what Triage decides and how it learns
- [Drafts](drafts.md): the one-at-a-time drafts walkthrough
- [Following up](following-up.md): Waiting and Nudge
- [Configuration](configuration.md): `layout`, `draftOnly`, `syncTriage` and the triage settings
