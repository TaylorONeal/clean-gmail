# Safe automation for mailbox cleanup

This document describes a pattern for cleaning a mailbox with an agent or a
script without losing mail that matters. Every example here is synthetic.
Use invented senders, invented message IDs, and invented counts in public
examples, tests, screenshots, and journals.

## Core rule

Read first, propose second, write last. A cleanup run that cannot show
exactly what it will change, and how to undo that change, is not ready to
run.

## The five gates

1. **Dry run first.** The first pass is read-only. It produces a proposal
   list and a count, and it changes nothing.
2. **Explicit IDs.** Writes act on a named list of message IDs from the
   dry run, never on a fresh search at write time. A search can match new
   mail between the proposal and the write.
3. **Caps.** Each run has a maximum number of writes, set before the run
   starts. When the cap is reached, the run stops and reports. It does
   not raise its own cap.
4. **Journal.** Every write is recorded with the message ID, the action,
   the rule that matched, and the undo step. See
   `examples/synthetic-journal.json` for the shape.
5. **Restore path.** Prefer reversible actions: add a label, archive, or
   move to trash with a stated retention window. Permanent deletion is
   never the default action.

## Protected senders

Keep a protected list that no rule can override. Typical entries, shown
here as synthetic placeholders:

- `alerts@example-bank.invalid` for account and security notices
- `receipts@example-store.invalid` for order and payment records
- `no-reply@example-airline.invalid` for travel documents
- Any sender the mailbox owner names, for any reason, without debate

A message from a protected sender is excluded from every proposal, even
if a bulk rule matches it. Exclusions are counted and reported, so the
owner can see the protection working.

## Proposal-only steps

Some steps are never executed by automation alone. They are prepared as
a proposal and wait for a human decision on that exact list:

- Permanent deletion of any message
- Unsubscribing from a sender the owner has opened recently
- Removing a label that other filters depend on
- Any action above the run cap
- Any action on a sender not seen in the dry run

## Worked synthetic example

Dry run output, invented for illustration:

```text
rule: newsletter-older-than-90-days
matched: 42 messages from 6 senders
protected exclusions: 3
cap for this run: 25 writes
proposed action: add label cleanup/2026-q1, then archive
undo: remove label cleanup/2026-q1, move back to inbox
```

The owner approves the exact list of 25 message IDs, or edits it, or
declines it. Approval of one list is not approval of the next list.

## Stop conditions

Stop the run and hand off (see `docs/HANDOFFS.md`) when:

- The provider returns a rate limit or quota error
- The matched count differs from the dry run count
- A protected sender appears in the write list
- The undo step for an action is unknown
- The journal cannot be written

A stopped run that reports clearly is a success. A finished run that
cannot be audited is a failure.
