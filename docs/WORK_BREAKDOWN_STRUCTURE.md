# Work Breakdown Structure (WBS) and 24 Milestones

This is a 24-milestone checklist, not a promise that every optional item must be completed. P0 features take precedence.

| # | Milestone | Output | Owner |
|---|---|---|---|
| 01 | Confirm product scope and SDG target | Approved MVP | Hafizur |
| 02 | Create fresh GitHub repo and branch protection plan | Repo + branches | Hafizur |
| 03 | Initialize Next.js TypeScript app | Running app | Fahad |
| 04 | Install Tailwind, shadcn/ui, Heroicons, Zod | UI foundation | Mahmudur |
| 05 | Create Supabase project and environment variables | Connected project | Hafizur |
| 06 | Create database schema and migrations | Tables + indexes | Hafizur |
| 07 | Enable RLS and write policies | Secure DB baseline | Hafizur |
| 08 | Configure Supabase Auth SSR | Login/session | Fahad |
| 09 | Implement role-aware onboarding | Student/recruiter onboarding | Fahad |
| 10 | Build app shell, navigation, design tokens | Shared layout | Mahmudur |
| 11 | Build student profile editor | Profile CRUD UI | Mahmudur |
| 12 | Build recruiter/company profile | Recruiter UI | Mahmudur |
| 13 | Build candidate discovery/search UI | Search experience | Mahmudur |
| 14 | Implement profile and project CRUD services | Profile APIs | Fahad |
| 15 | Implement recruiter search endpoint | Search API | Fahad |
| 16 | Implement shortlist operations | Save/unsave | Fahad |
| 17 | Implement interview request lifecycle | Request workflow | Fahad |
| 18 | Implement skill overlap + readiness logic | Explainable indicators | Mahmudur + Fahad |
| 19 | Implement admin-only moderation | Admin CRUD | Hafizur + Fahad |
| 20 | Integrate all modules on local environment | End-to-end MVP | All |
| 21 | Run feature, security, responsive, and performance tests | Test report | All |
| 22 | Fix critical bugs and verify RLS with multiple users | Release candidate | All |
| 23 | Deploy to Vercel and verify production env | Live HTTPS app | Fahad + Hafizur |
| 24 | Complete docs, demo data, video, final commit review | Submission-ready | Hafizur + All |

## Recommended sequence
**Database contract + auth foundation first (milestones 05–09), then parallel frontend and backend.** Do not build the entire backend before frontend or vice versa. Agree on schema, types, routes, and response contracts first; then parallelize.

## Testing rule
Do not wait until every feature is finished to test everything. Each feature owner must run a small local smoke test after each feature. The whole team performs the combined end-to-end test at milestone 21.
