# CRUSH.md

Build/lint/test
- Prereq: Node 18+, pnpm; Playwright: npx playwright install
- Install: pnpm install
- Build: pnpm build
- Lint/format: pnpm lint | pnpm format
- Typecheck: pnpm typecheck
- Dev: pnpm dev (MCP server) if provided
- Test: pnpm test | watch: pnpm test:watch
- Single test: pnpm vitest run tests/<file>.test.ts -t "name"
- E2E: pnpm playwright test (after npx playwright install --with-deps)

Code style
- Imports: ESM; order builtin, external, internal, relative; side-effect imports separate
- Style: Prettier; 2-space, semicolons, trailing commas
- Types: strict TS; explicit public API types; avoid any; narrow unknown
- Errors/async: surface MCP/transport errors with cause; no floating promises; clean shutdown
- Testing: mock MCP transport; isolate browser usage; use fixtures
- Cursor/Copilot: none upstream; keep ≤30 lines
