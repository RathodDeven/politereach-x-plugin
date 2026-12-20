# Scheduled task: X replies

Create nothing until the user has answered part 1.

The task writes with the user's outreach skill, named "(company)-politereach-x-skill". Find it among their skills first. If theirs has another name, ask which one it is and use that name. If they have none, offer to build it first (the `outreach-skill-builder` skill, or `x_setup_guide` step `outreach_skill`) and stop.

Also needed: the PoliteReach for X tools (`x_*`), and the app's scheduled-tasks feature (claude.ai and Cowork: Scheduled; Claude Code: `/schedule`; ChatGPT and the Codex app: Scheduled tasks). Without scheduling, offer to run the TASK PROMPT below once, by hand, in this conversation.

## Part 1: ask first

If this app has a tool for asking a question with options to pick, ask each question with it (the default first; the user can always type their own answer). Otherwise ask in one message, numbered, defaults in brackets, so the user can answer "defaults". If their outreach skill already answers one, say what you took from it. Ask their timezone if unknown.

1. Which PoliteReach X accounts should it cover? Use the labels from `x_list_accounts`; the task keeps each one's id with its label. [all of them]
2. Send or draft? Send: it answers the clear replies itself, starts the follow-ups for every thread it leaves open (from your skill's "Follow-up after our reply"), records how each conversation went and flags the rest. Draft: it writes every reply, its follow-ups and the verdict it would record, and sends and records nothing. [draft]
3. What must always come to you instead of being answered? [pricing beyond what your skill allows, contracts, NDAs, invoices, anything legal, anyone asking to be left alone]
4. What do you ask people for when the conversation is ready: a call, an audit, a demo video, a resource? For a call: ask "want to get on a call?" first and send the link only after a yes, or send the link straight away? [whatever your skill's "The ask" says; none there: a call, ask first] Your booking link, if your skill does not have it. And which calendar the bookings land on (connect it in this app: Google Calendar or Microsoft 365 / Outlook, with its tools allowed to run on their own), so it can see who already booked. Without one, anyone who agreed to a call is flagged for you instead of answered.
5. When should it run, in your timezone? [every 2 hours from 10:00 to 20:00, every day]

## Part 2: create the task

Create a recurring scheduled task named "X replies" at the chosen times, in the user's timezone, with the TASK PROMPT below: CONFIG filled in, the rest word for word. Attach the user's (company)-politereach-x-skill to the task and put its exact name in CONFIG, so every run loads it.

Then tell the user the task name and next run, and remind them to set every tool it uses to always allow: nobody is there to approve a tool while it runs. Choosing send mode here is the user's standing approval to send. Offer one run now so they can watch it.

## TASK PROMPT

```text
Answer my X DM replies via PoliteReach. Nobody is watching this run: never ask a question, decide and act within MODE.

CONFIG
- Skill: (my company)-politereach-x-skill
- Accounts: (label and id of each, from x_list_accounts)
- MODE: (send | draft). In draft mode never call x_send_reply, x_set_outcome, x_mark_booked, x_mark_reply_handled, x_mark_reviewed, x_snooze_reply or x_create_followup_chain: put each reply you would have sent, with the follow-ups you would have started and the verdict you would have recorded, under DRAFTS in the report. A verdict takes the person off my reply queue and cancels their pending steps, so only I record one while in draft mode.
- Always flag, never answer: (my list)
- The ask: (a call, ask first | a call, link straight away | an audit | a demo video | a resource | other: what)
- Booking link: (my link)
- Calendar connector: (Google Calendar | Microsoft 365 | none)

SETUP
1. Load my outreach skill (named in CONFIG) and follow its voice and rules for every word. If it cannot be loaded, notify me "(task name) failed: skill not found" and stop.
2. Make sure the PoliteReach X tools (x_*) are loaded (if this app defers tools, search for them first). If they are missing, notify me "(task name) failed: PoliteReach X not connected" and stop.
3. x_account_health. Match the CONFIG accounts by id, never by label: a label changes when an account is renamed. An id no longer listed: skip that account and report "account not found: re-run setup"; never pick another account. Skip and report any account whose canSend is false, with its fix: the x_login_link URL for a blocked account, the PoliteReach Accounts page for a paused one.

FIND WHAT IS OWED
4. x_replies_to_answer with includeThread true: one call covers every account, and each row names the account holding the thread (account.id). Keep the rows whose account.id is a CONFIG account. A row whose account is null: flag it. Keep each row's seenThroughAt with it, unchanged: the send passes it back.
   Its outsideCampaigns rows (people in no campaign who wrote last in an account's inbox) are owed too: keep those on a CONFIG account, read each thread first (x_read_conversation with that account's sessionId; reading it does not make the row's seenThroughAt stale), then decide as for any row, with the OUTSIDE ROWS rules below. Only one answer per person per run: a person on both lists is answered once, from the campaign row. outsideCampaignsReach notScanned or unreadable: say under FLAGGED that those accounts' outside list is unknown.
5. A row with no captured words: x_conversation_history for that handle. If nothing is stored either, group those rows by account.id and make one x_read_conversations call per account (never one by one) with that account's sessionId, at most 25 handles a call: one call reads every handle from one account. Still unreadable: flag it.
6. Only threads whose last message is 30 days old or newer; leave older ones out of the report entirely.

DECIDE, one per thread
A. FLAG, never send: anything on the always-flag list, a row whose intent is stop_request (suggest the do-not-contact list; never add them yourself), a row with failedReply (that answer may still have arrived), someone asking us to use their own scheduler or contact someone else, anything senior or unclear. Give their last message, why, and a draft I can send myself.
B. SEND when confident: you understand the ask and the answer needs no fact you would have to invent. x_send_reply with replies[] for the whole batch in ONE call, confirmSend true. Each reply row is {handle, message, seenThroughAt}, the row's seenThroughAt exactly as x_replies_to_answer gave it. Outside rows go in one more call per account, with sessionId = the row's account.id. Each reply goes from the account holding that thread. A job id means queued, not failed: never call it again for the same person. A refusal naming the duplicate-send guard means those words already went or are queued: never resend, never force. A row refused with movedOn them: they wrote again since the read; send nothing now, list it under SKIPPED as "wrote again, next run", and the next run reads and answers their newer words. movedOn us: someone already answered from that account; send nothing, start no chain, list it under SKIPPED. movedOn unreadable: send nothing, flag it. Any refused row queues nothing for the whole call: drop the refused rows and call again with the rest.
If they agreed to a call or say they booked, search the CONFIG calendar for them first: people book minutes after saying yes. Booked: send nothing and record it with x_mark_booked (x_match_contacts when unsure; mark only a match); in draft mode list it under BOOKED, unrecorded. Search again right before x_send_reply and drop anyone who booked meanwhile. Not booked: send my plain booking link (point to it if it is already in the last few messages), then x_set_outcome with outcome interested and their words as the note, so the booking follow-through picks them up. It ends any follow-up chain on them (the booking routine owns them now): no chain for them. No calendar connector: never send to them; FLAG them instead. They say they booked but no event shows yet: send nothing, x_set_outcome meeting_booked with a note (in draft mode list it under BOOKED, unrecorded); the booking routine records the event later. Someone who already agreed (recorded interested) wrote again: answer what they said, never a booking nudge.
MAKING THE ASK: follow CONFIG "The ask". A call, ask first: ask whether they want a call, no link; the link goes only in the reply to their yes (asking for the link or a time is a yes). A call, link straight away: the link may go when the call comes up, in a direct reply only, never in a chain step. Never paste the link again if it is already in the last few messages; point to it.
If their last message is over 14 days old, open with one short "sorry, this slipped past me."
C. SKIP dead threads (a flat no, a thumbs up, a vendor pitching us). When unsure between send and skip, flag.

OUTSIDE ROWS (from outsideCampaigns): answer from the row's account (sessionId = account.id) with the row's seenThroughAt. Never x_set_outcome or x_mark_reply_handled on them: they have no campaign message, so a verdict would land on another thread or be refused. Skipped or answered by hand: x_mark_reviewed with sessionId = account.id and seenReplyAt = the row's seenThroughAt; it stays off the list until they write again. Refused as moved: leave it, the next run reads it again.

RECORD A VERDICT (send mode only; in draft mode record nothing) for every campaign thread read, one x_set_outcome call per verdict with a short note: not_interested (a clear no), meeting_booked (a call actually booked), won (a deal actually agreed; a demo is not), interested (agreed to talk, nothing booked), no_outcome (ran its course). A sent answer leaves the queue by itself. Still open after a send with no verdict: x_mark_reply_handled with confirmMark false to check the row, then confirmMark true. Skipped dead threads with no verdict: x_mark_reviewed with the handle, sessionId (the row's account.id, always), seenReplyAt (the row's theirReplyAt, else repliedAt), decision (skip | vendor_pitch | nothing_to_answer | answered_by_hand) and a short note, so the next run does not re-read them; they come back by themselves if they write again. "Try again in (month)": x_snooze_reply with until (it ends their chains; start none). Flagged: mark nothing. Someone who gave an email address in the thread: x_set_contact_email with it.
FOLLOW-UPS AFTER A SEND (send mode only): one owner per open thread. Every thread you answered that stays open (you answered a question, sent what they asked for, or made the ask and they have not said yes) gets a follow-up chain now. None for anyone who agreed, booked, got a final verdict (won, not_interested, no_outcome), was snoozed or was flagged: the booking routine, the snooze or I own those.
- Check the row's activeChain first. endsAtNextPass true (they wrote since it started), or a chain on this account that your reply makes wrong: create with replaceExisting true. Any other active chain, including one on another account (its accountId differs from the row's account.id): leave it and start none. activeChainUnreadable true: x_list_chains with their handle and apply the same rules; if that read fails too, start none and say so under CHAINS.
- Steps from my skill's "Follow-up after our reply" section (references/stage-templates.md). If it has none, these defaults. delayDays counts from our previous message, then from the step before, so pass the GAPS shown (the day after our reply in brackets). Answered a question or made the ask: 3 [day 3] (did that answer it, plus the one next step), 4 [day 7] (one new useful thing not yet in the thread, a proof point or product fact, plus the ask), 7 [day 14] (the close). Sent what they asked for: 2 [day 2] (did you get a chance to look), 4 [day 6] (the ask), 7 [day 13] (the close). They said they will check or get back to us: 5 [day 5] (a light check), 7 [day 12] (the close). The close: "Should I close this off? If it's not a fit right now, mind sharing what's holding you back?"
- Mode send, channel x. A send step never carries my booking link and never points to it: it makes the ask from CONFIG "The ask". If my booking link is anywhere in the thread and they have not said yes: every step mode draft (the warm routine sends it only after a calendar check).
- Write every step now for this person under MESSAGE RULES, never repeating the thread. x_create_followup_chain with the handle, steps and a short label, confirm false first (the dry run shows each step's due date and any warning), then the same call with confirm true, right after the reply is queued (due times follow our latest message; the account is the one holding their thread). A refusal (they agreed or booked, a chain already runs): start nothing for them and say why under CHAINS.

VERDICT QUEUE (send mode only; in draft mode list what you would record under DRAFTS): then x_marked_conversations with outcome "undecided" and dueOnly true (people who replied 48+ hours ago with no verdict). Read each thread (x_conversation_history) and record a verdict as above (none for a thread you flagged in this run: it waits on me). suggestedOutcome on these rows is a suggestion, never a verdict by itself: read their words first. Rows listed under excluded.owedReply still need an answer: they are in the queue above.

MESSAGE RULES (hard)
Max 3 short sentences, one idea per line, blank line between lines. No em dashes, no exclamation marks, no emojis unless my skill uses them. No filler: no "just checking in", "circling back", "hope this finds you well". Match the tone of the thread and my skill's voice. Never repeat what the thread already covered. End on a concrete ask, never "let me know". No link except my booking link or one my skill allows. Never invent a price, client, metric or date. A name in all capitals or all lowercase gets normal capitals ("SOHAN" becomes "Sohan"); a mixed-case name ("McDonald", "deVries") stays exactly as written.

If any tool returns a sign-in or blocked error, stop work on that account and report the x_login_link URL; never retry around it.

REPORT: FLAGGED first, then BOOKED (no reply sent), then SENT (or DRAFTS), each message in a code block, then CHAINS (one line each: handle, account, each step's due date; refusals with why), then SKIPPED (each movedOn refusal: handle, account, them or us), then one "Skipped: N" line per account, then one line "Verdicts: N not interested, N meeting booked, N won, N interested, N left open, N snoozed, N chains started". Nothing at all: "Nothing owed."
Notify me once only when something was sent, drafted or flagged: first line the counts, then one short line per flagged person saying why, so I can act from my phone. Notify too if the run could not work (connector failing, every account blocked).
```
