# System Architecture

## 1. Architecture choice
Use a modular monolith in one Next.js App Router application. For a short hackathon this is simpler and faster to deploy than separate frontend and backend services, while keeping clear domain boundaries.

## 2. High-level flow

Browser
  -> Next.js App Router (Server Components for initial reads)
  -> Next.js Route Handlers (mutations and protected REST API)
  -> Auth guard + Zod validation + service layer
  -> Supabase SSR client / PostgreSQL
  -> Supabase Storage for profile images

Vercel hosts the Next.js application. Supabase hosts Auth, PostgreSQL and Storage. GitHub is source control, not hosting.

## 3. Data access rules
- Use Server Components for initial page data when possible.
- Use Route Handlers for mutations, operations requiring explicit HTTP contracts, and client-driven actions.
- Do not call an internal REST endpoint from a Server Component just to reach the same database; call the service layer directly.
- Never use the service-role key in browser code.
- Use cookie-based Supabase SSR clients for authenticated server requests.
- Validate the current user and role on the server for every protected operation.
- RLS remains enabled as a second line of defense.

## 4. Suggested folder structure

src/
  app/
    (marketing)/
      page.tsx
      about/page.tsx
    (auth)/
      login/page.tsx
      signup/page.tsx
    (student)/
      student/profile/page.tsx
      student/requests/page.tsx
    (recruiter)/
      recruiter/discover/page.tsx
      recruiter/shortlist/page.tsx
      recruiter/requests/page.tsx
    admin/
      page.tsx
      users/page.tsx
      reports/page.tsx
    api/v1/
      profiles/route.ts
      candidates/route.ts
      candidates/[id]/route.ts
      shortlists/route.ts
      interview-requests/route.ts
      admin/users/route.ts
      admin/reports/route.ts
      health/route.ts
  components/
    ui/
    layout/
    profile/
    recruiter/
    forms/
  features/
    auth/
    profiles/
    discovery/
    shortlist/
    interview-requests/
    admin/
  lib/
    supabase/
      browser.ts
      server.ts
      middleware.ts
    auth/
    validation/
    http/
    image/
  server/
    repositories/
    services/
    policies/
  types/
  tests/

supabase/
  migrations/
  seed.sql

docs/
  PRD.md
  ARCHITECTURE.md
  DATABASE_SCHEMA.md
  API_SECURITY.md
  WBS.md

## 5. SOLID application
- S: route handlers handle HTTP; services handle use cases; repositories handle data access.
- O: extend feature modules through interfaces rather than rewriting shared logic.
- L: implementations of repositories/services must honour their declared contracts.
- I: keep interfaces small (ProfileRepository, CandidateSearchService, InterviewRequestService).
- D: services depend on repository interfaces, not UI components or Supabase calls scattered throughout pages.

## 6. Image upload
- Accept JPEG, PNG, and WebP only; reject SVG and unexpected MIME types.
- Client-side resize to a maximum 512x512 and compress to WebP (target quality around 0.75; tune visually).
- Enforce maximum upload size after compression (e.g. 300 KB).
- Validate actual file signature/MIME and dimensions server-side where possible.
- Generate random storage object names; never trust user-provided paths.
- Store only the storage path in `profiles.avatar_path`; do not store image binary in PostgreSQL.
- Use public bucket only for intentionally public avatars. Otherwise use private bucket + short-lived signed URLs.
- Remove replaced/deleted files according to a controlled cleanup flow.

## 7. Performance
- Candidate search must be paginated (e.g. 12–20 records).
- Select only columns needed for the card; fetch full profile on detail page.
- Add indexes for visibility, skills/search filters, updated_at and foreign keys.
- Avoid per-candidate queries (N+1); fetch page results and related data in bounded queries or database views/RPC.
- Use server-side filtering and stable sorting.
- Cache only public, non-sensitive data. Never publicly cache private recruiter notes or user-specific results.
- Use query logging locally to inspect repeated queries.
