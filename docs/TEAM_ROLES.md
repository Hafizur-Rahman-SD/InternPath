# Team Roles and Ownership

## 1. Hafizur Rahman — Project Lead, Database and Security
GitHub: https://github.com/Hafizur-Rahman-SD

Responsibilities:
- Own product scope, PRD, architecture and acceptance criteria.
- Create Supabase schema, indexes, constraints and RLS policies.
- Define roles and admin authorization model.
- Review security-sensitive changes.
- Maintain `.env.example`, migrations and database documentation.
- Review PRs and manually merge into `main`.
- Own final release checklist and submission consistency.

## 2. Mahmudur Hasan — Frontend Lead
GitHub: https://github.com/git-mahmud

Responsibilities:
- Next.js App Router pages and layouts.
- Tailwind + shadcn/ui design system.
- Heroicons and accessible reusable components.
- Student profile, recruiter discovery, candidate detail, shortlist and dashboard UI.
- Client-side image compression and upload UX.
- Responsive design, loading/empty/error states.

## 3. Fahad Foysal — Backend and Integration Lead
Responsibilities:
- Supabase Auth SSR integration.
- Protected Next.js Route Handlers.
- Zod schemas and typed request/response contracts.
- Profile, recruiter, search, shortlist and interview request services.
- Admin endpoints with server-side role checks (coordinate with Hafizur).
- Query optimization, pagination and integration with frontend.
- Vercel deployment configuration and production smoke tests.

## Collaboration rules
- Agree on TypeScript interfaces before parallel implementation.
- Avoid editing another owner's files without coordination.
- No agent may push, create remote branches, open PRs, merge, or change GitHub settings.
- Human developers push their own branch only when authorized.
- Hafizur reviews and manually merges every PR.
