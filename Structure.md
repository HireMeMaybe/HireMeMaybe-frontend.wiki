# HireMeMaybe Frontend Artifact

## Topics
- Artifact
- Artifact Guidelines and Checkpoints
- Template
- Example
- Report

## Artifact
**Purpose.** Capture how the HireMeMaybe frontend is structured so each role understands where information lives and how to extend it responsibly.

**Context.** The application is a Next.js 15 App Router project (React 19) that serves multiple audiences (visitors, CPSK candidates, companies, and admins). Domain logic is grouped by feature boundaries under `src/features`, while `src/app` provides route-level orchestration, `src/components` holds shared UI primitives, and `src/lib` centralizes services, utilities, and validation.

**Information sets.**

| Artifact set | Description | Key contents |
| --- | --- | --- |
| App routes | Route handlers and layouts that wire features into the Next.js App Router. | `src/app/*` |
| Feature modules | Domain-specific UI, hooks, and server helpers scoped per audience or flow. | `src/features/<domain>/{components,hooks,server}` |
| Shared components | Reusable visual primitives (Button, Dialogs, Icons) and modal shells. | `src/components/ui`, `src/components/modals`, `src/components/icons` |
| Service layer | Typed wrappers around backend APIs, implemented on top of a shared client. | `src/lib/services/*.ts`, `src/lib/services/api-client.ts` |
| Utilities & types | Cross-cutting helpers and TypeScript models consumed across features. | `src/lib/utils`, `src/lib/validations`, `src/types` |
| Styling & configuration | Design tokens, Tailwind theme, environment, build and lint tooling. | `src/app/globals.css`, `.env`, `package.json`, `tailwind` config |

Each feature owns the artifacts it produces but relies on shared services and components to avoid duplication. Example: the company profile experience renders job postings using `src/features/company-profile/components/JobCard.tsx`, but the data contract originates in the service layer (`src/lib/services/job.service.ts`) and shared types (`src/types/company.ts`).

## Artifact Guidelines and Checkpoints
The table below captures how to create, evaluate, and maintain high-quality artifacts in this codebase.

| Guideline | Checkpoints | Supporting artifacts |
| --- | --- | --- |
| Preserve feature boundaries | Components live under their feature, hooks encapsulate mutations, and server helpers isolate data fetching. Verify that new work adds siblings to existing directories (for example, `src/features/history/components`). | Feature directories in `src/features/*` |
| Keep UI primitives generic | Shared UI such as the Tailwind-powered Button stays variant-driven and stateless. Confirm new shared components accept `className` overrides and expose Radix-compatible props similar to `src/components/ui/button.tsx`. | `src/components/ui/button.tsx` |
| Enforce typed service contracts | Service methods surface typed responses and translate request params to backend expectations. Guard error handling through `ApiError` and return plain objects (`src/lib/services/job.service.ts`). | `src/lib/services/*.ts`, `src/lib/services/api-client.ts` |
| Normalize domain data | Utilities convert between frontend display values and backend enums—follow the strict mappings in `src/lib/utils/size.ts` when introducing new enumerations. | `src/lib/utils/*.ts` |
| Sync session-aware flows | Hooks that mutate user state must update the NextAuth session, mirroring `src/features/cpsk-register/hooks/useFormSubmission.ts`. Confirm optimistic updates sync `backendUser` and handle partial failures. | `src/features/*/hooks` |
| Honor design tokens | Tailwind theme variables defined in `src/app/globals.css` should back new styles. Spot-check classes for custom colors before hard-coding hex values. | `src/app/globals.css`, Tailwind config |

Before marking an artifact complete, ensure these checkpoints pass: TypeScript definitions exist, async code handles failure states, UI respects shared tokens, and route loaders do not duplicate service logic.

## Template
Use this scaffold when adding a new user-facing capability:

```text
src/features/<domain>/
  components/
    <FeatureComponent>.tsx        # UI, marks "use client" only when needed
  hooks/
    use<FeatureAction>.ts         # Client-side state & mutations
  server/
    get<FeatureData>.ts           # Route data loaders (async)
```

1. Define or reuse types in `src/types`. Keep DTOs close to the domain (e.g., `src/types/job.ts` for hiring flows).
2. Add typed service calls under `src/lib/services/<domain>.service.ts`, delegating HTTP concerns to `apiClient`.
3. Compose the feature from shared UI primitives. Prefer composing `Button`, `Dialog`, and form controls over bespoke JSX.
4. Register the feature inside the relevant App Router segment (`src/app/<route>/page.tsx` or `layout.tsx`), treating server components as the default and isolating client components behind feature boundaries.
5. Bind environment-aware values (such as `NEXT_PUBLIC_BACKEND_URL`) through the service layer rather than directly in components.

## Example
- **Company job card.** `src/features/company-profile/components/JobCard.tsx` renders owner/admin views with contextual actions (edit, delete, view applications) while pulling salary, tags, and expiry metadata directly from typed job openings. It demonstrates conditional client interactivity scoped to job ownership.
- **Search results detail.** `src/features/search/components/JobCard.tsx` pairs a lightweight list item with the richer `JobDetails` panel, relying on `next/navigation` to route applicants and respecting session roles before showing the Apply button.
- **CPSK registration hook.** `src/features/cpsk-register/hooks/useFormSubmission.ts` coordinates profile updates, resume uploads, and session synchronization. It shows how to combine optimistic UI (`useTransition`) with service-layer calls and downstream session updates.
- **Size mapping utility.** `src/lib/utils/size.ts` keeps backend-facing enums and frontend strings aligned, providing reusable helpers that avoid scattering conversion logic across features.

These examples cover component composition, data normalization, stateful hooks, and utility artifacts that other roles can reference as working patterns.

## Report
- Run `npm run lint` to enforce lint and formatting baselines before merging. This catches deviations from shared component and hook patterns.
- Use `npm run build` to validate the Next.js compilation pipeline and route-level data dependencies.
- For governance-oriented snapshots, execute `npm run sonar` (with the accompanying Docker compose file) or `npm run sonar:cloud` to push metrics to SonarQube/SonarCloud.
- When integrating new services, test them against the configured backend base URL (`NEXT_PUBLIC_BACKEND_URL` in `.env`) to ensure the shared `apiClient` continues to handle authentication and token expiry flows.
- Record deviations, open questions, or pending decisions alongside feature artifacts (for example, in a README within the feature directory) so future updates can trace the rationale.

Maintaining this artifact ensures every role can trace responsibilities, dependencies, and verification steps across the HireMeMaybe frontend.
