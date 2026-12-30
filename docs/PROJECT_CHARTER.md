# Project Charter — InternPath

## 1. Project identity
- Name: InternPath
- Tagline: From Campus to Career
- Product type: Recruiter-first student talent discovery platform
- Domain: SDG 8 — Decent Work and Economic Growth
- Proposed UN target: Target 8.6 — reduce the proportion of youth not in employment, education or training.
- Team size: 3
- Hackathon delivery goal: working, deployed MVP; not a production-scale recruitment system.

## 2. Vision
Make it easier for recruiters to discover emerging talent and for students to present their skills, education, projects, and career interests in one controlled professional profile.

## 3. Primary users
### Student / Candidate
Creates a profile, adds skills and projects, uploads an optional compressed profile image, controls discoverability, and can receive recruiter interest or interview requests.

### Recruiter
Creates a company/recruiter profile, searches public/discoverable candidate profiles, filters by skills/education/availability, views permitted profile details, saves candidates, and sends interview requests.

### Admin
Manages reported users/content, can suspend accounts or hide inappropriate profiles, and views basic platform metrics. Admin access must be granted server-side, never by a user-editable role field.

## 4. Problem statement
Students often struggle to make their skills and project experience visible to employers. Recruiters may have difficulty finding suitable entry-level candidates through fragmented channels. InternPath provides a structured, consent-based discovery workflow.

## 5. Success criteria for MVP
- A student can register, create/edit a profile, add skills/projects, and set discoverability.
- A recruiter can register, create a company profile, search/filter discoverable students, view permitted details, shortlist, and send an interview request.
- A student can view, accept, or decline an interview request.
- Admin can list users/reports and suspend or restore an account through protected admin operations.
- Core data is stored in Supabase PostgreSQL, with RLS and server-side authorization.
- App is responsive, deployed on Vercel, and has no critical console/runtime errors.
- Demo records are synthetic and explicitly labelled.

## 6. Non-goals for hackathon MVP
- Payment, payroll, contract signing, background checks, real-time chat, video calls, AI resume parsing, AI ranking, automated hiring decisions, or guaranteed job placement.
- Do not store national ID, home address, personal phone number, or other sensitive personal data for the demo.
- No public exposure of private email, phone, CV files, or recruiter notes.

## 7. Product principles
1. Consent-first visibility.
2. Explainable skill matching, not opaque AI scoring.
3. Minimal personal data collection.
4. Fast search and predictable page performance.
5. Accessibility and responsive design.
6. Clear distinction between demo data and verified real-world outcomes.

## 8. Constraints and assumptions
- Three-person team, intermediate coding level.
- Next.js + TypeScript + Tailwind + shadcn/ui + Heroicons.
- Supabase Auth, PostgreSQL, Storage.
- Vercel hosting.
- Time-boxed hackathon: prioritize reliable core workflows over feature count.
