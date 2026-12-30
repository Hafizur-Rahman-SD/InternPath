# Deployment and Release Checklist

## Vercel
1. Connect the fresh GitHub repository to Vercel manually.
2. Select Next.js framework preset.
3. Add environment variables in Vercel project settings.
4. Deploy preview from work branches if desired; production deploy only from `main`.
5. Verify production domain uses HTTPS.
6. Test signup, login, profile edit, candidate search, shortlist and interview request in production.

## Supabase
1. Create project and keep database region close to primary users where possible.
2. Apply SQL migrations in order.
3. Enable RLS on every user-facing table.
4. Configure Auth redirect URLs for local and Vercel domains.
5. Configure Storage bucket and policies.
6. Insert only synthetic demo seed data.
7. Confirm no service-role key appears in browser bundle or public repository.

## Environment variables
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` (or current publishable key naming used by the project)
- `SUPABASE_SERVICE_ROLE_KEY` (server-only, only if absolutely required)
- `NEXT_PUBLIC_APP_URL`

Prefer user-scoped SSR client + RLS. Avoid service-role access in ordinary user workflows.

## Supabase free plan activity
Free projects can be paused after a week of low activity. Supabase says a few genuine database requests each day are typically enough, but not guaranteed. If needed, schedule a daily minimal health query against a dedicated health/heartbeat row/table. Do not create fake user data or heavy artificial traffic. A paid plan is the reliable option for production continuity.

## Release gate
- [ ] Production environment variables correct.
- [ ] Auth callback URLs correct.
- [ ] Database migrations applied.
- [ ] RLS verified with student, recruiter and admin test accounts.
- [ ] Demo seed data labelled.
- [ ] Mobile and desktop smoke test complete.
- [ ] 404/500 states acceptable.
- [ ] Public docs do not expose credentials.
- [ ] Final commit ID recorded and matches deployed code.
- [ ] Demo video max 3 minutes.
