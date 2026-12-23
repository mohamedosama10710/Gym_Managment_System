# Gym Management System

## Stack & Architecture
- **Framework**: Next.js 16.5 App Router
- **Language**: TypeScript strict mode
- **ORM**: Drizzle ORM with PostgreSQL
- **Caching**: Redis via Docker Compose
- **Styling**: Tailwind CSS 4.3

## Git Workflow
- Always work on `feat/*` branches
- **NEVER** commit, push, or merge directly to `main`
- Create a branch per feature: `git checkout -b feat/description`
- Open PR for review, then merge after approval

## Quality Gates
- Run and pass `pnpm lint` before declaring any task complete
- Run and pass `pnpm typecheck` (TypeScript strict)
- Run and pass `pnpm test` before declaring any task complete
- Command: `pnpm verify` (runs lint + typecheck + test)

## Security Baselines

### Server-side RBAC
Enforced in Server Actions, Route Handlers, and data-access helpers.
- **ADMIN**: Full access (users, members, trainers, system settings)
- **TRAINER**: Access only to assigned members and their bookings
- **MEMBER**: Access only to own bookings, invoices, and profile

**Never rely on UI gating** — all access control must be server-enforced.

### Zod Validation
- All external inputs (form data, query params, URL params, JSON payloads)
- All mutations and API route inputs
- Schema defined per endpoint, validated before any business logic

### IDOR Prevention
Scope every read/write by authenticated `userId` / `gymId` and verify ownership/assignment:
- Trainers only access members assigned to them
- Members only access their own bookings and invoices
- All Drizzle queries must include `userId` and/or `gymId` filters
- Never trust client-side IDs — always verify ownership on server

---
Generated for Gym Management System (Next.js 16.5, TypeScript, Drizzle, Redis Docker Compose)