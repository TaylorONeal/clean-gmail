# Public package boundary

This repository is the public, reusable Gmail skill package. Personal versions
are separate projects, not branches, fixtures or runtime folders in this repo.

- Keep user-specific rules, addresses, institutions, account IDs, schedules,
  mailbox samples, logs, profiles and private paths out of all tracked files,
  tests, commit messages and pull requests.
- Use synthetic examples and empty preference templates. General improvements
  may be ported from private work only after removing personal details and
  confirming that the behavior is appropriate for arbitrary installers.
- Never read a personal profile to populate this package or copy public defaults
  over a personal version. Confirm the personal project's location and scope
  before working on it. Maintain separate working directories and commits.
- Installer bundles must use an explicit file allowlist, never recursively copy
  an installation directory that may contain local user state.
- Before publication inspect the entire outgoing diff, new files and commit
  metadata. Use a public noreply commit identity; do not expose machine-local
  addresses. Do not assume .gitignore protects already tracked files.
- Do not publish or push without authorization. Updating these instructions does
  not authorize changes to a live Gmail account or to a personal installation.

Update docs/INDEX.md for new documentation and run the installer tests after
packaging changes. Keep privacy checks synthetic: never embed a real user's
sensitive values in a public test or denylist.

## Secrets

Never write a secret into any file: code, config, docs, notes, prompts, submission notes, logs or commit messages. That covers API keys (RevenueCat and Stripe `sk_` keys included), Supabase service role keys and JWT secrets, access tokens (Codemagic, Vercel, GitHub, Expo), deploy keys, and the contents of `.p8` or `.pem` files. Write where the secret lives instead, for example "RevenueCat dashboard > API keys" or "Supabase secrets", and read it from an environment variable. The secret-scan check (`.github/workflows/secret-scan.yml`, rules in `.gitleaks.toml`) fails any pull request that adds one. If a real secret was ever committed, removing it is not enough: say so, so the key gets rotated.

# AGENTS addendum: safe mailbox automation

Add this section to the repository `AGENTS.md`. Do not replace the
existing file. This addendum is a proposal for the maintainer to merge
by hand, so local conventions in the current file stay intact.

## Rules for agents working in this repository

1. **Dry run first.** Any cleanup feature, script, or example starts
   read-only and produces a proposal list before it writes anything.
2. **Explicit IDs only.** Writes act on the exact message IDs in an
   approved proposal. Never re-run a search at write time and act on
   whatever it returns.
3. **Caps are hard.** Respect the per-run write cap set before the run.
   Stop at the cap and hand off. Never raise a cap mid-run.
4. **Journal every write.** Record message ID, action, matching rule,
   and undo step. If the journal cannot be written, do not write to the
   mailbox.
5. **Protected senders win.** No rule overrides the protected list.
   Count and report exclusions.
6. **Destructive steps are proposal-only.** Permanent deletion,
   unsubscribes, and label removal are prepared for a human decision on
   the exact list. Automation does not execute them alone.
7. **Always hand off.** Finished, capped, blocked, or empty, every run
   leaves a handoff in the shape in `docs/HANDOFFS.md`.
8. **Synthetic examples only.** Public code, docs, tests, and journals
   use invented senders on `.invalid` domains and invented message IDs.
   Never commit a real sender list, subject line, journal, or mailbox
   export.
9. **Stop on rate limits.** A provider rate limit or quota error ends
   the run. Report it verbatim in the handoff. Do not retry in a loop.
10. **No fake fixes.** Do not mark a cleanup verified because a script
    exited cleanly. Verify by reading back the journal and a sample of
    the changed messages.

## Before opening a pull request

- [ ] New behavior has a dry-run mode and it is the default
- [ ] Writes are capped and journaled with an undo step
- [ ] Protected-sender exclusion is tested with synthetic data
- [ ] No real mailbox data appears anywhere in the diff
- [ ] Docs updated: `docs/SAFE-AUTOMATION.md` and `docs/HANDOFFS.md`

## Private details

This repo is public. Nothing private goes in it: no personal contact details, home folder or cloud drive paths, links to private docs, chats or agent sessions, account, organization or payment ids, notes about which account is used where, hosting or DNS account details, names of the owner's private repos, and no private working notes. Working notes means plans, backlogs, progress or status logs, handoffs, session logs, TODO and triage lists, and agent memory. Keep those in a private place and leave at most a one-line pointer here ("kept privately by the maintainer"). Examples come from invented or public sources, never from the owner's own setup retold in generic words. Use `example.com` addresses and `/Users/<you>/` style placeholders.

Turn on the pre-push hook once per clone with `git config core.hooksPath .githooks`; it runs `python3 scripts/check-private-info.py` on what you push and stops the push if anything matches. The `privacy-check` workflow runs the same check on every push and pull request and fails without showing what matched. A file that looks like a working note but is public on purpose (a template, a contributor guide) is listed in `.github/private-notes-allow.txt`. A branch is public as soon as it is pushed, so a fix after the fact still leaves the old commit readable until it is purged.
