# Database Schema and Data Governance

Use PostgreSQL UUID primary keys. Auth identity is owned by `auth.users`; application tables reference it. Store normalized entities where relationships and access control matter. Use `text[]` for simple skill tags in MVP only if the team agrees to normalize later; for robust filtering and skill analytics, use `skills` and `profile_skills`.

## Tables

### profiles
- id UUID PK references auth.users(id) ON DELETE CASCADE
- role TEXT CHECK role IN ('student','recruiter','admin') — admin assignment must be protected; never trust signup input for admin
- display_name TEXT NOT NULL
- headline TEXT
- bio TEXT
- education_level TEXT
- institution TEXT
- department TEXT
- graduation_year SMALLINT
- location_city TEXT
- availability_status TEXT CHECK IN ('open','not_looking','unavailable')
- work_mode_preference TEXT CHECK IN ('remote','onsite','hybrid','any')
- is_discoverable BOOLEAN NOT NULL DEFAULT false
- avatar_path TEXT
- profile_completeness SMALLINT (computed/recalculated server-side; do not trust client)
- created_at TIMESTAMPTZ
- updated_at TIMESTAMPTZ

### skills
- id UUID PK
- name TEXT UNIQUE NOT NULL
- normalized_name TEXT UNIQUE NOT NULL

### profile_skills
- profile_id UUID FK profiles(id) ON DELETE CASCADE
- skill_id UUID FK skills(id) ON DELETE RESTRICT
- proficiency TEXT CHECK IN ('beginner','intermediate','advanced')
- years_experience NUMERIC(3,1) nullable
- PRIMARY KEY(profile_id, skill_id)

### projects
- id UUID PK
- profile_id UUID FK profiles(id) ON DELETE CASCADE
- title TEXT NOT NULL
- description TEXT
- tech_stack TEXT[]
- project_url TEXT nullable
- sort_order SMALLINT
- created_at TIMESTAMPTZ

### recruiter_profiles
- id UUID PK references profiles(id) ON DELETE CASCADE
- company_name TEXT NOT NULL
- company_website TEXT
- company_description TEXT
- company_logo_path TEXT
- company_location TEXT

### saved_candidates
- recruiter_id UUID FK profiles(id) ON DELETE CASCADE
- candidate_id UUID FK profiles(id) ON DELETE CASCADE
- created_at TIMESTAMPTZ
- PRIMARY KEY(recruiter_id, candidate_id)
- CHECK recruiter_id <> candidate_id

### interview_requests
- id UUID PK
- recruiter_id UUID FK profiles(id) ON DELETE CASCADE
- candidate_id UUID FK profiles(id) ON DELETE CASCADE
- role_title TEXT NOT NULL
- message TEXT NOT NULL
- proposed_time_window TEXT nullable
- status TEXT CHECK IN ('pending','accepted','declined','cancelled')
- created_at TIMESTAMPTZ
- updated_at TIMESTAMPTZ
- CHECK recruiter_id <> candidate_id

### reports
- id UUID PK
- reporter_id UUID FK profiles(id) ON DELETE CASCADE
- target_profile_id UUID FK profiles(id) ON DELETE CASCADE
- reason TEXT NOT NULL
- details TEXT
- status TEXT CHECK IN ('open','reviewing','resolved','dismissed')
- created_at TIMESTAMPTZ
- resolved_at TIMESTAMPTZ nullable

### admin_audit_logs
- id UUID PK
- admin_id UUID FK profiles(id)
- action TEXT NOT NULL
- target_profile_id UUID nullable
- metadata JSONB NOT NULL DEFAULT '{}'
- created_at TIMESTAMPTZ
- append-only; admin-only read

## Essential indexes
- profiles(role, is_discoverable, updated_at DESC)
- profiles(location_city)
- profile_skills(skill_id, profile_id)
- projects(profile_id, sort_order)
- saved_candidates(recruiter_id, created_at DESC)
- interview_requests(candidate_id, status, created_at DESC)
- interview_requests(recruiter_id, status, created_at DESC)
- reports(status, created_at DESC)
- all foreign-key columns not already covered by a suitable index

For full-text candidate search, add a generated `tsvector` column or a carefully maintained search vector over display_name, headline, bio, institution and department. Do not put email, phone or private notes into the search vector.

## Relationship overview
- auth.users 1:1 profiles
- profiles(student) 1:M projects
- profiles(student) M:N skills through profile_skills
- profiles(recruiter) 1:1 recruiter_profiles
- recruiter profiles M:N student profiles through saved_candidates
- recruiter profiles 1:M interview_requests
- student profiles 1:M interview_requests
- profiles 1:M reports as reporter or target

## Query patterns
### Candidate search
- Filter `profiles.is_discoverable = true` and `role = 'student'`.
- Apply skill/location/education/availability filters in SQL.
- Use keyset pagination for large datasets; for MVP, bounded page-number pagination is acceptable with stable sort.
- Return only card fields. Do not return email, private contact details, or private fields.
- Compute skill overlap in one SQL query/RPC or one bounded batch query, not one query per card.

### N+1 prevention
Bad: fetch 20 profiles, then run a separate skills query for each profile.
Good: one candidate page query plus one batched query for all `profile_id IN (...)`, or one SQL view/RPC that returns aggregated public skill names and overlap counts.

## Privacy classification
- Public-to-recruiters only when discoverable: display name, headline, education summary, skills, projects explicitly marked public, city/area, availability.
- Private: email, auth ID, phone, exact address, recruiter notes, private project URLs, CV files.
- Student controls discoverability. Hidden profiles must not appear in recruiter search.
- Do not expose direct storage paths for private files.
