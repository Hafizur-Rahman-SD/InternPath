# InternPath

**Recruiter-first talent discovery platform** — students create professional profiles; recruiters discover, shortlist, and contact suitable candidates.

## Product direction
InternPath is not primarily an internship application board. Its primary workflow is:

`Student profile → Recruiter discovery/search → Skill match → Shortlist → Interview request → Recruitment outcome`

## Stack
- Next.js App Router + TypeScript
- Tailwind CSS + shadcn/ui
- Heroicons (`@heroicons/react`)
- Supabase PostgreSQL + Supabase Auth + Supabase Storage
- Next.js Route Handlers for protected REST endpoints
- Zod validation
- Vercel deployment
- Vitest + Playwright

## Start here
1. Read `docs/PROJECT_CHARTER.md`.
2. Read `docs/PRD.md`.
3. Read `docs/ARCHITECTURE.md`.
4. Read `docs/DATABASE_SCHEMA.md` and `docs/API_SECURITY.md`.
5. Follow `docs/WORK_BREAKDOWN_STRUCTURE.md` and `docs/GIT_WORKFLOW.md`.
6. Each developer/agent must read their prompt in `prompts/`.

## Important working rules
- The team leader owns `main` and performs all merges manually after reviewing pull requests.
- AI agents may edit local files and run local checks, but must never push, create remote branches, open PRs, merge, or change GitHub settings.
- Developers may push their assigned work branches themselves, if the team leader authorizes it. The AI agent must not push.
- Do not reuse, clone, fork, copy, or migrate code from an old repository or existing product. Start from a fresh repository and write original project code during the event.
- Never commit `.env.local`, secrets, service-role keys, passwords, real personal data, or private candidate information.
- All demo accounts and records must be synthetic and labelled as demo data.
- Do not claim candidates are verified, employed, or successfully placed unless the platform actually verifies those outcomes.

## Environment variables
Use `.env.example` as the key-name reference. Put real values only in local `.env.local` and Vercel Environment Variables.
