# IELTS LAB — STAGE 0 AUDIT REPORT
**Complete Project Inspection, Audit & Architecture Report**
Audit date: 2026-12-24 · Auditor role: senior software architect / full-stack / UI-UX / DB / security / PM
Mode: READ-ONLY. Zero project files were modified, created, renamed or deleted. No dependencies installed. No commits.

---

## 1. PROJECT SUMMARY

IELTS LAB is intended to be an independent, premium, AI-powered IELTS Academic & General Training preparation platform (public site, student app, 4 exam engines, mock tests, Gemini tutor, learning centre, planner, analytics, admin).

**VERIFIED FACT:** The workspace at `/home/z/my-project/` is a **greenfield/empty repository**. There is no application code, no framework, no configuration, no assets, and no database setup. Nothing yet exists to preserve or migrate. The only contents are environment scaffolding for the development agent itself (a `.env`, a `.gitignore`, an `upload/` with the stage prompts, a `download/` placeholder, and a git-ignored `skills/` directory of agent tooling that is **not** part of IELTS LAB).

**VERIFIED FACT:** One stage-prompt document was committed: `upload/Pasted Content_1798087742759.txt` (2,099 lines) containing the Stage 0 + Stage 1 prompts used for this audit.

**Implication:** Stage 0's "preserve existing functionality" duty is trivially satisfied — the only things to preserve are the git history, the `.env` file (never read, never deleted), and the stage-prompt document. The real work of Stage 0 becomes the **architecture decision and roadmap**, presented in sections 12–16.

---

## 2. ACTUAL TECHNOLOGY STACK (as inspected — not assumed)

### 2.1 What the project itself contains

| Layer | Finding | Evidence |
|---|---|---|
| Frontend framework | **NONE INSTALLED** | `find` for `package.json`, `next.config.*`, `*.tsx/jsx` across the whole tree → 0 matches |
| Programming language | **NONE** (no TS/JS/Python source anywhere) | same search, exit empty |
| UI library | **NONE** | no `package.json`, no `node_modules/` |
| Animation library | **NONE** | — |
| Icon library | **NONE** | — |
| Styling system | **NONE** (no CSS/Tailwind files) | `find` for `*.css`, `tailwind.config.*` → 0 matches |
| Package manager | **NONE IN USE** (no lockfile) | tree inspection |
| State management | **NONE** | — |
| Routing | **NONE** | no `app/`, `pages/`, `src/` |
| Backend framework | **NONE** | — |
| Database | **NO DATABASE CONNECTED.** `.env` defines a variable named `DATABASE_URL` (name only — value deliberately never read or printed) | `grep -oE '^[A-Za-z_][A-Za-z0-9_]*' .env` → `DATABASE_URL`; `wc -c .env` → 50 bytes |
| Authentication | **NONE** | no code |
| AI integration | **NONE** | no code, no SDK |
| Testing framework | **NONE** | no test runner config, no test files |
| Deployment config | **NONE** (no Vercel/Docker/CI files) | tree inspection |

### 2.2 Sandbox runtime capability (VERIFIED, read-only checks)

| Tool | Version | Path |
|---|---|---|
| Node.js | **v24.23.0** | /usr/bin/node |
| npm | **11.21.3** | /usr/bin/npm |
| bun | present | /usr/local/bin/bun |
| Python 3 | present (venv) | /home/z/.venv/bin/python3 |

Node 24 comfortably satisfies the requirements of Next.js 15+, Tailwind v4 and every dependency recommended in section 12. No installs were performed.

---

## 3. FILESYSTEM OVERVIEW (complete, verified)

```
/home/z/my-project/                ← git repo root, branch: main
├── .env                           ← 50 bytes; 1 variable: DATABASE_URL (value never read)
├── .gitignore                     ← 2 lines: skills/  node_modules/   (does NOT ignore .env)
├── .git/                          ← 2 commits, no remote configured
├── download/
│   └── README.md                  ← 1 line placeholder ("Here are all the generated files.")
├── skills/                        ← 19 directories of DEVELOPMENT-AGENT tooling
│   │                                (ASR, LLM, TTS, VLM, agent-browser, charts, docx,
│   │                                 fullstack-dev, image-edit, image-generation, …)
│   └── git-ignored; NOT project source code; must not ship with IELTS LAB
└── upload/
    └── Pasted Content_1798087742759.txt   ← Stage 0 + Stage 1 prompts (tracked)
```

**Directories from the audit checklist that DO NOT exist:** `public/`, `src/`, `app/`, `components/`, `features/`, `lib/`, `styles/`, `supabase/`, `tests/`.

**Config files that DO NOT exist:** `package.json`, `tsconfig.json`, Tailwind config, Next.js config, ESLint config, lockfile, CI/deployment files.

### Git state (VERIFIED)
- Branch: `main` (only branch). **No remote** — nothing is pushed anywhere.
- Commit 1 `fe03cb6` "Initial commit": added `.env`, `.gitignore`, `download/README.md`.
- Commit 2 `756c905`: added `upload/Pasted Content_1798087742759.txt`.
- Working tree: **clean — 0 modified files** (`git status --porcelain | wc -l` → 0). Stage 0 changed nothing.

---

## 4. EXISTING FUNCTIONALITY

Only repository housekeeping exists:
1. **Git history** (2 commits) — VERIFIED, working.
2. **Stage-prompt document** in `upload/` — VERIFIED, tracked.
3. **A `DATABASE_URL` reference in `.env`** — VERIFIED present; its value was never read, so whether it points to a live database is **NOT VERIFIED** (no connection was attempted, per Stage 0 rules).

**No IELTS LAB functionality of any kind exists yet.**

---

## 5. MISSING FUNCTIONALITY (complete feature audit — Category 4)

Classification key: COMPLETE / PARTIALLY COMPLETE / NOT IMPLEMENTED / BROKEN / BLOCKED / NOT VERIFIED.
Evidence baseline: full filesystem search shows zero source files (`git ls-files` lists only the 4 files above).

| # | Feature area | Status | Current implementation | Dependencies | Recommended work (later stages) |
|---|---|---|---|---|---|
| A | Public website | NOT IMPLEMENTED | none | Stage 2 | build after design system |
| B | Branding & visual identity | NOT IMPLEMENTED | none | Stage 1 | full identity + design system |
| C | Student dashboard | NOT IMPLEMENTED | none | auth (S4) | — |
| D | Authentication | NOT IMPLEMENTED | none (env hint only) | Supabase Auth | GitHub OAuth in Stage 4 |
| E | User profile | NOT IMPLEMENTED | none | auth | — |
| F | Listening exam | NOT IMPLEMENTED | none | audio assets + player | Stage 7 |
| G | Reading exam | NOT IMPLEMENTED | none | question engine | Stage 6 |
| H | Writing exam | NOT IMPLEMENTED | none | editor + AI scoring | Stage 8 |
| I | Speaking exam | NOT IMPLEMENTED | none | recorder + AI scoring | Stage 9 |
| J | Mock examinations | NOT IMPLEMENTED | none | all four engines | Stage 10 |
| K | Question bank | NOT IMPLEMENTED | none | DB schema | Stage 5 |
| L | Gemini AI tutor | NOT IMPLEMENTED | none | Gemini API, server routes | Stage 11 |
| M | Vocabulary centre | NOT IMPLEMENTED | none | DB | Stage 12 |
| N | Grammar centre | NOT IMPLEMENTED | none | DB | Stage 12 |
| O | Flashcards | NOT IMPLEMENTED | none | DB | Stage 12 |
| P | Study planner | NOT IMPLEMENTED | none | DB | Stage 13 |
| Q | Performance analytics | NOT IMPLEMENTED | none | attempt data | Stage 13 |
| R | Notifications | NOT IMPLEMENTED | none | DB | later |
| S | Admin dashboard | NOT IMPLEMENTED | none | RBAC | Stage 14 |
| T | Backend & database | NOT IMPLEMENTED | `DATABASE_URL` name present; no schema, no migrations, no connection verified | Supabase | Stage 4 |
| U | Security | **1 FINDING** | `.env` tracked in git (see §10) | — | fix when permitted |
| V | Responsive design | NOT IMPLEMENTED | none | design system | Stage 1 foundation |

Summary: 0 COMPLETE · 0 PARTIALLY COMPLETE · **21 NOT IMPLEMENTED** · 0 BROKEN · 0 BLOCKED · 1 NOT VERIFIED (the `.env` database reference).

**Duplicate / unused / broken-import scan (Category 3): not applicable — no code exists, therefore no duplicate components, no unused components, no broken imports, no dead code, and no hardcoded content can exist.**

---

## 6. BROKEN FUNCTIONALITY

**None.** Nothing exists that can break. The working tree is clean and all tracked files are intact.

---

## 7. UI AND DESIGN AUDIT (Category 5)

- **Logo:** none exists. **Color palette:** none defined. **Fonts:** none loaded. **Navigation/layout/buttons/cards/forms:** none exist. **Animations:** none. **Iconography:** none. **Responsiveness:** not applicable. **Accessibility:** not applicable. **Loading/error states:** not applicable.
- Everything in this category is **NOT IMPLEMENTED**; nothing is reusable, so Stage 1 designs from a clean slate with no redesign debt.
- **Proposed design direction (recommendation only — not implemented):** "IELTS LAB — The Precision Learning Studio": premium editorial layouts, refined typography, midnight navy `#0B1020` + soft white surfaces, electric violet `#8067FF` interaction accent, champagne gold `#D4AF67` used sparingly, selective glass surfaces, restrained motion.

---

## 8. BACKEND AND DATABASE AUDIT (Category 6)

| Check | Result |
|---|---|
| Database connection | Not present / not attempted (forbidden by Stage 0). A `DATABASE_URL` variable name exists in `.env`. |
| Schema / tables | None. No migrations, no `supabase/` directory. |
| Auth / authorization | None. |
| API routes | None. |
| Storage | None. |
| Row Level Security | None (no database). |
| Error handling | None. |

**Recommendation (not implemented):** adopt Supabase (PostgreSQL + Auth + Storage + RLS) from Stage 4, with all privileged operations server-side. The existing `DATABASE_URL` variable name can be kept for compatibility.

---

## 9. AI INTEGRATION AUDIT (Category 7)

- **AI provider:** none. **Model config:** none. **API implementation:** none. **Key references:** none found (only `DATABASE_URL` exists in `.env`). **Server/client execution:** n/a. **Error handling / formatting / usage limits:** n/a. **Current AI features:** none.
- Per Stage 0 rules, no AI SDK was installed and no AI request was sent. Recommendation: Gemini via server-side API routes only, starting Stage 11.

---

## 10. SECURITY AUDIT (Category 8) — ⚠️ 1 actionable finding

| # | Severity | Finding | Evidence |
|---|---|---|---|
| S-1 | **HIGH (housekeeping)** | **`.env` is tracked in git history.** Commit `fe03cb6` committed `.env`, and `.gitignore` does **not** list `.env`. The file contains a `DATABASE_URL` variable; its value was never read or printed during this audit, but connection strings commonly embed credentials. | `git ls-files` → `.env`; `git log --stat` → `.env \| 1 +`; `cat .gitignore` → only `skills/`, `node_modules/` |
| S-2 | INFO | No exposed API keys, no client-side secrets, no auth code, no API endpoints, no file uploads, no database — because **no code exists**. Nothing else to exploit. | full-tree search |
| S-3 | INFO | No remote is configured, so committed history has **not** left this machine. | `git remote -v` → empty |

**Recommended remediation (NOT executed — requires permission; belongs to Stage 1 housekeeping or Stage 4):**
1. Add `.env` to `.gitignore`.
2. `git rm --cached .env` so local use continues but it leaves the index.
3. Treat the committed value as potentially compromised later when a remote is added; rotate the credential before first deploy.

Other checks (authorization gaps, unsafe uploads, public private data, admin access control): **not applicable — no code.** No destructive security tests were attempted. No secret values were displayed.

---

## 11. BUILD AND TESTING RESULTS (Category 9)

| Check | Command | Result |
|---|---|---|
| Dependency inspection | tree search | No `package.json` / lockfile / `node_modules` → **NOT AVAILABLE** |
| TypeScript check | — | **NOT AVAILABLE** (no tsconfig, no TS) |
| Lint check | — | **NOT AVAILABLE** (no ESLint) |
| Automated tests | — | **NOT AVAILABLE** (no runner, no tests) |
| Production build | — | **NOT AVAILABLE / NOT EXECUTED** (nothing to build) |
| Environment capability | `node -v`, `npm -v` | **PASSED** — Node v24.23.0, npm 11.21.3, bun present |

**Tests passed: 0 · Tests failed: 0 · Tests not available: 5 · Tests not executed: 0.**
No source files were changed to make anything pass, and nothing is claimed to work beyond what was directly verified.

---

## 12. RECOMMENDED ARCHITECTURE (Category 10 — proposal, not implemented)

**Stack decision (justified):** Next.js 15 (App Router) + TypeScript + Tailwind CSS v4 + Supabase + Gemini API + lucide-react + framer-motion.

Why this fits IELTS LAB and this sandbox:
1. **One codebase, three surfaces** — public site, student app, admin — via route groups `(public)`, `(student)`, `(admin)`; matches the Stage 1–15 roadmap and avoids a separate backend service.
2. **Server-first security** — auth checks, DB access, Gemini calls, and scoring run in Server Components / Route Handlers; only public data reaches the client. Required for exam integrity later.
3. **Supabase** covers the preferred direction in the Stage 0 prompt exactly: PostgreSQL, Supabase Auth (GitHub OAuth supported), Storage (audio for Listening), Row Level Security.
4. **Tailwind v4** gives centralized design tokens via CSS variables (`il-` classes from Stage 1 map onto it cleanly). **framer-motion** for premium motion with `prefetch`-free, reduced-motion-aware APIs; **lucide-react** for one consistent icon set.
5. **Node 24 / npm 11 verified** — fully compatible; npm chosen over bun for lockfile stability in CI (bun remains available).

**Long-term component map:**
- **Public frontend** — marketing/SEO pages, SSR.
- **Student application** — dashboard, exam engines, learning centre, planner, analytics (client-heavy islands).
- **Admin application** — question bank CRUD, content management, RBAC via `profiles.role`.
- **Authentication** — Supabase Auth; GitHub OAuth from Stage 4.
- **Database** — PostgreSQL with RLS on every table.
- **Question bank** — versioned question/skill schema (Stages 5–9).
- **Examination engine** — unified attempt/session state machine shared by all 4 skills and the mock exam.
- **AI integration** — Gemini behind Route Handlers; prompt/response contracts; rate limits.
- **File storage** — Supabase Storage buckets (audio, uploads) with signed URLs.
- **Analytics** — event + attempt aggregation.
- **Security** — RLS, middleware route guards, server-only secrets, CSP.
- **Testing** — Vitest (unit), Playwright (E2E exam flows), `tsc --noEmit`, ESLint.
- **Deployment** — Vercel-ready (no deploy without permission).

---

## 13. PROPOSED FOLDER STRUCTURE (Category 11 — proposal only; nothing created)

```
ielts-lab/
├── public/                  # favicon.ico, logo SVGs, fonts, static assets
├── src/
│   ├── app/                 # App Router
│   │   ├── (public)/        # landing, pricing, about            (Stage 2)
│   │   ├── (auth)/          # login/callback                     (Stage 4)
│   │   ├── (student)/       # dashboard, exams, learning…        (Stages 3,6–13)
│   │   ├── (admin)/         # admin dashboard                    (Stage 14)
│   │   ├── design/          # DEV-ONLY design-system showcase    (Stage 1)
│   │   └── api/             # Route Handlers (auth, gemini, exams)
│   ├── components/
│   │   ├── brand/           # Logo + variants component          (Stage 1)
│   │   ├── ui/              # buttons, cards, forms, feedback    (Stage 1)
│   │   ├── layout/          # header, footer, sidebar, nav       (Stage 1/2)
│   │   └── exam/            # exam-engine components             (Stages 6–10)
│   ├── features/            # feature-specific logic per domain
│   ├── lib/                 # supabase clients, gemini client, utils, constants
│   ├── styles/              # globals.css + il- design tokens     (Stage 1)
│   └── types/               # shared TypeScript types
├── supabase/
│   ├── migrations/          # SQL migrations                      (Stage 4+)
│   └── seed/                # question-bank seeds                 (Stage 5)
├── tests/                   # vitest + playwright specs
├── docs/                    # brand guidelines, stage reports
└── (configs)                # package.json, tsconfig, next.config, tailwind/postcss, eslint
```

**Reuse plan:** all existing files preserved as-is (`.env` names, `upload/` prompts, git history). No migration needed since nothing exists to migrate. **Likely dependencies (when a stage requires them):** `next`, `react`, `react-dom`, `typescript`, `@supabase/supabase-js`, `@supabase/ssr`, `tailwindcss`, `framer-motion`, `lucide-react`, `vitest`, `@playwright/test`, `eslint`.

---

## 14. DEVELOPMENT ROADMAP (Category 12 — 16 stages)

| Stage | Objectives | Key features | Dependencies | Files involved | Expected outcome | Testing | Risks |
|---|---|---|---|---|---|---|---|
| **0 — Inspection** (✅ this report) | audit everything, plan | report + roadmap | none | read-only | this document | n/a | none |
| **1 — Brand & design system** | original identity, tokens, components | logo set (SVG), light/dark tokens, typography, `il-` classes, component library, motion, dev-only `/design` showcase; **plus minimal Next.js scaffold** (required to host it) | next, react, ts, tailwind, lucide-react, framer-motion | scaffold + `src/components/{brand,ui}`, `src/styles`, `public/`, `src/app/design` | complete design language, showcase page | tsc, eslint, build, render checks, a11y/responsive review | scope creep into Stage 2; dependency choice errors |
| **2 — Public website** | premium landing + info pages | hero, features, exam overview, testimonials, footer, SEO | Stage 1 | `(public)/*`, `layout` components | polished public site | build + responsive + a11y | content quality |
| **3 — Student application shell** | app frame post-login | dashboard layout, sidebar, empty states | Stage 1 | `(student)/*` | navigable shell | build, keyboard nav | premature backend coupling |
| **4 — Auth & database** | real accounts + schema | Supabase, GitHub OAuth, profiles, RLS, middleware | supabase-js/ssr | `lib/supabase*`, `supabase/migrations`, `(auth)/*` | secure auth + core schema (users, attempts, question bank) | auth flows, RLS policy tests | OAuth config; secrets handling (incl. S-1 remediation) |
| **5 — Question bank** | content model + seeds | question types per skill, versioning, seeding | Stage 4 | migrations, `seed/`, admin-ready schema | populated DB | seed integrity tests | schema rigidity |
| **6 — Reading** | full Reading engine | passage UI, 11 question types, timer, scoring, review | Stages 3–5 | `(student)/reading`, `components/exam` | playable AC/GT Reading | unit + E2E | rendering fidelity for long passages |
| **7 — Listening** | audio exam engine | signed-URL audio player, 4 parts, once-only playback rules | Stage 6 patterns | same + Storage | playable Listening | E2E with fixture audio | audio delivery, bandwidth |
| **8 — Writing** | essay interface + AI scoring | editor, word count, Task 1/2, Gemini scoring v1 | Stage 6 patterns + Gemini key | `(student)/writing`, `api/gemini` | scored essays with band feedback | prompt evals, error paths | AI accuracy, cost limits |
| **9 — Speaking** | recorder + AI evaluation | mic capture, part 1–3 flow, transcription, feedback | Stage 8 | `(student)/speaking` | scored speaking practice | manual + automated paths | browser permissions, privacy |
| **10 — Full mock** | exam-day simulation | 2h45m orchestration across 4 skills, unified report | Stages 6–9 | exam session engine | complete mock test | E2E full run | state machine complexity |
| **11 — Gemini AI tutor** | chat tutor | streaming tutor, exam-aware context, usage limits | Stage 8 patterns | `api/gemini`, tutor UI | working tutor | evals + rate-limit tests | cost, prompt safety |
| **12 — Learning centre** | vocab/grammar/flashcards | lessons, spaced repetition | Stage 5 | `(student)/learning` | study modules | unit tests | content volume |
| **13 — Planner & analytics** | progress intelligence | study plan generator, band-score analytics | attempts data | `(student)/planner\|analytics` | actionable insights | data correctness tests | sparse-data UX |
| **14 — Admin dashboard** | content + user admin | question CRUD, RBAC, user management | Stage 5 + roles | `(admin)/*` | full admin ops | RBAC tests | privilege escalation — strict RLS |
| **15 — Security, QA, deploy** | hardening & launch | audit, rate limits, CSP, backups, deploy pipeline | all | config + fixes | production-ready | full suite + pen-review | regressions |

Implementation order within each stage: scaffold → tokens → components → pages → wire-up → verify → report → **await approval**.

---

## 15. RISKS AND DEPENDENCIES

1. **S-1 `.env` tracked in git (HIGH)** — remediate at the start of Stage 1 with permission; rotate credential before any remote/deploy.
2. **Greenfield bootstrap** — Stage 1 must first create a minimal Next.js scaffold before design work; this is a deliberate, disclosed addition to the Stage 1 prompt, not scope creep into Stage 2 (no marketing pages).
3. **No remote repository** — no off-machine backup; user's own "save a backup" step (Part 7) becomes important after Stage 1.
4. **External services not yet configured** — Supabase project and Gemini API key are needed by Stage 4/8; obtaining them is a user action, flagged early to avoid blocking.
5. **Resource constraints** — audio files for Listening and question-bank content volume need planning before Stages 5/7.
6. **Dependency choices now shape every later stage** — Stage 1's stack decision is the highest-leverage decision in the project.

---

## 16. STAGE 1 PREPARATION INSTRUCTIONS

Stage 1 should do, in order:
1. **Housekeeping (with your permission):** add `.env` to `.gitignore` + `git rm --cached .env`; leave values untouched.
2. **Scaffold:** create the minimal Next.js 15 + TypeScript + Tailwind v4 project inside this repo (npm, not bun), exactly per §13 structure — nothing beyond what Stage 1 needs.
3. **Brand:** build the original geometric-monogram logo system (primary horizontal, vertical, symbol, light/dark, mono ×2, gold accent, app icon, favicon) as optimized SVGs + a typed React `BrandLogo` component.
4. **Design system:** implement the Precision Learning Studio tokens — both themes, semantic color tokens, type scale (Inter/Manrope via `next/font`, self-hosted — reliable without external CDNs), spacing/radius/shadow/motion tokens, `il-` utility classes.
5. **Component library:** buttons, cards, forms, navigation, feedback, overlays, content components — typed, keyboard-accessible, theme-aware.
6. **Motion:** CSS + framer-motion hybrid, `prefers-reduced-motion` respected everywhere.
7. **Showcase:** dev-only route (e.g. `/design`) demonstrating every token and component in both themes + responsive previews, not linked from public navigation.
8. **Verify:** `tsc --noEmit`, ESLint, production build, rendered-page visual checks, keyboard/responsive/reduced-motion review, console-error check.
9. **Report:** created/modified/deleted files, dependencies added, test & build results, remaining issues — then **stop and wait for approval** (no Stage 2 work).

**Stage 0 verdict: PASSED — the workspace is a verified empty repository; architecture, roadmap and Stage 1 plan are ready. Awaiting your approval to begin Stage 1.**

---

*Every finding above is evidence-based from the commands listed in §2–§11. Facts are marked VERIFIED; everything in §12–§14, §16 is RECOMMENDATION. No project files were modified during this audit (git working tree confirmed clean before and after). The only file created is this report copy, saved to `download/` per the assistant's deliverables convention — disclosed for transparency; it lives outside the source tree and can be removed at any time.*
