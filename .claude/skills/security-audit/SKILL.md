# Security Audit Skill

**Trigger**: Reviewing auth, Server Actions, API routes, Drizzle queries, or Redis usage.

## Instructions

Audit for the following categories, ranked by severity:

### 1. Missing RBAC Checks
- Server Actions without role verification
- API routes bypassing role middleware
- Data access helpers without userId/gymId scoping
- **Severity**: Critical - cross-tenant data access

### 2. Unvalidated Payloads
- Missing Zod schema validation on form inputs
- API routes accepting raw JSON without schema
- Query params not validated
- **Severity**: High - injection/integrity risks

### 3. IDOR / Cross-Tenant Leaks
- Drizzle queries missing userId/gymId filters
- Route params used directly without ownership check
- Server Actions using only session-verified IDs
- **Severity**: Critical - anyone can access any resource

### 4. Raw SQL / Secrets Exposure
- Raw SQL strings with user input
- Database credentials in environment or code
- Error messages exposing schema details
- **Severity**: High - data breach risk

### 5. Redis Key-Namespace / Cache-Poisoning
- Missing key prefix/namespacing
- Unvalidated cache keys allowing injection
- TTL misconfiguration
- **Severity**: Medium - cache poisoning potential

## Output Format

Rank findings by severity (Critical > High > Medium):

```
# Security Audit Findings

## Critical
- **File**: `src/app/...`
  - **Issue**: <description>
  - **Line**: <line-number>
  - **Fix**: <concrete fix>
  - **Impact**: Cross-tenant data access

## High
- **File**: `src/app/...`
  - **Issue**: <description>
  - **Line**: <line-number>
  - **Fix**: <concrete fix>
  - **Impact**: Injection/integrity risk

## Medium
- **File**: `src/app/...`
  - **Issue**: <description>
  - **Line**: <line-number>
  - **Fix**: <concrete fix>
  - **Impact**: Cache poisoning risk
```

## Checklist
- [ ] All Server Actions have RBAC checks at top
- [ ] All API routes use Zod validation
- [ ] All Drizzle queries scoped by userId/gymId
- [ ] No raw SQL with user input
- [ ] Redis keys namespaced with app prefix
- [ ] No secrets in code or error messages
- [ ] All route params validated against schemas
- [ ] Error messages sanitized (no stack traces)
