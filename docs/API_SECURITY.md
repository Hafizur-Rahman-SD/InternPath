# API Design, Authorization and Security

## 1. REST API decision
Use Next.js Route Handlers under `/api/v1`. REST is a good fit for explicit resource operations, browser clients, automated tests and predictable HTTP status codes. Use server-side service functions directly from Server Components for page reads to avoid an unnecessary internal HTTP round-trip.

## 2. API conventions
- JSON request and response.
- Validate every body, query parameter and path parameter with Zod.
- Use `401` unauthenticated, `403` forbidden, `404` not found, `409` conflict, `422` validation failure, `429` rate limited, `500` unexpected error.
- Standard response: `{ "data": ..., "error": null, "meta": ... }`.
- Never return stack traces, SQL errors, secrets or internal identifiers unnecessarily.
- Add pagination: `limit` capped at 20 or 50 and `cursor`/`page`.
- Add request IDs to logs, not personal data.

## 3. Endpoint contract

### Profile
- GET `/api/v1/profiles/me`
- PATCH `/api/v1/profiles/me`
- POST `/api/v1/profiles/me/avatar`
- DELETE `/api/v1/profiles/me/avatar`

### Recruiter discovery
- GET `/api/v1/candidates?skill=typescript&location=dhaka&availability=open&limit=12&cursor=...`
- GET `/api/v1/candidates/:id`
- POST `/api/v1/shortlists` — body `{ candidateId }`
- DELETE `/api/v1/shortlists/:candidateId`

### Interview requests
- POST `/api/v1/interview-requests`
- GET `/api/v1/interview-requests?as=received|sent`
- PATCH `/api/v1/interview-requests/:id` — candidate accepts/declines; recruiter may cancel own pending request.

### Admin
- GET `/api/v1/admin/users`
- PATCH `/api/v1/admin/users/:id/status`
- GET `/api/v1/admin/reports`
- PATCH `/api/v1/admin/reports/:id`
- GET `/api/v1/admin/audit-logs`

## 4. Authentication and authorization
- Use Supabase Auth with `@supabase/ssr` cookie-based sessions for Next.js App Router.
- Create separate browser and server Supabase clients.
- Verify the authenticated user on the server for every protected route.
- Check role and resource ownership in the service layer.
- RLS must independently enforce row-level access.
- Admin role must be assigned only by a trusted server-side process/SQL migration, not by public signup or profile update.
- Do not trust role, user ID, recruiter ID or ownership values sent by the browser; derive identity from the verified session.

## 5. RLS policy intent
- profiles: user may update own profile; recruiter can select only discoverable student profiles and only public fields through a safe view/RPC.
- profile_skills/projects: owner manages own rows; recruiter reads only public child rows belonging to discoverable profiles.
- recruiter_profiles: recruiter owner manages own company profile.
- saved_candidates: only owning recruiter can read/create/delete their shortlist.
- interview_requests: recruiter sender and candidate recipient can read; sender creates; candidate can accept/decline; sender can cancel pending request.
- reports: reporter can create/read own reports; admins manage all.
- admin_audit_logs: admins only; insert via protected admin operation.

Prefer a `public_candidate_profiles` view or security-definer RPC with careful fixed `search_path` and restricted execute grants to avoid accidental private-column exposure.

## 6. Security checklist
- No service-role key in client bundles, source code or Git.
- Use environment variables in local and Vercel settings.
- CORS is not an authorization system; same-origin app should avoid broad CORS.
- Add rate limits to login-sensitive, candidate-search, interview-request and report endpoints.
- Limit request body size and upload size.
- Check MIME, file signature, dimensions and image decode; reject SVG.
- Use random storage object names and safe bucket policies.
- Avoid open redirects; validate external project URLs.
- Escape/render user-generated text safely; do not inject raw HTML.
- Use CSRF protections appropriate to cookie-authenticated mutations; validate origin and use secure SameSite cookies.
- Log security events without logging tokens, passwords, private contact data or full request bodies.
- Use generic auth error messages to reduce account enumeration.
- Keep dependencies updated and document versions.
- Never put admin credentials in demo video or public documentation.

## 7. Admin CRUD boundaries
Admin can manage users, reports, and visibility/moderation state. Admin cannot silently rewrite student skill claims or recruiter notes. Every moderation action must create an audit log. Protect admin routes in both server code and database policies.

## 8. Image compression
Compress in browser before upload (resize max 512x512, WebP preferred). Validate again server-side. Store image in Supabase Storage, not PostgreSQL. Keep avatar metadata/path in the profile row. Set a strict maximum compressed file size. Never trust the original filename or MIME header alone.

## 9. Supabase free-project activity
Free projects may be paused after a week of low database activity. A scheduled health check that performs a real, minimal database query can help generate activity, but it is not a guarantee. A few genuine database requests each day are typically enough according to Supabase's current guidance. For a relied-upon production app, use a paid plan rather than depending on keep-alive pings.
