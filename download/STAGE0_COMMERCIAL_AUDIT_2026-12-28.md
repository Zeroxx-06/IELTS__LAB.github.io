# IELTS LAB — COMMERCIAL TRANSFORMATION READINESS AUDIT (Stage 0)
**Date:** 2026-12-28 · **Method:** READ-ONLY — no source file was modified, no migration applied, nothing committed, pushed or deployed.
**Evidence basis (all first-hand in this session unless marked "report"):** full read of the commercial blueprint (`upload/Pasted Content_1798428224142.txt`, STAGE 0–16 spec, 1,985 lines); all three applied migration files; `src/middleware.ts`; `src/lib/supabase/{config,types}.ts`; `src/lib/auth/guards.ts`; auth routes (`sign-in` page + action, `callback`, admin `actions.ts`); `src/app/student/layout.tsx`; `src/app/admin/page.tsx`; `package.json`, `tsconfig.json`, `next.config.ts`; env var NAMES only (values never printed); git state; all six docs/ stage reports ("report" evidence); fresh `tsc --noEmit` (exit 0) and `eslint` runs.

---

## PART 1 — AUDIT

### A. Current architecture (verified)
| Layer | Reality |
|---|---|
| Framework | Next.js 15.5.31 App Router (Turbopack), React 19.1.0, TypeScript strict, Tailwind v4, framer-motion, lucide-react |
| Backend deps | `@supabase/ssr` 0.12.7 + `@supabase/supabase-js` 2.121.0 + `server-only` — the only backend packages; no AI SDK, no payment SDK, no validation library, no test framework installed |
| Environments | 5 present: public `(site)`, `/auth/**`, `/student/**`, `/admin/**`, Supabase backend |
| Public site | 18 routes + 12 resource articles = 30 content pages (HTTP 200 verified in Stage 2 report; file tree confirmed now) |
| Auth routes | `/auth/sign-in` (GitHub-only), `/auth/callback` (PKCE exchange + status routing), `/auth/sign-out` (POST-only), `/auth/pending`, `/auth/suspended` |
| Student app | `/student` redirect + 14 content pages (dashboard, onboarding, listening, reading, writing, speaking, mock-tests, ai-tutor, learning-centre, planner, analytics, profile, notifications, settings) = 15 routes |
| Admin | Single accounts console (`/admin`): search, approve, suspend, reactivate, role change — all via re-verified server actions |
| Middleware | Session refresh + unauthenticated redirect for `/student/:path*` and `/admin/:path*` only; public site and `/auth/**` intentionally unmatched |
| Authorization model | middleware (session) → server guards `requireStudentAccess` / `requireAdminAccess` (JWT re-verified via `getUser()`, account row re-read) → Postgres RLS as final defence |

### B. Existing completed & verified functionality (preserved — untouched by plan)
1. Stage 1 brand & design system (`--il-*` tokens, 8 logo exports, `/design` showcase) — 0 modifications since acceptance.
2. Stage 2 public website — 30 pages, SEO (sitemap 30 URLs, per-page metadata), responsive, accessible, honest copy.
3. Stage 3 student application — 15 routes, shell/sidebar/search/notifications, dashboard parts A–J, 7-step onboarding; production access gate; no fake scores anywhere.
4. Stage 3B backend — Supabase integration with graceful "unconfigured" mode; GitHub OAuth + PKCE; cookie sessions; pending/active/suspended lifecycle; student/admin roles; 4 admin account actions; persistent profile + preferences + avatar (private `student-assets` bucket); secure logout.
5. Database — migrations `20261225000001/2/3` applied to remote project `salttyeqdllycpsygstk` (owner-verified); static parse PASS (sqlglot).
6. Fresh verification today: `npx tsc --noEmit` **PASS (0 errors)**.

### C. Partially implemented / verification gaps (honest status)
| Item | Status |
|---|---|
| GitHub OAuth live sign-in | Implemented; **NOT VERIFIED live** (owner confirms) — `scripts/stage3b-live-tests.sh` ready |
| Notifications & planner records | Session-local preview state, clearly labelled; no tables yet |
| Onboarding completion | Session-local; persistence deferred |
| Admin console | Accounts only; no metrics, plans, payments, questions, content |
| Analytics / dashboard band estimates | Honest empty states; no data layer |
| Production build | Last verified 52/52 pages (Stage 3B report); not re-run in this read-only audit |
| ESLint | `src/**` clean; 4 findings (2 errors) in `scripts/gen_commercial_audit_docx.js` — tooling script added after Stage 3B, not shipped code |

### D. Missing functionality vs. commercial blueprint (mapped to spec parts)
- **Part 4/5** public: pricing/plans page, refund/cancellation/payment policies, help centre, security info, system status — not built.
- **Part 6** auth: email/password, Google, Facebook, phone OTP, username/password, email verification, password recovery, account linking — **none implemented** (GitHub-only today).
- **Part 8** subscriptions: plans, states, central entitlement service, quotas — none.
- **Part 9** payments: eSewa/Khalti/Fonepay, checkout, server-side verification, webhooks, refunds, invoices — none.
- **Parts 10–17** question bank + 4 exam engines — none (UI shells only).
- **Parts 14/16/18** Gemini evaluation, AI examiner, AI tutor — none (honest "planned" boundaries).
- **Part 19–21** learning-centre data, real analytics, real dashboard records — none.
- **Part 22** full administration — accounts console only.
- **Part 23** email/transactional communications — none.

### E. Database compatibility (exact current schema)
`students` (id uuid PK→auth.users ON DELETE CASCADE, **email text NOT NULL UNIQUE**, display_name, avatar_path, role `account_role('student','admin')` default student, status `account_status('pending','active','suspended')` default pending, exam_type, target_band 4–9 half-band check, target_exam_date, priorities text[] checked, approved_at/by, timestamps) · `student_preferences` (theme, reduced_motion, density, notification_prefs jsonb, daily_goal_minutes, weekly_goal_days) · `is_admin()` SECURITY DEFINER STABLE (created AFTER tables — 42P01 fix preserved) · `handle_new_auth_user` trigger (pending/student defaults) · `prevent_self_role_status_change` trigger · RLS enabled **without FORCE** (deliberate, documented — must not be reintroduced) · policies: select self-or-admin, insert self, update self-or-admin; **no DELETE policy** (service-role only) · `promote_to_admin()` locked to non-authenticated callers · storage `student-assets` owner-folder policies.

**Flagged conflict (blueprint Part 33 asks for this explicitly):** `students.email NOT NULL UNIQUE` assumes every auth.users row has an email. Phone-OTP-first accounts may have no email at signup → additive identity extension (e.g. `usernames` / identity columns) or a new-migration column relaxation is required. **No decision or code change made in this audit.**

### F. Authentication compatibility
Supabase Auth foundation is correct and reusable (`@supabase/ssr`, PKCE callback, status routing, guards). Extension path exists for email/password (Supabase native), Google/Facebook OAuth (same callback, new providers), phone OTP (Supabase phone provider + SMS credits), username/password (needs server-side username→identity resolution with anti-enumeration + rate limiting). GitHub stays available but non-required; admin access preserved via existing role mechanism.

### G. Commercial payment requirements
No payment code exists. Modular provider-adapter architecture required; NPR primary currency; server-calculated amounts only; authoritative server-side verification before any entitlement activation; idempotency + duplicate protection; sandbox-first. Official merchant docs must be researched at implementation time — endpoints not invented here.

### H. Subscription architecture
To be designed in the proposed next stage (below): configurable plans, subscription state machine (pending/active/expired/cancelled/suspended/refunded/payment-failed), central entitlement service enforcing the 7-point server-side check, quota tracking, expiry semantics that preserve historical records.

### I. Security inventory & risks
Present (verified): RLS on both private tables + storage; SECURITY DEFINER helpers; self-role/status-change guard; `promote_to_admin` lockdown; POST-only logout; open-redirect sanitizer; server-side JWT re-verification; no service-role key anywhere in app code.
Risks (open, no action taken): (1) **`.env` copy exists in git history** (initial commit + 2224ea6; Stage 0 finding S-1) — no remote is configured; rotate that credential before ever adding a remote; (2) workspace `.env.example` contains the owner's real (public-by-design) URL + publishable key — publishable keys are not secrets, but the ZIP copy is the sanitized reference; (3) no rate limiting yet (required before opening password/OTP/username auth); (4) admin list hard-capped at 500 rows; (5) lint errors in a tooling script only.

### J. External credentials required (owner-side, later stages — none needed for the proposed next stage)
Supabase auth providers: Google OAuth client, Facebook app, phone/SMS provider credits; transactional email provider; Gemini API key (server-side only); eSewa / Khalti / Fonepay merchant + sandbox credentials; production hosting with server runtime (GitHub Pages explicitly unsuitable per spec Part 27).

### K. Migration risks & strategy
Applied migrations are immutable history — never edited, re-run, or reset. All future schema changes additive in NEW versioned migrations; local static validation (sqlglot) before any apply; RLS-without-FORCE reasoning preserved; no destructive DDL on existing tables without explicit approval.

### L. Updated roadmap status (spec Part 28)
| Spec stage | Status |
|---|---|
| C0 Commercial audit | **This report** |
| C1 Website preservation | Satisfied by accepted Stage 1+2 (verify-only) |
| C2 Commercial architecture | **NOT DONE — proposed next** |
| C3 Authentication (multi-provider) | NOT DONE |
| C4 Student account completion | PARTIAL |
| C5 Nepal payment gateways | NOT DONE |
| C6 Subscription management | NOT DONE |
| C7 Examination engine | NOT DONE (UI shells only) |
| C8 Gemini AI evaluation | NOT DONE (honest boundaries) |
| C9 Learning Centre | PARTIAL (static) |
| C10 Advanced student features | PARTIAL (local-only) |
| C11 Administration | PARTIAL (accounts only) |
| C12 Communication | NOT DONE |
| C13 Security hardening | PARTIAL (strong foundation; rate limiting/audit logs missing) |
| C14 Performance & accessibility | PARTIAL (verified on built surfaces) |
| C15 Production QA / C16 Launch | NOT DONE |

### M. Files likely to require modification in later stages (design-stage candidates only — nothing changed now)
New: commercial migrations, entitlement service (`src/lib/subscription/*`), payment adapters + API routes, auth pages for 5 methods, admin sections, docs set (Part 31 list). Modified later: `src/app/auth/sign-in/**` (add methods), `StudentAccessGate`/guards (subscription layer), `.env.example`, README. Preserved: brand, design tokens, public site, student shell, all accepted routes.

### N. Features that must remain untouched
Brand/logo/typography/tokens; accepted public pages; student shell + 15 routes; onboarding flow; settings/profile UI; design system files; applied migrations; RLS policy semantics; existing database records; PTE LAB (never accessed).

### O. Testing strategy
Per stage: `tsc --noEmit` + `eslint` + production build + HTTP route checks + targeted live tests with real credentials; payments validated only with provider sandbox transactions; OAuth only with real logins; RLS with multiple real accounts; AI only when Gemini returns validated structured output. Statuses reported strictly as PASS / FAIL / PARTIAL / BLOCKED / NOT VERIFIED.

### P. Complexity & external dependencies
Next stage: low–medium, zero external credentials. Later: auth expansion (medium + provider configs), payments (high + merchant accounts + sandbox), exam engine (high, content-heavy), Gemini (medium + API key), administration (high), QA/launch (owner-dependent).

---

## PART 2 — PROPOSED NEXT STAGE (awaiting your approval)

### COMMERCIAL STAGE 2 — COMMERCIAL PRODUCT ARCHITECTURE (design + draft migration; NO application changes, NOTHING applied to remote)

**Why this stage is next:** the spec's own roadmap places architecture design (C2) before auth (C3) and payments (C5/C6); your standing gate — *"Do not implement payment processing or subscription access before the database, authentication and entitlement architecture has been reviewed"* — is satisfied exactly by this stage; it needs zero external credentials; it produces the concrete DDL and contracts that Stages C3–C6 all depend on; and it cannot disturb any accepted work.

**Objectives**
1. Author `docs/COMMERCIAL_ARCHITECTURE.md`: configurable NPR plan model (7-day → annual, prices never hard-coded), subscription state machine, central entitlement service contract (7-point server-side verification), payment lifecycle (order → checkout → provider → authoritative server-side verification → activation; idempotency; duplicate protection; failure/timeout/reconciliation), provider-adapter design for eSewa/Khalti/Fonepay (official-docs research, no invented endpoints), admin role model (student/support/content-editor/finance/admin/super-admin), audit-log design, auth-expansion plan (email/password, Google, Facebook, phone OTP, username/password; GitHub optional; admin access preserved), and the resolution design for the `students.email` vs phone-only conflict.
2. Draft `supabase/migrations/20261226000001_commercial_schema.sql` — additive only: `subscription_plans`, `subscriptions`, `entitlements` (+ usage counters), `payments`, `payment_events`, `invoices`, `refunds`, `coupons`, username/identity extension, `audit_logs` — with indexes, checks, RLS policies; **validated locally with sqlglot; explicitly NOT applied**.
3. Append new variable NAMES (empty values) to `.env.example` (Gemini, eSewa, Khalti, Fonepay, SMTP placeholders).
4. Add `docs/DATABASE_MIGRATIONS.md` documenting applied history + the additive policy.
5. Update README stage table.

**Files involved** — NEW: `docs/COMMERCIAL_ARCHITECTURE.md`, `supabase/migrations/20261226000001_commercial_schema.sql`, `docs/DATABASE_MIGRATIONS.md`. MODIFIED: `.env.example` (append), `README.md` (stage table), optional eslint-ignore for `scripts/` (fixes the 2 tooling lint errors). UNTOUCHED: everything in `src/**`, the three applied migrations, all brand/design files.

**Dependencies:** none (no npm installs; sqlglot already available).

**Verification criteria:** sqlglot PASS on the draft migration; additive-only proof (no ALTER/DELETE on existing tables); architecture checklist mapped 1:1 to spec Parts 6/8/9/22/24/25; `tsc` stays 0 errors; `src` lint stays clean; zero rows changed on the remote database; no commit/push/deploy. Deliverable: stage completion report + the explicit manual decisions I need from you (provider priorities, username approach, SMS/email provider choice).

---

## PART 3 — DECISIONS I NEED FROM YOU (can be answered with stage approval or later)
1. Approve Commercial Stage 2 as proposed, or re-order (e.g. authentication first).
2. Payment priority: eSewa + Fonepay only first (your message) vs. spec's eSewa + Khalti + Fonepay set.
3. Username login approach preference (server-side resolution function vs. email-shadow addresses) — decided in Stage 2 design.
4. Keep the GitHub button as an optional secondary method or remove it from the student sign-in page entirely (admin access is independent of this choice).

**STOP.** Per your workflow and the spec's execution method (Part 29/33): no code written, no migration applied, no commit/push/deploy — awaiting your explicit approval and stage instruction.
