# PawChart Development Workflow

## Branch Rules

- `main` is production. Vercel deploys `main` to the live app.
- `dev` is the default working branch for day-to-day changes.
- Do not push directly to `main` unless Vikram explicitly asks for it.
- For larger work, create short-lived branches from `dev`, such as:
  - `feature/pet-photos`
  - `fix/care-team-mobile`
  - `chore/workflow-docs`

## Local To Preview To Production Flow

1. Start local work from `dev`.
2. Capture the work as a GitHub Issue whenever it is more than a tiny change.
3. Label the issue by type, priority, and product area.
4. Move the issue through the GitHub Projects board.
5. Create a short-lived branch from `dev`.
6. Make changes locally and test them with `npm run lint` and `npm run build`.
7. Push the branch to GitHub.
8. Open a pull request into `dev`, not `main`.
9. Vercel should create a Preview Deployment for the PR branch if Git preview deployments are enabled in the Vercel dashboard.
10. Test the Vercel Preview URL.
11. Ask Codex to review the PR in plain English before merging.
12. Merge into `dev` after the PR review and preview test pass.
13. Merge `dev` into `main` only when the work is ready for production.
14. Vercel automatically deploys `main` to production.

## GitHub Projects Board

Use GitHub Projects as the visual product board.

Recommended columns:

- `Inbox` - raw ideas, feedback, or untriaged issues
- `Backlog` - accepted but not ready to build
- `Ready` - clear enough to start
- `In Progress` - actively being worked on
- `In Review` - pull request is open and needs testing/review
- `Done` - merged and verified

Recommended fields:

- `Status`
- `Type`
- `Priority`
- `Area`
- `Target release`

## Issues And User Stories

Use issues to describe the user need before implementation starts.

When possible, write issues as:

```text
As a [type of user],
I want [goal],
so that [benefit].
```

Every issue should include:

- Type: `feature`, `enhancement`, `bug`, or `chore`
- Priority: `P0 critical`, `P1 high`, `P2 normal`, or `P3 later`
- Area: product surface such as `home`, `calendar`, `health`, `pets`, `auth`, `supabase`, `vercel`, or `docs`
- Acceptance criteria: the plain-English checklist for what must be true when the work is done

## Pull Requests

Pull requests are the review package for a change.

Default PR target:

- Feature/fix branches open PRs into `dev`.
- `dev` opens a release PR into `main` only when production is ready.

For each PR, review three non-technical signals:

- AI/plain-English summary: what changed and why
- Codex PR review: user-facing risks, missed cases, and test suggestions
- Vercel Preview: click through the change yourself before approving

Use this prompt for a manual Codex review:

```text
Review PR #[number] as a product manager. Explain what changed, what might break, and what I should test in the preview. Avoid code jargon.
```

## Before Merging Into Main

- Confirm you are not on `main` while doing normal development.
- Run `git status` and make sure only intended files changed.
- Run `npm run lint`.
- Run `npm run build`.
- Test the local app.
- Test the Vercel Preview Deployment.
- Confirm `.env.local` and other secret files are not committed.
- Confirm any required Vercel environment variables exist for Production.
- Confirm any required Supabase migrations have been reviewed and applied intentionally.
- Confirm Google OAuth redirect URLs are configured for the target domain if auth behavior changed.
- Confirm the PR has a Vercel Preview URL and it has been tested.
- Confirm any linked GitHub Issues are closed or updated.
- Confirm Codex has reviewed the PR in plain English if the change affects users.

## Environment Notes

- `.env.local` is local-only and must never be committed.
- Production environment variables live in Vercel.
- Supabase project keys and Google OAuth settings need separate development and production values once a separate Supabase development project is created.
- Until a separate Supabase development project exists, local and preview testing may touch the production Supabase project if they use production credentials.
