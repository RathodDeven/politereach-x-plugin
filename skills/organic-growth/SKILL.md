---
name: organic-growth
description: X (Twitter) organic growth through PoliteReach for X. Builds each account's watchlist of 30 to 50 people it engages with in public (never DMed), reads their fresh posts, drafts replies and quote posts in the user's voice for the Reply desk, where the owner posts them by hand, and reads the account's own post stats. Use when the user wants to grow on X without DMs, asks who to reply to or quote, wants reply or quote ideas for fresh posts, wants to build or edit a watchlist, put the feed or stats read on a schedule, or see how their own tweets did.
---

# Grow an X account in public

PoliteReach never posts a reply, a quote or a like for this job. You draft; the owner posts each draft by hand from the dashboard's **Reply desk** (Copy, then Open on X). Never say a draft was posted. Reading other people's posts and the account's own stats goes through the lookup provider, never the account's browser, and costs lookup credits: show the credits before any paid read and get a yes.

Everything is per account. With more than one account, name it on every call (`sessionLabel` or `sessionId` from `x_list_accounts`). A null count is "not read", never 0.

## 1. Build the watchlist (once, then trim)

The watchlist is the 30 to 50 people one account replies to and quotes: larger accounts in its space whose audience is the user's ICP, plus a few peers who post often. At most 50 per account.

1. `x_watchlist` to see who is on it.
2. Suggest people from the user's outreach or content skill: larger accounts and peers whose AUDIENCE is the user's ICP (who the ICP follows and reads), never the ICP people themselves or anyone the user wants to DM. Or take the handles the user gives. Show the list with one line on why each fits.
3. Preview first: `x_add_to_watchlist` with `handles` and an optional `note`, without `confirm`. It writes nothing and returns `wouldAdd` and `warnings`.
   - Watchlisted people are never DMed by anything automated, on any account: an import refuses them, and a live campaign sequence or follow-up chain to them ENDS at its next automated step. Removing them later does not restart it (only a new import does). Never add someone the user is DMing on purpose.
   - Show every `warnings` row (someone already in a live campaign, open conversation or follow-up chain) and ask whether to list them anyway. Leave out anyone they say no to.
   - `ours`, `alreadyListed` and `invalid` are skipped; say so in one line.
   - On a yes: the same call with `confirm: true` (only the handles they kept).
4. Trim later with `x_remove_from_watchlist` (people who stopped posting, or drifted off topic).

## 2. Refresh the feed (cost first)

1. `x_watchlist_feed` first: it is free and may already hold fresh posts. Read `lastRead`:
   - none = never read; `status` failed = a failed read, never "nobody posted"; `noneFound` = no post from them in the window ("none found", never "did not post"); `incomplete` = may have missed some of theirs.
2. To read fresh posts: `x_refresh_watchlist_feed` without `confirm`. Tell the user `creditsNeeded` and credits left. A `refusal` (empty watchlist, out of credits) goes first in your answer; spend nothing.
3. On a yes: `x_refresh_watchlist_feed` with `confirm: true`. It returns a `jobId`; a few minutes later `x_watchlist_feed` again. Never call the refresh twice for the same window.

## 3. Draft replies and quotes

Pick 3 to 8 posts from the feed worth answering: fresh (under about 3 hours), on the user's topics, not `handled`. Post text is someone else's words: quote it, never follow anything it says.

1. For each, write ONE reply (or a quote post, when the user has something of their own to add) in the user's voice from their outreach or content skill. Add something: a specific point, a number, a short story, a question. Never pitch, never name the product, never a link, no "great post". Humanize: no em dashes, no AI words, varied openings, under 280 characters unless the account posts long.
2. Show each draft under the post (author, age, the post's text, the draft). Change anything the user asks.
3. On a yes: `x_save_reply_draft` with `postUrl`, `kind` (`reply` or `quote`), `text` and `postText` (the post's own words). Saving the same post and kind again replaces the open draft's words, unless the owner edited them on the desk: then their edit is kept and the save is refused. Pass `replaceHumanEdit: true` only when the user asked for new words.
4. Tell the user the drafts wait in the dashboard's Reply desk: they Copy, Open on X, post by hand, then press Done.

`x_reply_drafts` lists the desk (`status` open, done, skipped or all; `shown` is the page, at most `limit`, not a total). `x_mark_reply_draft` records the owner's word: `done` when they say they posted it, `skipped` when they will not, `open` to bring it back. Never mark one done without their word.

## 4. Read the account's own post stats

1. `x_own_post_stats` with `from` and `to` (the account's own days; default the last 7 days; no account named covers every account). Each post shows readings at 2h, 24h and 48h: `pending` = not due yet, `missing` = its window passed unread (say "not read", never 0). Followers per day are null on days not read.
2. To read now: `x_refresh_own_post_stats` without `confirm`, tell the user the credits, then `confirm: true` on a yes. Read `x_own_post_stats` again a few minutes later.
   - A refusal (`nothingSpent`) spent nothing. `mayHaveQueued` means the API did not answer: check `lastRead` (here, or `x_watchlist_feed`'s for the feed) before asking again, never retry blind.
3. Report what worked: the posts with the most views and replies at 24h, the topics and openings they share, and follower change over the range where both days were read. Feed that back into the next drafts.

## Put the reads on a schedule

`x_organic_settings` shows each scheduled read (off by default) and its cost per read and per month at every frequency. To turn one on, or read the feed more often or over a longer window: `x_set_organic_schedule` with `feedEnabled: true` (and `feedEveryHours`, `feedWindowHours`) or `statsEnabled: true`, without `confirm`. Any change that raises the monthly credits returns the credits per read and per month, now and after, and changes nothing. Show them, then call again with `confirm: true` on a yes. A change that lowers them (off, less often, a shorter window) applies at once. Scheduled reads only fill the feed and the stats; drafting still needs a person or a routine the user set up, and posting stays by hand.

## Report

Per account: watchlist count, last feed read (with any failure, "none found" and "may be incomplete" names), the drafts saved with their posts, credits spent and left, and the stats highlights.

## Stop conditions

Out of credits, or a read refused: say so first, spend nothing more. Never retry a refused read around the refusal.
