---
name: answer-replies
description: X (Twitter) DM replies through PoliteReach for X. Finds every reply waiting on the user across their X accounts, drafts answers in their voice, sends the approved ones from the account holding each thread, starts the follow-ups for every thread left open, and records how each conversation went. Use when the user asks who replied on X, what needs an answer, to clear or triage their X DMs, to answer replies, to record outcomes, to plan the next touches for a warm thread, or to put reply handling on a schedule.
---

# Answer X DM replies

**Connect the calendar first.** Ask the user to connect their calendar in this app's connector settings (Google Calendar or Microsoft 365 / Outlook, or a Calendly or Cal.com connector that lists bookings) if it is not: it is how you see who already booked a call. Without it, anyone who agreed to a call is flagged for the user, never answered. PoliteReach reads no calendar.

Work the whole queue in batches. Every tool here takes a list, so a queue is a handful of calls, not one browser trip per person.

## 1. Find what is owed

- `x_replies_to_answer` with `includeThread: true`: one call covers every account, and each row names the account holding the thread. Rows carry their words, the last step we sent, their profile, an `intent`, `failedReply` and `activeChain` (the person's follow-up chain, null = none).
- Its `outsideCampaigns`: people in no campaign whose newest message in an account's inbox is theirs, from the hourly inbox scan. Read each thread (`x_read_conversations` with that row's `account.id`) before drafting; answer them in their OWN `x_send_reply` call per account, with `sessionId` = the row's `account.id` and the row's `seenThroughAt` (reading the thread first does not make it stale). Never `x_set_outcome` or `x_mark_reply_handled` on them (no campaign message). Skipped or answered by hand: `x_mark_reviewed` with `sessionId` = `account.id` and `seenReplyAt` = the row's `seenThroughAt`; it stays off the list until they write again. Accounts in `outsideCampaignsReach.notScanned` or `unreadable` are unknown, never "nobody waiting".
- `x_list_conversations`: every thread a reply check captured, including people outside a campaign, with whether they wait on an answer.
- A row with no captured words: `x_conversation_history` for that handle (stored, instant; empty means never read, not "they said nothing"). Still nothing: group those rows by the account holding the thread (each row's `account.id`) and read each group in ONE `x_read_conversations` call with that account's `sessionId`, at most 25 handles a call, never one by one. One call reads every handle from one account, so a thread read from another account comes back empty or `noThread`. A row whose `account` is null has no known account: flag it, never read it from a guessed one. A `failed` row is unknown, never an empty thread.
- Before writing to someone, `x_contact_dossier` holds their profile, every sequence and the history.
- `x_check_replies` only when the user says "check now": the late-reply sweep already runs every hour inside sending hours. Its results land in `x_replies_to_answer`, not in its own reply.

## 2. Decide, one per thread

- **Flag for the user, never send:**
  - anything on their always-flag list (pricing beyond what their skill allows, contracts, NDAs, invoices, anything legal);
  - an `intent` of `stop_request`: a suggestion only; offer the do-not-contact list and add them only on the user's yes;
  - a row with `failedReply`: that answer may still have arrived, so read the thread before writing again;
  - a request to use their own scheduler or to contact someone else;
  - anything senior or unclear.
  Give their last message, why, and a draft the user can send.
- **Reply:** you understand the ask and the answer needs no invented fact. Draft in the user's voice (their outreach skill). If their last message is over 14 days old, open with one short "sorry, this slipped past me."
- **They agreed to a call, or say they booked:** search the calendar for them first (name, then handle): people book minutes after saying yes.
  - Booked: send nothing. `x_mark_booked` with the event id and start. Unsure who it is: `x_match_contacts`, and mark only a `match`.
  - Not booked: send the plain booking link from their skill (PoliteReach does NOT add their name to it; if our link is in the last few messages, point to it instead of pasting it again), then `x_set_outcome` with `interested` and their words as the note, so the booking follow-through picks them up. It also ends any follow-up chain on them (`chainsCanceled`, `chainNote`): the booking follow-through owns them now, so no chain and no `x_mark_reply_handled`.
  - No calendar connector: never send to them. Flag them.
  - They say they booked, but the calendar shows nothing yet: send nothing. `x_set_outcome` `meeting_booked` with a note; the booking check records the event with `x_mark_booked` once it shows.
  - Someone who already agreed (recorded `interested`; `x_booking_due` shows them `they_wrote`) wrote again: answer what they said, never a booking nudge.
- **Making the ask:** follow "The ask" in the user's outreach skill (`references/company.md`). It may be a call, an audit, a demo video or a resource. For a call the default is ask first: "want to get on a call?" with no link, and the link only in the reply to their yes (asking for the link or a time counts as a yes). Send the link before a yes only when their skill says "link straight away".
- **Skip:** dead threads (a flat no, a thumbs up, a vendor pitching the user). Unsure between reply and skip: flag.

## 3. Send only what the user approved

Show every draft, each with the follow-up chain that comes after it (below). On a yes, search the calendar once more for anyone who agreed to a call or holds the link, and drop whoever booked meanwhile (`x_mark_booked` instead). Then ONE `x_send_reply` call with `replies: [{handle, message, seenThroughAt}, ...]` (each row's `seenThroughAt` as `x_replies_to_answer` gave it) and `confirmSend: true`. A row refused with `movedOn: them` means they wrote again: read it and draft again; `movedOn: us` means someone answered from that account: read the thread, then start the follow-up chain if it stays open. Each reply goes from the account holding that thread (`sendsFrom`). One refused row queues nothing: drop or fix it and call again. A job id means queued, not failed: never call it again for the same person. A refusal naming the duplicate-send guard means those words already went or are queued: relay it, never resend or force it. Outcomes only when asked, with ONE `x_job_result` call passing `jobIds`. Never `x_send_dm_now` here: it holds the call open on a browser send. Then start the chains (below).

## 4. Record a verdict for every thread read

One `x_set_outcome` per verdict, with `handles` and a short `note`:

- `not_interested`: a clear no.
- `interested`: agreed to talk, nothing booked.
- `meeting_booked`: a call actually on the calendar. Never `won`.
- `won`: a deal actually agreed. A demo is not won.
- `no_outcome`: ran its course with nothing either way.

A verdict cancels every pending step to that PERSON, in every campaign. A sent answer leaves the queue by itself.

Then work the verdict queue: `x_marked_conversations` with `outcome: "undecided"` and `dueOnly: true` lists people who replied 48+ hours ago with no verdict. Read each thread (`x_conversation_history`) and record a verdict for each. A row's `suggestedOutcome` (`not_interested` from a clear opt-out) is a suggestion only: read their words first. Rows under `excluded.owedReply` still need an answer: they are in the queue above.

Other marks:
- A thread not worth a verdict on the person (a vendor pitch, nothing to answer, answered by hand on x.com): `x_mark_reviewed` with `handle`, `sessionId` (the row's `account.id`, always), `seenReplyAt` (the row's `theirReplyAt`, else `repliedAt`; an outside row's `seenThroughAt`), `decision` (`skip`, `vendor_pitch`, `nothing_to_answer` or `answered_by_hand`) and a short `note`. The queue skips it until they write again.
- A thread dealt with and no verdict yet: `x_mark_reply_handled` with `confirmMark: false` to preview, then `confirmMark: true`. A thread still open also gets a chain (below).
- "Not now, try me in (month)":
  - Mid-sequence (their campaign still has steps to send): `x_snooze_reply` with `until` (that date), `resumeSequence: true` and `seenReplyAt` (the row's `theirReplyAt`). The rest of their sequence goes from that date, from the account holding the thread, and stops if they write first. Report `resumesAt` and `messagesLeft`.
  - Otherwise (campaign completed, sequence used up, more than 60 days out, or `not_paused`): `x_snooze_reply` with `until` only. It sends nothing; when they come back, write to them and start a chain if the thread stays open.
  - No chain meanwhile: a dated snooze ends their chains (`chainsCanceled`), and a paused sequence refuses new ones.
- A reply the automatic check missed (the user saw it on x.com): `x_mark_replied`, preview first, then `confirmMark: true`. It stops their sequence.
- "Remove me": on the user's yes, `x_suppress_handles` (preview, then `confirmSuppress: true`), or `x_stop_contact` with `alsoSuppress: true` to stop and suppress at once.
- Where the deal now stands (a call done, a proposal out, a trial started): `x_set_stage` with `handles` and the stage; `call_done` takes `note`, `nextStep`, `owner` and `dueDate`. Then offer that stage's chain.
- The conversation moved to email, WhatsApp or a call: `x_set_contact_email` when they give an address, and `x_log_touch` for each touch off X (`direction: "in"` for theirs stops their chains and campaign follow-ups).
- Flagged threads: mark nothing.

A closed conversation comes back by itself if they write again.

## After you reply: one owner per open thread

Every open thread has exactly one owner that follows up, so nobody is chased twice or forgotten:

- Agreed to a call, not booked: the booking follow-through (`book-agreed-calls`), from `x_set_outcome` `interested` until `x_booking_due` shows them done.
- Any other open thread where we spoke last and wait on them: a follow-up chain.
- Never replied: their campaign sequence (it stops when they reply).
- "Not now, try in (month)": their paused sequence when they are mid-sequence (`x_snooze_reply` `resumeSequence: true`), else a plain snooze. No chain.
- A final verdict (`won`, `not_interested`, `no_outcome`), do-not-contact, or flagged for the user: nobody.

Start a chain after every reply that leaves the thread open: you answered a question, sent what they asked for, or made the ask and they have not said yes. None when they agreed, booked, got a final verdict, were snoozed or were flagged.

1. **Check the row's `activeChain` first.** `activeChainUnreadable: true` = the read failed: `x_list_chains` with their handle. Replace an active chain (`replaceExisting: true`) only when your reply changes what it should say, or when `endsAtNextPass` is true (they wrote since it started, so it ends by itself within the hour). A chain on another account (its `accountId` differs from the row's account) is not replaced that way: leave it, or end it with `x_cancel_chain` first.
2. **The steps.** The user's outreach skill decides (`references/stage-templates.md`: its "Follow-up after our reply" section). Where it says nothing, use these defaults. `delayDays` counts from our previous message, then from the step before, so each number is a GAP; the day after our reply it lands on is in brackets:

   | Situation | Steps (gaps) |
   |---|---|
   | We answered a question or made the ask, no yes yet | 3 [day 3]: did that answer it, plus the one next step. 4 [day 7]: one new useful thing not yet in the thread (a proof point or product fact), plus the ask. 7 [day 14]: the close |
   | We sent what they asked for (a demo video, a case study, information) | 2 [day 2]: did you get a chance to look. 4 [day 6]: the ask. 7 [day 13]: the close |
   | They said "will do", "let me check with the team" or "I'll get back to you" | 5 [day 5]: a light check. 7 [day 12]: the close |

   The close: "Should I close this off? If it's not a fit right now, mind sharing what's holding you back?"
   - Mode `send` (X): PoliteReach sends it by itself when due. It never carries the booking link and never points to it: it makes the ask from "The ask" in the user's skill (for a call, "want to get on a call?").
   - Mode `draft`: every step when the booking link is already in the thread and they have not said yes, so it goes out only after a calendar check. Also for anything sensitive.
   - Write every step now for this person, never repeating what the thread already covered.
3. **Show each reply with its chain**: one yes covers both. Send the reply, then `x_create_followup_chain` with `handle`, `steps`, a short `label` ("after our reply") and `confirm: true`; preview with `confirm: false` first when the user has not seen the due dates. Due times follow our latest message on any channel, so a chain made right after a queued reply counts from that reply once it goes out. A refusal names who owns them (the booking follow-through, a running chain): relay it, never work around it.
4. **Report each chain on one line**: handle, account, each step's due date. Say it stops by itself if they write first.

If they agree to a call later, `x_set_outcome` `interested` ends the chain itself (`x_cancel_chain` first is not needed). `x_create_followup_chain` refuses anyone recorded `interested`, and anyone booked unless the chain is for an after-call stage. The rest of the chain rules (stages, email steps, the warm queue) are in `keep-warm-conversations`. Only when the user wants a follow-up written on the day, from the thread as it stands then, offer a one-time scheduled task instead: `references/follow-up-task.md`.

## Message rules

At most three short sentences, one idea per line. No em dashes, exclamation marks, emojis or filler ("just checking in", "circling back"). End on a concrete ask. Never invent a price, client, metric or date. A name in all capitals or all lowercase gets normal capitals ("SOHAN" becomes "Sohan"); a mixed-case name ("McDonald", "deVries") stays exactly as written.

## Stop conditions

A sign-in or blocked error: stop and give the user the `x_login_link` URL. Never retry around it.

## Put it on a schedule

To run this unattended, follow `references/scheduled-task.md`.
