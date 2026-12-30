# IELTS LAB — STAGE 4 AUDIT & IMPLEMENTATION PLAN
**Date:** 2026-12-28 · **Mode:** READ-ONLY audit + plan. No file modified, nothing applied, nothing committed/pushed/deployed.
**First-hand evidence this session:** `package.json`; all three applied migrations; `src/middleware.ts`; `src/lib/supabase/{config,client,server,middleware,types}.ts`; `src/lib/auth/{guards,student-mapping}.ts`; `src/app/auth/{sign-in/page.tsx,sign-in/actions.ts,sign-in/GitHubSignInButton.tsx,callback/route.ts,sign-out/route.ts}`; `src/app/admin/{page.tsx,actions.ts}`; `src/app/student/layout.tsx`; `src/components/student/StudentRealProviders.tsx`; Settings/Profile baselines; `eslint.config.mjs`; `scripts/stage3b-live-tests.sh`; env var NAMES only; git state; fresh `tsc --noEmit` (exit 0) and ESLint runs. A code-wide search confirmed the ONLY Supabase auth call in the app is `signInWithOAuth({ provider: "github" })`.

---

## 1. WHAT IS ALREADY IMPLEMENTED AND WORKING (preserved — do not duplicate)
| Area | Verified reality |
|---|---|
| Supabase clients | Browser singleton client, cookie-bound server client, middleware client that refreshes tokens; graceful "unconfigured" mode everywhere; open-redirect sanitizer `sanitizeNextPath` |
| Sessions | `@supabase/ssr` HttpOnly cookie sessions; middleware refresh limited to `/student/:path*` and `/admin/:path*` (public site + `/auth/**` intentionally unmatched → no redirect loops possible from middleware) |
| OAuth | GitHub PKCE flow: server action → `/auth/callback` `exchangeCodeForSession` → server-side `getUser()` re-verification → status-based routing (pending/suspended/deep link) |
| Access control | `getAuthContext()` + `requireStudentAccess()` + `requireAdminAccess()` re-verify the JWT and re-read the account row on every request; pending/suspended/active/admin model |
| Admin | Console with approve/suspend/reactivate/role server actions; DB trigger `prevent_self_role_status_change`; `promote_to_admin()` locked to owner/service-role |
| Logout | POST-only `/auth/sign-out`, refresh-token revocation, cookie clearing; GET returns 405 |
| Database | `students` + `student_preferences` with RLS (deliberately NOT forced), sign-up trigger `handle_new_auth_user` (defaults pending/student), private `student-assets` bucket with owner-folder policies — all three migrations applied to `salttyeqdllycpsygstk` (owner-verified) |
| Student app | 15 routes, real profile/preferences persistence via `StudentRealProviders` watchers |
| Quality | `tsc --noEmit` PASS today; ESLint: `src/**` clean |

## 2. PARTIALLY IMPLEMENTED
- Auth surface is GitHub-only; live GitHub sign-in remains NOT VERIFIED (your confirmation) — `scripts/stage3b-live-tests.sh` ready.
- Settings "Account information" section is read-only + sign-out; no password/email/username/phone management (4K).
- Pending/suspended screens exist; bypass-resistance was verified only for the unconfigured-mode redirect matrix (Stage 3B report).
- Callback error copy assumes GitHub ("GitHub did not return…") — must be generalized for multi-provider.

## 3. MISSING (mapped to Stage 4 sub-stages)
4A registration · 4B email/password · 4C username login · 4D Google · 4E Facebook · 4F phone OTP · 4G email-verification flows · 4H forgot/reset password · 4I access-control hardening review · 4J session/route review items · 4K settings security operations · 4M safe `.env.example` + auth docs.

## 4. SECURITY FINDINGS (no action taken — listed for plan approval)
1. **S-1 (carried):** a `.env` copy exists in local git history; no remote configured — rotate that credential before ever adding a remote.
2. **Workspace `.env.example` contains real values** (project URL + publishable key). 4M requires a safe example → plan replaces them with placeholders (publishable values are public-by-design, but the example file must not carry them).
3. **No rate limiting** on any auth surface — required before opening password/OTP/username login.
4. **GitHub is the only public student method** — violates the new policy; must be replaced by the multi-provider UI while preserving the administrator's GitHub access through an unlisted staff route.
5. ESLint: 2 errors + 2 warnings confined to `scripts/gen_commercial_audit_docx.js` (tooling, not shipped code) — propose ignoring `scripts/**` or fixing the file.
6. Next.js server actions provide same-origin enforcement; POST-only logout already CSRF-safe. No CSRF gaps identified beyond what the framework covers; will be re-reviewed in 4J.

## 5. DATABASE CHANGES GENUINELY NECESSARY (additive only — new migration, applied files untouched)
**`supabase/migrations/20261228000001_auth_extension.sql` (draft; validated locally with sqlglot; NOT applied):**
1. `ALTER TABLE students ADD COLUMN` — `username text UNIQUE` + CHECK format `^[a-z0-9_]{3,24}$` (case-insensitive uniqueness via stored-lowercase), `phone text` nullable, `phone_verified boolean default false`, `terms_accepted_at timestamptz` nullable.
2. `CREATE OR REPLACE FUNCTION handle_new_auth_user()` — same behaviour plus provisioning `username`, `phone`, `terms_accepted_at` from sign-up meta-data (still SECURITY DEFINER, still defaults pending/student, still `on conflict do nothing`); a duplicate username at signup aborts atomically with a clear error.
3. `username_available(p_username)` SECURITY DEFINER → boolean (availability only — never exposes emails; executable by anon for the live availability check).
4. `auth_attempt_log` table (identifier hash + coarse IP hash + timestamp, auto-pruned) + `resolve_login_identifier(p_username, p_ip_hash)` SECURITY DEFINER → returns the matching account email **only**, with built-in window rate limiting; **REVOKEd from anon/authenticated, GRANTed to service_role** so it can only be called from our server code — never directly from a browser.
5. Nothing destructive; no existing column/table altered beyond ADD COLUMN; RLS-without-FORCE reasoning preserved.

## 6. EXACT STAGE 4 IMPLEMENTATION PLAN (execution order)
**Design decision to confirm — username login (4C):** Supabase password sign-in accepts email/phone identifiers only; there is no native username login. Honest design: server action receives username+password → server-only service-role call to `resolve_login_identifier` (rate-limited RPC above) → existing anon SSR client `signInWithPassword(email, password)` → generic "Invalid username or password" for every failure path. No custom password store, no plaintext, no email exposure to the browser, no bypass of verification/approval (guards unchanged). The service-role key lives only in a new `src/lib/supabase/admin.ts` marked `server-only`; never in any `NEXT_PUBLIC_` variable or browser bundle. Alternatives considered and rejected: pgcrypto password verification inside Postgres (fragile), synthetic email addresses (hacky). **If you prefer not to introduce the server-only service-role variable, username login must be dropped or deferred — I will not fake it.**

- **Step 1 — Migration draft** (§5) + sqlglot validation + updated `scripts/validate-migrations.py` list. *Not applied.*
- **Step 2 — Shared utilities:** `src/lib/auth/validation.ts` (username normalize/format, password policy, phone E.164), `src/lib/auth/providers.ts` (availability flags from env: `NEXT_PUBLIC_AUTH_GOOGLE_ENABLED` etc., default OFF), `src/lib/supabase/admin.ts` (server-only service-role client).
- **Step 3 — Server actions:** extend `sign-in/actions.ts` (password, username, provider starts for google/facebook/phone), new `register/actions.ts`, `forgot-password/actions.ts`, `reset/actions.ts`, `verify/actions.ts`, `student/settings/actions.ts` (guard-reverified). All failures mapped to generic, non-leaking messages.
- **Step 4 — `/auth/register` (4A):** full name, unique username with live availability, email, password + confirm + visibility toggle, optional phone (+977 available), required consent; server action `signUp` with `emailRedirectTo={origin}/auth/callback`; clear success/failure states; mobile responsive.
- **Step 5 — `/auth/sign-in` rebuild (4B/4C/4D/4E/4F/4L):** email+password form, username+password form, Google/Facebook/Phone buttons — real when flagged configured, otherwise visibly disabled with an honest "provider not configured yet" note; GitHub removed from the public page; links to register/forgot; existing branding/components only.
- **Step 6 — `/auth/staff` (4L, unlisted, noindex):** GitHub + email/password for the administrator so existing admin access survives the public GitHub removal.
- **Step 7 — `/auth/forgot-password`, `/auth/reset` (4H):** request + callback + set-new-password via `updateUser`; expired/invalid handling; honest "email sent" only when the API succeeded.
- **Step 8 — `/auth/verify` + generalized callback (4G):** signup/recovery code types, expired/invalid screens, resend verification, unverified users never reach protected routes (no session exists until confirmation when the dashboard policy is ON).
- **Step 9 — `/auth/phone` (4F):** country selector (+977 default available), E.164 validation, send/verify OTP, 60 s resend countdown + server cooldown, invalid/expired messages; flag-gated; no simulated OTP ever.
- **Step 10 — 4I/4J hardening review:** guards/middleware/cookie behaviour re-verified (pending → cannot enter; suspended → cannot bypass via refresh/storage/another callback; expired sessions → sign-in; direct URL access → guards; open-redirect → existing sanitizer; logout invalidates server-side). Public site untouched.
- **Step 11 — 4K settings:** username update (availability + format), change password, change email (with verification), phone manage (flag-gated), verification status display, sign out; roles/subscription/approval fields remain non-editable; no account deletion without your explicit policy decision.
- **Step 12 — 4M:** safe `.env.example` (names + placeholders only, including server-only `SUPABASE_SERVICE_ROLE_KEY` placeholder and provider flags) + `docs/AUTHENTICATION_SETUP.md` (click-by-click Supabase/Google/Meta/SMS/email-template/redirect-URL configuration, local + production URLs, PowerShell commands).
- **Step 13 — 4N/4O verification:** `tsc` / `eslint` / production build; extended route-matrix script (`scripts/stage4-tests.sh`) for all new pages and error paths; manual test checklist for provider-configured flows (marked BLOCKED until you configure them); browser checks at desktop + mobile; console/log review for secrets; RLS review; clearly separated automated vs real-provider results.
- **Step 14 — Final report** with all 14 required sections (files, routes, methods implemented vs awaiting configuration, DB changes, security checks, real test results, build result, outstanding issues, every manual dashboard action, exact PowerShell commands, exact browser URLs, complete vs awaiting-configuration lists).

**Dependencies:** none — no new npm packages. **No subscription/payment/Gemini work in this stage.** Nothing committed/pushed/deployed.

## 7. DECISIONS I NEED WITH YOUR APPROVAL
1. Approve this plan (or adjust scope/order).
2. Approve the server-only service-role design for username login (otherwise username login is dropped/deferred — stated honestly, not faked).
3. May I sanitize the workspace `.env.example` (placeholders only) as part of 4M?
4. May I add `scripts/**` to the ESLint ignore list (or fix the tooling file) to restore a fully clean lint?

**STOP — awaiting your approval before modifying any file.**
