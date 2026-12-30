# Product Requirements Document (PRD)

## 1. Product summary
InternPath is a recruiter-first talent discovery platform. Students publish a professional profile with explicit visibility controls. Recruiters discover suitable candidates using structured filters and an explainable skills overlap indicator.

## 2. Personas and jobs-to-be-done
### Student
"When a recruiter needs an intern, I want my skills, education and projects to be discoverable so that I can be considered without repeatedly applying to scattered posts."

### Recruiter
"When my company needs an intern, I want to find candidates by relevant skills, education, availability and interests, then shortlist and contact them."

### Admin
"When content or accounts are reported, I need a protected way to review and moderate them."

## 3. Functional requirements

### Student
- FR-S1: Sign up/sign in using Supabase Auth.
- FR-S2: Select account type during onboarding; role changes require controlled server-side process.
- FR-S3: Create/edit profile: display name, headline, education, department, graduation year, location at city/area granularity, bio, interests, skills, availability.
- FR-S4: Add portfolio/project entries with title, description, tech stack, optional public URL.
- FR-S5: Upload optional profile image; compress before upload and validate on server.
- FR-S6: Set profile visibility: discoverable or hidden.
- FR-S7: View recruiter interview requests and accept/decline.
- FR-S8: See who has expressed interest only where permitted by product rules.

### Recruiter
- FR-R1: Create recruiter profile and company profile.
- FR-R2: Search only discoverable candidate profiles.
- FR-R3: Filter by skills, education, department, graduation year, location, availability.
- FR-R4: Sort by recently updated, profile completeness, or skill overlap; avoid implying objective candidate quality.
- FR-R5: View public candidate profile fields only.
- FR-R6: Save/unsave candidates to a private shortlist.
- FR-R7: Send an interview request with role title, message, and proposed time window.
- FR-R8: View sent requests and their statuses.

### Admin
- FR-A1: Admin-only dashboard and server-side authorization.
- FR-A2: List users with pagination and search.
- FR-A3: Suspend/restore accounts or hide profiles.
- FR-A4: Review reports and mark them resolved.
- FR-A5: View aggregate counts, not unnecessary private user content.
- FR-A6: Record moderation actions in an audit log.

### Platform
- FR-P1: All forms validated with Zod on the server.
- FR-P2: Search/filter is paginated and indexed.
- FR-P3: API responses use consistent envelopes and HTTP status codes.
- FR-P4: User-facing loading, empty, success and error states.
- FR-P5: Accessible keyboard navigation and responsive layouts.

## 4. Unique product features
1. **Recruiter Discovery Mode:** candidates are searchable only when they opt in.
2. **Explainable Skill Overlap:** show matched and missing skills; never call it AI.
3. **Profile Readiness Meter:** deterministic completeness checklist (skills, education, projects, bio, availability).
4. **Opportunity Signal:** student can mark "open to internship" and preferred work mode.
5. **Privacy Preview:** student can preview exactly what recruiters can see.
6. **Recruiter Shortlist + Interview Request:** converts discovery into a clear action.

## 5. MVP priorities
### P0 — must work
- Authentication and role-aware onboarding
- Student profile CRUD and visibility setting
- Recruiter/company profile
- Candidate search/filter/pagination
- Candidate profile view with field-level privacy
- Shortlist
- Interview request create/list/accept/decline
- Admin moderation basics
- RLS, server authorization, deployment

### P1 — if time remains
- Profile completeness meter
- Skill overlap indicator
- Profile image compression
- Report profile flow
- Basic dashboard metrics

### P2 — later
- Email notifications, CV upload, chat, advanced analytics, AI-assisted profile suggestions.

## 6. Non-functional requirements
- Security: least privilege, RLS, server-side role checks, input validation, rate limiting for sensitive endpoints.
- Performance: indexed filters, pagination, selected columns only, no N+1 queries.
- Reliability: meaningful errors, loading states, graceful empty states.
- Privacy: explicit discoverability consent and data minimization.
- Maintainability: SOLID-oriented modules, typed contracts, small components, clear service boundaries.

## 7. Acceptance criteria
A demo is considered functional only if the team can demonstrate:
1. Student creates profile and opts into discovery.
2. Recruiter searches by a skill and finds the student.
3. Recruiter opens the permitted profile and sees skill overlap.
4. Recruiter shortlists and sends an interview request.
5. Student sees and responds to the request.
6. Admin can moderate a reported profile using protected admin controls.
7. Hidden profile is absent from recruiter search.
