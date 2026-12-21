# Handoffs for mailbox cleanup

A handoff is what an agent or script leaves behind when it stops, whether
it finished, hit a cap, or hit a blocker. The rule is simple: always
leave a handoff, even when there is nothing to report. Silence reads as
either success or a crash, and the owner should never have to guess
which.

## When to hand off

- The run completed and changed something
- The run completed and changed nothing
- The run stopped at its write cap
- The provider returned an error, a rate limit, or an auth prompt
- A proposal is waiting for a human decision
- The dry run and the write list disagree

## Handoff template

```text
Run: <date and time, with timezone>
Mode: dry run | approved write | proposal only
Rule: <rule name>
Matched: <count> messages from <count> senders
Protected exclusions: <count>
Writes made: <count> of cap <cap>
Journal: <path or ID of the journal for this run>
Undo: <exact steps to reverse this run>
Waiting on owner: <exact list or decision, or "nothing">
Blocker: <exact error text, or "none">
Next safe step: <one step, or "none">
```

## Synthetic example

```text
Run: 2026-01-15 09:30 UTC
Mode: approved write
Rule: newsletter-older-than-90-days
Matched: 42 messages from 6 senders
Protected exclusions: 3
Writes made: 25 of cap 25
Journal: journals/2026-01-15-newsletter.json
Undo: remove label cleanup/2026-q1 from the 25 journaled IDs, move to inbox
Waiting on owner: approve or decline the remaining 17 proposed IDs
Blocker: none
Next safe step: owner reviews the remaining proposal list
```

All names, dates, and counts in this example are invented.

## Rules for a good handoff

1. **Exact, not vague.** Name the rule, the counts, and the journal.
   "Cleaned up some mail" is not a handoff.
2. **One decision at a time.** If the owner must decide, present one
   list with one clear choice. Do not stack unrelated decisions.
3. **No private detail in public places.** Journals and handoffs from a
   real mailbox stay private. Public examples use synthetic senders and
   synthetic IDs only.
4. **State the undo.** If a run cannot be undone, say so in the handoff
   before anyone has to ask.
5. **Report the blocker verbatim.** Copy the provider error text. Do
   not paraphrase a rate limit into "try again later" and do not retry
   in a loop against it.

## What a handoff is not

- It is not permission to run the next batch.
- It is not a summary that hides exclusions or errors.
- It is not a place to paste real sender lists, subjects, or message
  bodies into a public repository.
