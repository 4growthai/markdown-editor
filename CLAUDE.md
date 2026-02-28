# CLAUDE.md — AI Assistant Guide for markdown-editor

This file provides context and instructions for AI assistants (Claude, Copilot, etc.) working in this repository. Keep it up to date as the project evolves.

---

## Project Overview

**markdown-editor** is a web-based Markdown editor application. The goal is to provide a rich editing experience with live preview, syntax highlighting, and file management capabilities.

> **Note:** This repository is in its initial state. Update this file as the project grows to reflect actual structure, dependencies, and conventions.

---

## Repository Structure

```
markdown-editor/
├── CLAUDE.md              # This file — AI assistant guide
├── README.md              # User-facing documentation
├── package.json           # Dependencies and npm scripts
├── tsconfig.json          # TypeScript configuration
├── vite.config.ts         # Build tool configuration (expected)
├── .eslintrc.*            # Linting rules
├── .prettierrc            # Code formatting rules
├── .gitignore
├── public/                # Static assets
├── src/
│   ├── main.ts            # Application entry point
│   ├── App.tsx            # Root component
│   ├── components/        # Reusable UI components
│   │   ├── Editor/        # Markdown editor component
│   │   ├── Preview/       # Rendered HTML preview component
│   │   ├── Toolbar/       # Formatting toolbar
│   │   └── FileTree/      # File/document management sidebar
│   ├── hooks/             # Custom React hooks
│   ├── stores/            # State management (Zustand / Redux)
│   ├── utils/             # Pure utility functions
│   ├── types/             # Shared TypeScript types and interfaces
│   └── styles/            # Global styles and theme tokens
└── tests/
    ├── unit/              # Unit tests (Vitest / Jest)
    ├── integration/       # Integration tests
    └── e2e/               # End-to-end tests (Playwright / Cypress)
```

When the project is scaffolded, update this section to reflect the real directory tree.

---

## Tech Stack (Expected)

| Layer | Technology |
|---|---|
| Language | TypeScript |
| UI Framework | React 18+ |
| Build Tool | Vite |
| Styling | CSS Modules or Tailwind CSS |
| Markdown Parsing | `remark` / `unified` or `marked` |
| Syntax Highlighting | `highlight.js` or `Prism.js` |
| State Management | Zustand or React Context |
| Testing | Vitest + Testing Library + Playwright |
| Linting | ESLint + Prettier |
| Package Manager | npm (or pnpm — check `package.json`) |

Update this table once `package.json` is committed.

---

## Development Workflow

### Setup

```bash
# Install dependencies
npm install

# Start the development server
npm run dev

# Open in browser (typically http://localhost:5173 for Vite)
```

### Common Commands

```bash
npm run dev          # Start local dev server with HMR
npm run build        # Production build (output to dist/)
npm run preview      # Serve the production build locally
npm run lint         # Run ESLint
npm run format       # Run Prettier (write mode)
npm run format:check # Check formatting without writing
npm run test         # Run unit + integration tests
npm run test:watch   # Run tests in watch mode
npm run test:e2e     # Run Playwright / Cypress E2E tests
npm run typecheck    # Run tsc --noEmit
```

Verify these scripts match the actual `package.json` before running them.

### Git Workflow

- **Default branch:** `main`
- **Feature branches:** `feat/<short-description>` (e.g., `feat/live-preview`)
- **Bug fix branches:** `fix/<short-description>`
- **AI task branches:** `claude/<task-description>-<SESSION_ID>`
- Write **atomic commits** with clear messages following the Conventional Commits format (see below).
- Open a **pull request** targeting `main`; do not push directly to `main`.
- PRs require at least one passing CI run before merge.

### Commit Message Convention (Conventional Commits)

```
<type>(<scope>): <short summary>

[optional body]
[optional footer]
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`

Examples:
```
feat(editor): add keyboard shortcut for bold formatting
fix(preview): correct line break rendering for GFM
docs: update README with installation steps
chore: upgrade remark to v15
```

---

## Code Conventions

### TypeScript

- Enable `strict: true` in `tsconfig.json`; never disable strict checks to silence errors.
- Prefer explicit return types on exported functions and hooks.
- Use `interface` for object shapes; `type` for unions, intersections, and aliases.
- Avoid `any`; use `unknown` when the type is truly unknown and narrow it explicitly.
- Keep types co-located with their implementation; share them via `src/types/` only when used across multiple modules.

### React

- Write **function components** exclusively; do not use class components.
- Extract logic into **custom hooks** (`use<Name>.ts`) rather than bloating components.
- Keep components focused: presentational components in `components/`, logic in `hooks/` or `stores/`.
- Use the `children` prop pattern for composable layouts; avoid prop-drilling more than two levels deep.
- Memoize with `useMemo` / `useCallback` / `React.memo` only when a measurable performance problem exists — not preemptively.

### File Naming

| Artifact | Convention | Example |
|---|---|---|
| React components | PascalCase, `.tsx` | `MarkdownEditor.tsx` |
| Hooks | camelCase with `use` prefix, `.ts` | `useEditorState.ts` |
| Utilities | camelCase, `.ts` | `parseMarkdown.ts` |
| Types/interfaces | PascalCase, `.ts` | `EditorConfig.ts` |
| Styles (CSS Modules) | PascalCase, `.module.css` | `MarkdownEditor.module.css` |
| Test files | Same name as source + `.test.ts(x)` | `parseMarkdown.test.ts` |

### Imports

- Use **absolute imports** configured via `tsconfig.json` `paths` (e.g., `@/components/Editor`).
- Order imports: external libraries → internal modules → relative imports → styles.
- Do not use barrel (`index.ts`) re-exports unless the module surface intentionally exposes a public API.

### Styling

- Keep styles scoped to the component (CSS Modules or Tailwind utility classes).
- Avoid global CSS except for resets and CSS custom property (variable) definitions.
- Define design tokens (colors, spacing, typography) as CSS custom properties in a central theme file.
- Do not use inline `style` props for anything other than truly dynamic values.

---

## Testing Guidelines

- **Unit tests:** Cover utility functions and hooks in isolation. Aim for ≥80% coverage on `src/utils/` and `src/hooks/`.
- **Integration tests:** Test component behavior with React Testing Library — interact via accessible queries (`getByRole`, `getByLabelText`), not implementation details.
- **E2E tests:** Cover critical user journeys (open file → edit → preview → save).
- Tests live next to source files or in the mirrored `tests/` directory — be consistent within the project.
- Never commit tests that are `skip`ped or `todo`-ed without an accompanying issue reference.

### Running Tests

```bash
npm run test              # All unit + integration tests
npm run test -- --coverage  # With coverage report
npm run test:e2e          # E2E tests (requires dev server or built app)
```

---

## Key Architectural Decisions

Document decisions here as the project matures. Use the format:

### ADR-001: [Title]
- **Status:** Proposed / Accepted / Deprecated
- **Context:** Why was this decision needed?
- **Decision:** What was decided?
- **Consequences:** What are the trade-offs?

---

## Environment Variables

Store environment-specific config in `.env` files. Never commit secrets.

```
# .env.example — commit this file as a template
VITE_APP_TITLE=Markdown Editor
VITE_API_BASE_URL=http://localhost:3000
```

Prefix all client-side variables with `VITE_` (Vite convention).

---

## CI/CD

(Populate this section once GitHub Actions or another CI provider is configured.)

Expected pipeline steps:
1. `npm ci` — install dependencies
2. `npm run typecheck` — TypeScript type checking
3. `npm run lint` — ESLint
4. `npm run format:check` — Prettier
5. `npm run test` — unit + integration tests
6. `npm run build` — production build verification
7. `npm run test:e2e` — end-to-end tests (on PR merge / staging deploys)

---

## Working in This Repository as an AI Assistant

### Before Making Changes

1. Read the relevant source files before modifying them.
2. Run `npm run typecheck` and `npm run lint` to understand the current state.
3. Check open issues or PR context for requirements.

### When Implementing Features

- Keep changes minimal and focused on the stated requirement.
- Do not refactor unrelated code in the same commit.
- Do not add docstrings, comments, or type annotations to code you didn't change.
- Do not introduce new dependencies without confirming with the user.
- Validate inputs only at system boundaries (user input, external API responses) — trust internal type guarantees.

### When Fixing Bugs

- Reproduce the bug in a test before fixing it (when practical).
- Fix the root cause; do not mask symptoms with try/catch or fallback values.
- Add a regression test that would have caught the bug.

### Commit & Push

- Commit on the designated `claude/<task>-<SESSION_ID>` branch.
- Use the Conventional Commits format described above.
- Push with `git push -u origin <branch-name>`.
- Open a PR targeting `main` when work is complete.

### Security

- Never log secrets, tokens, or PII.
- Sanitize all user-supplied Markdown before rendering as HTML to prevent XSS.
- Validate file paths to prevent path-traversal issues if any filesystem access is implemented.
- Do not introduce `eval`, `dangerouslySetInnerHTML` (without sanitization), or `innerHTML` assignments without review.

---

## Updating This File

Update `CLAUDE.md` whenever:
- New top-level directories are added.
- The tech stack changes (new library, dropped dependency).
- A new architectural decision is made.
- Development scripts or workflows change.
- New conventions are established by the team.

Keep this file concise and accurate — an outdated CLAUDE.md is worse than none.
