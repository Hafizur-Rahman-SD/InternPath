# Git and Pull Request Workflow

## Branch layout
- `main` — protected, stable integration/release branch.
- `frontend` — Mahmudur's frontend work.
- `backend` — Fahad's backend/API work.
- `database` — Hafizur's schema, migrations and data model.
- `security` — Hafizur's RLS, authorization and security hardening.

There are four work branches plus `main`. With only three people, Hafizur owns both `database` and `security` branches.

## Rules
1. Start from a fresh repository created for this hackathon.
2. No AI agent may push, create remote branches, open PRs, merge, or edit GitHub settings.
3. A human developer may push only their assigned branch.
4. All changes enter `main` through a human-reviewed PR.
5. Hafizur checks the diff, tests, security implications and docs before manually accepting/merging.
6. Do not force-push shared branches.
7. Use small, descriptive commits and keep a clear progressive history.
8. Never commit secrets or generated build artifacts.

## Suggested commit messages
- `feat(profile): add student profile editor`
- `feat(discovery): add candidate filters`
- `feat(api): add interview request endpoints`
- `feat(db): add profile and skill migrations`
- `fix(auth): enforce recruiter role checks`
- `test(discovery): cover hidden profile filtering`
- `docs: add architecture and setup guide`

## PR checklist
- [ ] Scope matches PRD and assigned branch.
- [ ] No unrelated files or secrets.
- [ ] TypeScript and lint pass.
- [ ] Relevant tests pass.
- [ ] Authorization and RLS reviewed for data changes.
- [ ] Loading, empty, success and error states handled.
- [ ] No N+1 query pattern introduced.
- [ ] Docs and environment example updated.
- [ ] Human reviewer approved.
