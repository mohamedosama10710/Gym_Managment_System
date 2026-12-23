# Feature Handoff Skill

**Trigger**: End of a feature session or before opening a PR.

## Instructions

1. **Summarize Completed Changes**
   - List the main files/components added or modified
   - Note any new routes, Server Actions, or database schemas
   - Include migration notes if DB changes occurred

2. **Manual Test Checklists per Role**

   ### ADMIN
   - [ ] Can access user management page
   - [ ] Can create/edit/delete users
   - [ ] Can assign trainers to members
   - [ ] RBAC denied for non-admin routes
   - [ ] Redis cache cleared after user changes

   ### TRAINER
   - [ ] Can view assigned members only
   - [ ] Can create/edit bookings for assigned members
   - [ ] Cannot access members not assigned
   - [ ] Can view own schedule
   - [ ] RBAC denied for trainer-only restricted areas

   ### MEMBER
   - [ ] Can view own profile
   - [ ] Can create bookings (own only)
   - [ ] Can view own invoices
   - [ ] Cannot view other members' data
   - [ ] RBAC denied for member-restricted areas

3. **Edge Cases**
   - Auth failures (invalid token, expired session)
   - Redis cache invalidation after mutations
   - DB migration compatibility
   - Form validation edge cases
   - Redirect loops on unauthenticated access

4. **Remaining Risks / Env Changes**
   - List any known limitations or pending config
   - Environment variables needed
   - Docker Compose services to start

5. **Append/Update `docs/handoff.md`**
   - Add this summary to the shared handoff doc
   - Keep it concise but complete
   - Reference the feature branch name

## Output Format

```
# Feature: <feature-name>

## Changes
- <summary of changes>

## Test Checklists
### ADMIN
- <checklist items>

### TRAINER
- <checklist items>

### MEMBER
- <checklist items>

## Edge Cases
- <edge case descriptions>

## Risks / Env Changes
- <risks and environment notes>

## Handoff
- Branch: <branch-name>
- PR: <pending-pr-url>

