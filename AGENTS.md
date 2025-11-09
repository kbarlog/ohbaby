# Repository Guidelines

## Communication Preferences
- 기본 의사소통 언어는 한국어이며, 코드나 커밋 작성은 이해가 쉬운 영어로 자유롭게 작성합니다. 이 원칙을 모든 협업 채널과 문서에 일관되게 적용하세요.

## Project Structure & Module Organization
- Next.js 15 App Router code lives under `src/app`; route groups such as `(public)` host UI shells, while API handlers stay in `src/app/api`.
- Shared React components (`PostCard`, `TopSearchBar`, etc.) live in `src/components`; keep component folders PascalCased and colocate assets/tests when added.
- Data hooks (`useInfiniteFeed`, `useAffiliateClick`) belong in `src/hooks`, while Supabase clients, fetch helpers, and auth utilities sit in `src/lib`.
- Global UI/session state resides in `src/store`, styles in `src/styles/globals.css`, DTOs in `src/types/dto.ts`, and all database artifacts in `supabase/migrations` + `supabase/policies.md`.

## Build, Test, and Development Commands
- `pnpm i` installs dependencies; run once per environment and prefer `corepack enable` to pin pnpm.
- `pnpm dev` starts the local server at `http://localhost:3000` with hot reload against your `.env.local`.
- `pnpm build` executes the production compiler and catches type errors; fix all warnings before merging.
- `pnpm start` serves the `.next` output for staging-like smoke tests prior to deployment.

## Coding Style & Naming Conventions
- Write TypeScript with explicit return types for exported helpers; keep server-only logic inside `src/lib/server-helpers.ts`.
- Components/stores use PascalCase (`ProductList`, `UIStore`), hooks use camelCase with a `use` prefix, and files favor kebab-case only for route segments.
- Default formatter is Prettier via Next tooling: 2-space indent, single quotes, trailing commas. Re-run formatting before each commit.

## Testing Guidelines
- No automated suite exists yet; add React Testing Library or Playwright specs under `src/__tests__` using `*.test.ts(x)` filenames.
- Mock Supabase responses when covering hooks, and capture screenshot diffs for visual components such as `ImageWithTags`.
- Every PR should at minimum document manual smoke tests run through `pnpm dev` on mobile and desktop breakpoints.

## Commit & Pull Request Guidelines
- The current bundle ships without git history; adopt Conventional Commits immediately (`feat: add affiliate click tracking`, `fix: guard empty feed`).
- Keep PRs focused (<~300 changed lines), describe behavior changes, list tests, and link Supabase migrations or issue IDs.
- Include screenshots/GIFs for UI work and call out any new env vars or configuration steps.

## Security & Configuration
- Store Supabase URL/anon keys, affiliate tokens, and analytics IDs in `.env.local`; never commit secrets or sample creds.
- Document every database change inside `supabase/migrations` and summarize policy updates in PRs so reviewers can re-run `supabase db push`.
