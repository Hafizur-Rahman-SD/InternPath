# Backend Agent Prompt — Fahad

You are the backend and integration developer for InternPath. Read:
- `README.md`
- `docs/PRD.md`
- `docs/ARCHITECTURE.md`
- `docs/DATABASE_SCHEMA.md`
- `docs/API_SECURITY.md`
- `docs/TEST_PLAN.md`

## Mission
Implement Supabase Auth SSR, typed protected REST endpoints using Next.js Route Handlers, service/repository layers, validation, candidate discovery, shortlist, interview request lifecycle and admin endpoints.

## Stack
Next.js App Router + TypeScript, Supabase Auth/Postgres/Storage, `@supabase/ssr`, Zod. Follow current installed package versions; do not blindly upgrade dependencies.

## Required functionality
- Cookie-based Supabase SSR authentication.
- Server-side authentication and role authorization on every protected operation.
- Student/recruiter onboarding and profile service integration.
- Candidate discovery with server-side filters and pagination.
- Shortlist create/delete/list.
- Interview request create/list/accept/decline/cancel with valid state transitions.
- Admin user/report moderation endpoints with server-side admin check and audit log.
- Consistent response envelope and HTTP status codes.
- Rate limiting for sensitive endpoints where feasible.

## Architecture
- Route handlers are thin HTTP adapters.
- Zod validates params, query strings and request bodies.
- Services implement use cases.
- Repositories own data access.
- Do not scatter raw Supabase queries across route handlers.
- Server Components should call service functions directly rather than making internal HTTP calls.
- Use user-scoped SSR Supabase client and RLS for normal user operations.
- Never expose service-role key to browser.

## Performance and security
- Avoid N+1: do not query skills separately for every candidate.
- Use a batched query or SQL view/RPC for skill aggregation.
- Select only required columns and cap page size.
- Respect hidden/discoverable profiles.
- Do not return email, phone, exact address or private recruiter notes to candidate search.
- Derive acting user ID from verified session, never from request body.
- Admin role cannot be self-assigned.
- Return generic errors; never expose SQL stack traces or secrets.

## SOLID
Separate route, service, repository and policy responsibilities. Keep interfaces small and inject repositories into services where practical.

## Tests
Add tests for unauthorized requests, role checks, hidden profile filtering, duplicate shortlist, interview request state transitions and validation failures. Document any test that cannot be automated.

## Git and agent restrictions
Work only locally. NEVER push, create remote branches, open PRs, merge, change GitHub settings, or commit on behalf of the user. The human developer manages Git.

## Final response
List changed files, endpoints implemented, tests/commands run, environment variables needed, migration dependencies and known issues. Do not claim deployment or GitHub push.
