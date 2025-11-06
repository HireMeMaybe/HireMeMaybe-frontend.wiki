# HireMeMaybe Frontend E2E Test Plan

## 1. Purpose & Success Criteria
- Validate the key user journeys across CPSK candidates, company representatives, visitors, and admins against the real backend exposed via `NEXT_PUBLIC_BACKEND_URL`.
- Catch regressions in high-risk flows (authentication, registration, job search/post, application, moderation) before deployment.
- Supply deterministic automation that can run locally (`npm run dev` + Playwright) and in CI after `npm run build && npm run start`.

**Success looks like:**
- 100% of smoke scenarios pass on every merge to `develop` and `main`.
- Role-specific suites (CPSK, Company, Admin) run nightly or on-demand with <15 min cycle time.
- Failures surface actionable diagnostics (screenshots, network traces, console logs).

## 2. Tooling & Infrastructure
### 2.1 Framework & Runner
- Use **Playwright** (`@playwright/test`) for cross-browser coverage, native file uploads, and API helpers.
- Co-locate tests under `e2e/` with standard Playwright config (`playwright.config.ts`) targeting `http://localhost:3000`.
- Leverage Playwright’s **test fixtures** for authenticated states and file seeding. Example workflow:
  ```bash
  npm install --save-dev @playwright/test
  npx playwright test --project=chromium
  ```

### 2.2 Environment Bootstrapping
- Local: `npm run dev` (or `npm run build && npm run start` for production parity). Ensure `.env` sets `NEXT_PUBLIC_BACKEND_URL` and NextAuth secrets.
- CI: add a job that builds once, starts the Next.js server (e.g., `npx next start --hostname 0.0.0.0 --port 3000 &`), waits for health (`/api/health` once backend exposes it), then executes tests.

### 2.3 External Integrations & Mocking
- **Google OAuth (CPSK/Company/Visitor sign-in):** intercept the OAuth flow in Playwright and replace it with:
  1. Playwright route handler that short-circuits the Google auth URL and returns a canned authorization code.
  2. A backend seed endpoint (or CLI script) that exchanges the code for a predetermined NextAuth session.
- **NextAuth session seeding:** use Playwright’s storage state (`storageState.json`) or direct POST to the backend auth endpoint to set cookies before visiting protected routes.
- **Admin login:** hits `/auth/login` via `AdminAuthService` (`src/lib/services/admin-auth.service.ts`). Use Playwright’s APIRequestContext to create/remove the admin token.

### 2.4 Test Data & Fixtures
- Maintain test fixtures under `e2e/fixtures/` (logo.png, banner.png, resume.pdf).
- Seed data via backend APIs exposed through:
  - `CpskService` (`/cpsk/profile`, `/cpsk/resume`)
  - `CompanyService` (`/company/profile`, `/company/logo`, `/company/banner`, `/company/verify/ai`)
  - `JobService` (`/jobpost`, `/jobpost/:id`)
  - Admin endpoints as needed.
- Provide a reset script (REST call or SQL command) to clean data between runs; fallback to running tests against disposable environments.

### 2.5 Reporting & Diagnostics
- Enable Playwright trace (`--trace on`) and screenshots on failure.
- Upload HTML report artifacts in CI.

## 3. Test Data Matrix
| Role | Identifier | Credentials / Auth strategy | Purpose |
| --- | --- | --- | --- |
| CPSK Candidate | `e2e_cpsk@test.com` | Seeded NextAuth session + backend profile skeleton | Registration, search, apply, history |
| Company (Unverified) | `e2e_company_unverified@test.com` | Seeded session; triggers AI verification fallback | Company registration, pending status |
| Company (Verified) | `e2e_company_verified@test.com` | Directly mark `verified_status=Verified` | Post/edit/delete job, view applications |
| Visitor | `e2e_visitor@test.com` | Session without registration | Validate access restrictions |
| Admin | `admin_e2e` / secret in CI | Native login via `/auth/login` | Dashboard, verification, moderation |

Create data through REST helpers executed in the Playwright global setup (or dedicated `e2e/scripts/seed.ts`). Ensure each run creates unique job IDs (suffix timestamp) to avoid collisions.

## 4. Coverage & Scenarios
Legend: **ID** (suite prefix + number), **Assertions** (primary checks), **Refs** (notable code paths to keep in mind).

### 4.1 Smoke & Navigation
| ID | Scenario | Assertions | Refs |
| --- | --- | --- | --- |
| SMK-01 | Landing loads with role cards | Hero renders (`HeroSection`), role cards clickable (`LoginSection`), Google CTA stub fires | `src/app/page.tsx`, `src/features/landing/components/LoginSection.tsx` |
| SMK-02 | Protected route guard (search) | Unauthenticated visit to `/search` redirects to `/` and no flash of protected UI | `src/app/search/page.tsx` |
| SMK-03 | Global 404 fallbacks | Visiting unknown route shows Next.js 404 or custom fallback | App router default |

### 4.2 CPSK Candidate Journey
| ID | Scenario | Assertions | Refs |
| --- | --- | --- | --- |
| CPSK-01 | Google sign-in handshake | Stub OAuth, verify NextAuth session cookie + `session.isRegistered` flag | `LoginSection`, NextAuth config |
| CPSK-02 | First-time registration | Navigate to `/cpsk-register`, complete `CPSKRegisterForm`, resume optional. Check session updated (`useFormSubmission`) | `src/features/cpsk-register/components/CPSKRegisterForm.tsx`, `useFormSubmission.ts` |
| CPSK-03 | Search jobs | With registered session, load `/search`, ensure filters fetch results, pagination works, debounced search triggers `JobService.searchJobs` | `src/features/search/components/SearchPage.tsx`, `job.service.ts` |
| CPSK-04 | View job & apply | From search, open job detail, click Apply to `/application/:id`, auto-filled form uses profile, upload resume, submit, success modal appears (`useApplicationSubmit`) | `ApplicationForm.tsx`, `DEFAULT_QUESTIONS` |
| CPSK-05 | Application duplicates blocked | Re-submit same job -> backend rejects, error surface in UI | `ApplicationForm.tsx` |
| CPSK-06 | History reflects application | `/history` lists new application, filters/pagination respond, detail panel shows info (`HistoryPage.tsx`) |
| CPSK-07 | Profile edit | `/profile/edit` pre-populates data, updating reuses `CPSKRegisterForm`, check updated values in `/profile` | `src/features/profile/components/Profile.tsx`, `useProfile.ts` |
| CPSK-08 | Resume preview/download | From profile, trigger resume download using `useDownloadResume`, ensure blob served | `src/features/profile/hooks/useDownloadResume.ts`, `CpskService.previewResume` |

### 4.3 Company Journey
| ID | Scenario | Assertions | Refs |
| --- | --- | --- | --- |
| CMP-01 | Google sign-in as company | Stub OAuth for company role, verify redirected to `/company-register` when profile incomplete | `LoginSection`, `CompanyRegisterForm` |
| CMP-02 | Company registration (unverified path) | Submit form with logo & banner uploads, confirm success modal, `verified_status` reflects AI fallback (`performAIVerification`) | `CompanyRegisterForm.tsx` |
| CMP-03 | Company registration (verified path) | Force AI verify success (mock backend), landing on `/company/:id` shows owner view (`viewType='owner'`) | `src/app/company/[id]/page.tsx`, `CompanyProfile.tsx` |
| CMP-04 | Post new job | `/job-post` completes `JobPostForm`, created job opens at `/job-post/:id`, entry visible in owner dashboard (`JobOpenings`) | `JobPostForm.tsx`, `JobOpenings.tsx` |
| CMP-05 | Edit existing job | From company profile, open edit modal (`EditJob.tsx`), change fields, success modal, data persists after reload | `EditJob.tsx`, `JobService.getJobPostById` |
| CMP-06 | Delete job | Trigger delete modal from `JobCard`, confirm removal, toast/SuccessModal appears, job no longer listed | `JobOpenings.tsx`, `JobService.deleteJobPost` |
| CMP-07 | View applications | `View Applications` -> `/company/:id/jobs/:jobId/applications` (ensure route renders, candidate details visible) | Company applications page (once implemented) |
| CMP-08 | Switch view type (public) | Visit `/company/:id?view=cpsk` from non-owner session, ensures read-only card actions hidden | `CompanyProfile.tsx`, `JobCard.tsx` |

### 4.4 Admin Journey
| ID | Scenario | Assertions | Refs |
| --- | --- | --- | --- |
| ADM-01 | Admin login/logout | `/admin/login` authenticates via `useAdminAuth`, localStorage token stored, redirected to dashboard | `src/app/admin/login/page.tsx`, `AdminAuthContext.tsx` |
| ADM-02 | Dashboard stats | `/admin/dashboard` loads metrics via `useAdminData`, cards render values | `DashboardStats.tsx`, `useAdminData.ts` |
| ADM-03 | Company verification workflow | `/admin/company-verification` lists pending companies, approve/deny updates status, company profile reflects change | `CompanyVerificationPage.tsx`, `useCompanyVerification.ts` |
| ADM-04 | Manage job posts | `/admin/manage-job-posts` shows list, toggles status or deletes job, confirm job removed from `/search` | `ManageJobPostsPage.tsx`, `useJobPosts.ts` |
| ADM-05 | Manage CPSK accounts | Approve/ban candidate, check search/history access adjusts accordingly | `ManageCPSKPage.tsx`, `useCPSK.ts` |
| ADM-06 | Visitor reports | `/admin/visitor-reports` renders table, filtering works (`useVisitorReports.ts`) | `VisitorReportsPage.tsx` |
| ADM-07 | Auth guard enforced | Visiting admin pages without token redirects to `/admin/login` (`AdminAuthGuard`) | `AdminAuthGuard.tsx` |

### 4.5 Visitor & Public Access
| ID | Scenario | Assertions | Refs |
| --- | --- | --- | --- |
| VIS-01 | Visitor role restricted | After visitor login, attempt `/search` or `/application/:id` redirects to `/` | `LoginSection` role gating, `SearchRoutePage` |
| VIS-02 | Public company profile | Public view of company page hides owner controls, shows call-to-action to sign in | `CompanyProfile.tsx`, `JobOpenings.tsx` |
| VIS-03 | Job post permalink | `/job-post/:id` accessible, displays job info (read-only) | Job post detail page (when implemented) |

### 4.6 Cross-Cutting & Negative Cases
| ID | Scenario | Assertions | Refs |
| --- | --- | --- | --- |
| NEG-01 | API 401 handling | Expire token (clear cookie/localStorage) mid-test, next API call triggers logout (`handleTokenExpiration`) | `api-client.ts` |
| NEG-02 | Form validation | Submit job post/CPSK register with invalid fields, expects inline errors from Zod | `refinedJobPostSchema`, `companyRegisterSchema` |
| NEG-03 | File upload failures | Simulate 413/500 on resume upload, ensure warning surfaced (`useFormSubmission`) | `useFormSubmission.ts`, `useResumeUpload.ts` |
| NEG-04 | Offline or backend down | Mock backend failure (Playwright route abort), app shows fallback error states | Various |

## 5. Data Reset & Environment Hygiene
- Provide an API teardown (`DELETE /testing/reset`) or SQL script to remove seeded users, companies, job posts, and applications after each suite.
- When reset endpoint unavailable, namespace entities with a timestamp (e.g., `E2E Company ${Date.now()}`) and run background cleanup job daily.
- Clean up uploaded assets (logos, resumes) via backend delete calls to avoid storage bloat.

## 6. Automation Backlog & Ordering
1. **Smoke pack** (SMK-01..03) – unblock CI visibility.
2. **CPSK happy path** (CPSK-01..04, CPSK-06) – highest external impact.
3. **Company happy path** (CMP-01..06) – ensures supply side remains healthy.
4. **Admin critical paths** (ADM-01..05) – gatekeeper workflows.
5. Remaining negative tests + visitor scenarios.

Track coverage using Playwright tags (`test.describe.configure({ tag: '@cpsk' })`) and report per suite.

## 7. Ownership & Maintenance
- Assign a test owner per suite (CPSK, Company, Admin) responsible for keeping fixtures current with API changes.
- Any feature PR touching referenced files (e.g., `SearchPage.tsx`, `JobService`) must update or add e2e tests before merge.
- Review the plan quarterly to incorporate new routes or retire deprecated flows.

---
**Next steps:** scaffold Playwright (`npx playwright init`), implement seed/reset helpers, and land the smoke pack with stubbed OAuth to establish the testing baseline.
