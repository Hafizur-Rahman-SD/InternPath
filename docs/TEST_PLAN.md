# Test Plan

## Test accounts
Use synthetic demo accounts:
- Student A: discoverable, skills TypeScript/React/CSS.
- Student B: hidden profile, skills Python/SQL.
- Recruiter A: can search and shortlist.
- Admin A: server-provisioned admin role only.

Do not use real phone numbers, national IDs, private user data or real CVs.

## Functional tests
1. Student signup and login.
2. Student creates profile and skills.
3. Student toggles discoverability off; recruiter search must not return them.
4. Student toggles discoverability on; recruiter can find them.
5. Recruiter filters by skill, location and availability.
6. Recruiter opens profile and sees only permitted fields.
7. Recruiter saves and unsaves candidate.
8. Recruiter sends interview request.
9. Student accepts or declines.
10. Recruiter cannot update another recruiter's request.
11. Student cannot access another student's private profile data.
12. Non-admin cannot call admin endpoints.
13. Admin action writes audit log.
14. Invalid input returns 422.
15. Duplicate shortlist or invalid state transition handled safely.

## Security tests
- Anonymous request to protected endpoints returns 401.
- Student attempting recruiter/admin endpoint returns 403.
- Recruiter cannot access hidden profile by guessing UUID.
- User cannot change role to admin through profile update.
- RLS is tested using separate user sessions, not only service role.
- Upload rejects oversized and unsupported files.
- No secret appears in browser build or Git history.

## Performance tests
- Candidate search returns bounded page size.
- Inspect query count for candidate cards; no one-query-per-card pattern.
- Verify indexes with representative filters.
- Avoid selecting all columns.
- Test slow network loading and empty results.

## UI tests
- Mobile width and desktop width.
- Keyboard navigation and visible focus.
- Form errors, loading, success, empty and failure states.
- Long names, missing avatar, no skills, no projects.

## Release rule
Fix all critical security and core workflow bugs before spending time on optional polish.
