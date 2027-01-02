# Research: Mock Auth & Frontend Foundation

All Technical Context items were known; no NEEDS CLARIFICATION remained. These are the technical
decisions taken for the plan.

## R1. Tailwind CSS and shadcn/ui setup

- **Decision**: Tailwind CSS 4 through the `@tailwindcss/vite` plugin, with a single
  `src/index.css` entry (`@import "tailwindcss"` plus theme tokens). shadcn/ui initialised with
  `components.json` (new-york style, CSS variables, `@/` alias); components added with
  `npx shadcn add`.
- **Rationale**: Tailwind 4 needs no PostCSS or `tailwind.config` file under Vite. shadcn copies
  component source into `src/components/ui/`, so components stay typed and editable.
- **Alternatives considered**: Tailwind 3 with PostCSS (extra config files, older); a packaged
  component library (forbidden by Principle XVII).

## R2. How the mock identity reaches the backend

- **Decision**: A `X-Mock-User-Id` request header holding the seeded user's id.
- **Rationale**: It cannot be mistaken for a real token, so a real auth layer can never accept it
  by accident. It is easy to send from tests and curl, and easy to refuse in production.
- **Alternatives considered**: An unsigned fake bearer token (looks like real auth and invites
  confusion when Supabase Auth returns); a cookie session (needs server session storage and CSRF
  handling for no benefit in the Mock Phase).

## R3. Where the session lives in the browser

- **Decision**: Zustand with the `persist` middleware on `sessionStorage`, persisting only the
  session identity, permissions, location id, sidebar state and sign-out reason (`partialize`).
- **Rationale**: Meets the spec assumption that the session survives a reload in the same tab and
  ends when the tab closes. `partialize` makes Principle XVI testable.
- **Alternatives considered**: `localStorage` (shared across tabs, outlives the tab); no
  persistence (every reload signs the tester out).

## R4. Keeping mock sign-in out of production

- **Decision**: Frontend `MOCK_AUTH_ENABLED = import.meta.env.MODE !== 'production'`; a
  `build:mock` script builds with `--mode mock` for local demos. Backend `APP_ENV` setting;
  `production` refuses mock identities (401 `MOCK_AUTH_DISABLED`) and hides the mock lists (404).
- **Rationale**: Two independent gates. Vite replaces the expression at build time, so the login
  code is removed from production bundles, and the backend refuses mock identities even if a
  build slipped through.
- **Alternatives considered**: Dev server only (no way to demo a built app); a single
  `VITE_ENABLE_MOCK_AUTH` flag (easy to set by mistake on a hosted build).

## R5. Server data without a server-cache library

- **Decision**: A small typed `useApiQuery<T>` hook (loading / error / success, `reload`) built
  on the existing fetch client.
- **Rationale**: Principle XVI requires server data outside Zustand, and adopting a server-cache
  library needs an amendment. TanStack Query replaces this hook in Week 3 (planned v2.1.0
  amendment).
- **Alternatives considered**: TanStack Query now (needs the amendment first); storing lists in
  Zustand (forbidden).

## R6. Code splitting and loading states

- **Decision**: Pages loaded with `React.lazy`, rendered inside `<Suspense
  fallback={<RouteLoading />}>` in `AppLayout`.
- **Rationale**: The fallback appears in the content area only, so the sidebar and header stay
  visible (FR-018). Works with the route table holding components directly.
- **Alternatives considered**: The router's `lazy` route property (splits route objects rather
  than components, and puts the loading state at the router level, outside the layout).

## R7. Route error handling

- **Decision**: `errorElement: <RouteErrorBoundary />` on a pathless route *inside* the layout
  route; the boundary reads `useRouteError()`, shows a generic message and a Retry that
  re-navigates to the current location.
- **Rationale**: Keeps the sidebar and header usable when a page fails (FR-019), and never shows
  error internals (Principle XIII).
- **Alternatives considered**: `errorElement` on the root route (replaces the whole layout); a
  separate class-based error boundary (duplicates what the router already provides).

## R8. Type-checking the tests

- **Decision**: A new `tsconfig.test.json` (strict, `react-jsx`, `vite/client` and `node` types)
  covering `tests/` and `src/`, referenced from `tsconfig.json`. Vitest uses the automatic JSX
  runtime so tests need no `import React`.
- **Rationale**: `tsc -b` follows references, so the Principle XX gate covers the tests. Today
  `tests/` is not type-checked at all.
- **Alternatives considered**: Adding `tests` to `tsconfig.app.json` (mixes test-only types into
  the app build).

## R9. Field naming across the contract

- **Decision**: snake_case JSON field names on both sides (`display_name`, `hospital_id`,
  `location_ids`); TypeScript interfaces use the same names.
- **Rationale**: Principle XIX requires an exact match; translating names in one layer creates a
  second contract to keep in sync. Python and the existing error envelope already use snake_case.
- **Alternatives considered**: camelCase in TypeScript with a mapping layer, or Pydantic aliases
  (more code and a place for drift).

## R10. Contract checks

- **Decision**: Backend `tests/test_contract.py` loads `contracts/openapi.yaml` and compares each
  schema's property names, required lists, types and enums with `app.openapi()`. Frontend
  `tests/contractTypes.test.ts` types the contract's example payloads as `Session`, `MockUser` and
  `Location` with `satisfies`, so a mismatch fails `tsc`.
- **Rationale**: Principle IX requires contract tests; this catches drift on both sides without a
  code generator.
- **Alternatives considered**: Generating TypeScript from OpenAPI (a new tool, so a technology
  change).

## R11. End-to-end tests

- **Decision**: Deferred to the first pharmacy-flow feature (Complexity Tracking in `plan.md`).
- **Rationale**: No business flow exists yet; React Testing Library covers sign-in, switching and
  guarding, and pytest covers the backend rules.
- **Alternatives considered**: One Playwright smoke test now (large download and a two-server CI
  setup for the shell only).
