# Frontend Coding Guidelines (Next.js with App Router)

A concise guide for structure, formatting, and PR workflow.

---

## 1. Tech Stack & Assumptions
- **Framework:** Next.js (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS + CSS Modules
- **Package manager:** npm
- **Formatting:** Prettier (`.prettierrc`)
- **Linting:** ESLint (Next.js default)
- **Component UI:** shadcn/ui

---

## 2. Project Structure

```bash
/src
  /app                 # App Router entry point
    /layout.tsx        # Root layout
    /page.tsx          # Root page
    /globals.css       # Global styles
    /api               # Route handlers (serverless functions)
  /components          # Reusable UI components
  /features            # Feature-based slices
    /search
      components/
      hooks/
      services/
      index.ts
  /lib                 # Shared libraries (API client, validation schema)
  /utils               # Small generic helpers (formatters, constants)
  /types               # Global TypeScript types
  /config              # Runtime config, env guards

public/                # Public static assets
```

### Rules
- **`/app`** is the single entrypoint — only global providers, layouts, and routing logic go here.  
- **Components** live in `/components` if they’re reusable, or inside `/features/<feature>/components` if they’re specific.  
- **`/lib` vs `/utils`**:
  - `/utils`: simple helpers like `formatDate`, `debounce`, constants.
  - `/lib`: bigger shared modules (API client, auth helpers, validation).  
- **Absolute imports**: use `@/` alias via `tsconfig.json`.

---

## 3. TypeScript Conventions
- Enable `"strict": true` in `tsconfig.json`.
- Avoid `any`; use `unknown` and narrow or define a type.
- Define props with explicit types, e.g.:

```ts
type ButtonProps = {
  label: string;
  onClick?: () => void;
};
```

## 4. VS Code Setup Guide (with Prettier & ESLint)

To ensure consistent code style across the team, we use **Prettier** and **ESLint** configured in the project.

### 1) Install Extensions
In VS Code, install the following extensions:
- **Prettier - Code formatter** (by Prettier)
- **ESLint** (by Microsoft)

### 2) Configure VS Code Settings
Open **Command Palette → Preferences: Open User Settings (JSON)** and add:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "eslint.validate": ["javascript", "javascriptreact", "typescript", "typescriptreact"],
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
}
```

## 5. Quick DOs & DON’Ts

### ✅ DO
- Keep `/app` clean: only routes, layouts, providers.
- Use `/utils` for helpers, `/lib` for shared logic.
- Format on save (Prettier).
- Always test `npm run build` before PR.

### ❌ DON’T
- Push directly to `main`.
- Commit without formatting.
- Open PR without merging latest `dev`.

## 6. Naming Conventions
### 🧩 Components
- Use **PascalCase** for React components.
  - ✅ `SearchBar.tsx`, `UserCard.tsx`
- The default export name should match the filename.

### 🪝 Hooks
- Use **camelCase**, prefixed with `use`.
  - ✅ `useDebounce.ts`, `useAuth.ts`

### ⚙️ Utilities
- Use **camelCase** for function helpers.
  - ✅ `formatDate.ts`, `calculateTotal.ts`
- Export multiple helpers from `/utils/index.ts`.

### 📦 Types & Interfaces
- Use **PascalCase** for types and interfaces.
  - ✅ `User`, `SearchResult`, `ApiResponse`
- Prefix React props types with the component name.
  - ✅ `SearchBarProps`, `UserCardProps`

### 🗂 Configs & Constants
- Use **UPPER_CASE** with underscores for constants.
  - ✅ `API_BASE_URL`, `MAX_RETRIES`
- Config files in `/config` should be kebab-case.
  - ✅ `api-config.ts`, `env-guard.ts`
