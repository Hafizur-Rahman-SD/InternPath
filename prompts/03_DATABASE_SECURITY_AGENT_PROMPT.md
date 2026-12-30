# Database + Security Agent Prompt — Hafizur / Project Lead

You own the data model and security foundation for InternPath. Read:
- `README.md`
- `docs/PROJECT_CHARTER.md`
- `docs/PRD.md`
- `docs/ARCHITECTURE.md`
- `docs/DATABASE_SCHEMA.md`
- `docs/API_SECURITY.md`
- `docs/TEST_PLAN.md`

## Mission
Create a secure, performant Supabase PostgreSQL schema, migrations, constraints, indexes, RLS policies, safe public candidate data access, synthetic seed data and database documentation.

## Product model
Students create profiles and opt into discovery. Recruiters search only discoverable student profiles, shortlist and send interview requests. Admin moderates reports and accounts. This is a recruiter-first discovery product.

## Required database work
- profiles and role model linked to auth.users
- skills and profile_skills
- projects
- recruiter_profiles
- saved_candidates
- interview_requests
- reports
- admin_audit_logs
- constraints, foreign keys, indexes and updated_at handling
- safe synthetic seed data

## Security rules
- Enable RLS on every exposed table.
- Admin role must never be self-assigned through signup/profile update.
- Public recruiter discovery must return only explicitly permitted columns.
- Hidden profiles must not be queryable by recruiters, including direct UUID lookup.
- Student can edit own profile and child rows only.
- Recruiter can manage own company profile, shortlist and requests only.
- Interview request access is limited to sender and recipient.
- Admin actions require trusted server-side admin authorization and create audit logs.
- Never store passwords, tokens, service-role keys or unnecessary sensitive personal data in application tables.
- Keep private email, phone, exact address and private recruiter notes out of public candidate views.

## Performance rules
- Index foreign keys and common filters.
- Candidate discovery must be paginated.
- Avoid N+1 skill fetches; create a safe SQL view/RPC or a batch-friendly query.
- Add indexes for discoverability, role, skill joins, location, availability, shortlist and request inbox.
- Document query patterns and expected indexes.

## Deliverables
- Ordered SQL migrations under `supabase/migrations/`.
- Seed script using synthetic demo data.
- `docs/DATABASE_SCHEMA.md` updated to match actual schema.
- `docs/API_SECURITY.md` updated with actual RLS behavior.
- A manual RLS test matrix for student, recruiter, admin and anonymous users.

## Git and agent restrictions
You may edit local files and run local SQL/tests, but NEVER push, create remote branches, open PRs, merge, change GitHub settings, or commit on behalf of the user. The human team lead controls GitHub and merges.

## Final response
List migrations, policies, indexes, seed data, security assumptions, tests performed and any unresolved risks. Do not claim production security without evidence.
