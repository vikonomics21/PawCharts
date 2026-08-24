# PawChart Triage Guide

Use this guide to decide what gets worked on next.

## Types

- `feature` - a new capability users do not have yet.
- `enhancement` - an improvement to something that already exists.
- `bug` - something broken, confusing, or behaving incorrectly.
- `chore` - internal cleanup, documentation, dependencies, or workflow work.

## Priorities

- `P0 critical` - production is broken, users are blocked, data/privacy is at risk, or auth/payment/security is failing.
- `P1 high` - important private-beta issue affecting core use, trust, onboarding, persistence, or a major workflow.
- `P2 normal` - useful improvement or bug that should be scheduled but is not blocking users.
- `P3 later` - future idea, polish, or lower-confidence request.

## Areas

- `home`
- `calendar`
- `health`
- `pets`
- `auth`
- `supabase`
- `vercel`
- `docs`

## Triage Questions

For every new item, ask:

1. Is this a bug, enhancement, feature, or chore?
2. Which user workflow does it affect?
3. Does it block a private-beta user from succeeding?
4. Does it affect production data, privacy, auth, or billing?
5. Is the expected behavior clear enough to build?
6. What must be true for this to be considered done?

## Suggested Priority Rules

- If it risks data loss, privacy leakage, broken auth, broken production deploys, or users cannot use the app: `P0 critical`.
- If it blocks onboarding, pet persistence, document upload, care reminders, or core record access: `P1 high`.
- If it improves usability or fixes confusing UI without blocking the user: `P2 normal`.
- If it is speculative, future monetization, AI, or polish: `P3 later`.

## Status Flow

Use this flow in GitHub Projects:

1. `Inbox` - captured but not reviewed.
2. `Backlog` - accepted but not ready.
3. `Ready` - clear story and acceptance criteria.
4. `In Progress` - branch exists and work has started.
5. `In Review` - PR is open and preview is ready.
6. `Done` - merged and verified.
