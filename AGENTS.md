# AGENTS.md

Repository-wide rules for AI coding agents. Narrower scope wins on conflict:
`backend/AGENTS.md`, `docs/AGENTS.md`, `.github/instructions/*` > `.github/copilot-instructions.md` > this file.

## Repository

- Monorepo: `frontend/` (Vue 3 + Vuetify 4, Vite+), `backend/` (Rust 2024 + Tauri v2), `docs/` (Nuxt 4).
- Package manager: pnpm. Use `vp` for tooling (see the Vite+ section below).
- Keep the repository template-generic; no product-specific logic.
- `.env` is the source of truth for app name/version; sync with `vp run @tauri-vuetify-starter/frontend#sync:env` instead of editing version fields.

## Skills

Load the matching skill before working in an area (registry: `skills-lock.json`).

| Area                   | Skills                                                                  |
| ---------------------- | ----------------------------------------------------------------------- |
| Vue / Vite             | `vue-best-practices`, `create-adaptable-composable`, `vue-debug-guides` |
| Vuetify / i18n / Pinia | `vuetify-skilld`, `vue-i18n-skilld`, `vue-pinia-best-practices`         |
| Tests                  | `vue-testing-best-practices`                                            |
| Tauri / Rust           | `tauri-v2`, `rust-best-practices`                                       |
| Docs site              | `nuxt`                                                                  |

- If a skill is missing locally, suggest `pnpm run skills:install` (or `npx skills add <repo> --skill <name>`) and continue.
- Never commit skill caches (`.agents/`, `.claude/skills/`).

## Commands

| Task                    | Command                                                                 |
| ----------------------- | ----------------------------------------------------------------------- |
| Frontend dev / build    | `vp run dev` / `vp run build`                                           |
| Tauri app dev           | `vp run dev:tauri`                                                      |
| Type check (vize, TS 7) | `vp run type-check`                                                     |
| Lint / format / check   | `vp check` (`vp check --fix` to fix), run inside `frontend/` or `docs/` |
| Tests                   | `vp test`                                                               |
| Rust                    | `cargo check`, `cargo clippy`, `cargo test`                             |

Before finishing: `vp check` (in the changed package) and `vp run type-check` must pass, plus `cargo clippy` for Rust changes.
Formatter settings live only in the root `vite.config.ts` (`fmt`); do not add `fmt` to package configs.

## Documentation Comments (Mandatory)

New or modified symbols need English doc comments:

- TS/JS: JSDoc on functions, constants and classes (`@param`, `@returns`, `@throws`, `@example` as applicable).
- Rust: Rustdoc on functions, constants and types (`# Arguments`, `# Returns`, `# Errors`, `# Panics`, `# Examples` as applicable).

## Downstream App Specification (Fill This Section)

This is a template. When creating a concrete app, fill this in first and align app-specific work with it.

- App name / domain / target users:
- Supported platforms and release constraints:
- Core features and functional requirements:
- Non-functional requirements (performance, security, accessibility, localization, logging):
- Out of scope:
- Naming, API/command conventions, storage and error-handling policy:

<!--VITE PLUS START-->

# Using Vite+, the Unified Toolchain for the Web

This project is using Vite+, a unified toolchain built on top of Vite, Rolldown, Vitest, tsdown, Oxlint, Oxfmt, and Vite Task. Vite+ wraps runtime management, package management, and frontend tooling in a single global CLI called `vp`. Vite+ is distinct from Vite, and it invokes Vite through `vp dev` and `vp build`. Run `vp help` to print a list of commands and `vp <command> --help` for information about a specific command.

Docs are local at `node_modules/vite-plus/docs` or online at https://viteplus.dev/guide/.

## Built-in Commands vs Scripts

`vp <name>` runs a built-in command. `vp run <name>` runs a `package.json` script or a `vite.config.ts` task. Scripts cannot overwrite built-ins, so `vp dev` and `vp run dev` may do different things. Check `package.json` and `vite.config.ts` first, and run `vp run <name>` when the project defines a script or task with that name.

## Imports

Import `defineConfig` from `vite-plus` in `vite.config.ts`. Import test APIs (`describe`, `it`/`test`, `expect`, `vi`, hooks) from `vite-plus/test`, not from `vitest` or `@jest/globals`. A single `vite-plus` install provides them; `vp test` resolves its bundled Vitest 5 even if `vitest` is not in `package.json`, so run `tsc` and `vp lint` to catch leftover `vitest` imports that npm hoisting masks.

- Keep test configuration in the `test` block of `vite.config.ts` and remove `vitest.config.*` — Vitest loads `vitest.config.*` before `vite.config.ts` and ignores `test` settings in `vite.config.ts` while it exists.
- Custom matchers (`expect.extend`): declare methods directly on `interface Matchers<R extends void | Promise<void> = void | Promise<void>, T = unknown>` inside `declare module 'vite-plus/test'` with `import 'vite-plus/test'`. Keeping `declare module 'vitest'` requires a direct `vitest` dependency pinned to Vite+'s exact bundled version. Return `R` for synchronous matchers and `Promise<void>` for asynchronous matchers. Avoid legacy `Assertion<T>` declarations that return the received type, `unknown` or `any`. Keep generic defaults identical or `tsc` reports `TS2428`.
- Register jest-dom matchers with `import '@testing-library/jest-dom/vitest'` in a file listed in `test.setupFiles` or in each test file that uses them. The root entry targets Jest. For type checking, include the TypeScript setup file in `tsconfig.json` or add `@testing-library/jest-dom/vitest` to `compilerOptions.types`. The `types` entry loads declarations only. With jest-dom `<8` or `TS2428`/`TS2320` in `node_modules` `.d.ts` files, set `skipLibCheck: true` and verify matcher types in `.ts` files with `@ts-expect-error` probes. For global test types without a direct `vitest` dependency, use `"vite-plus/test/globals"` in `tsconfig.json` `types` instead of `"vitest/globals"`.
- Migrating from Jest? Follow `node_modules/vite-plus/docs/guide/migrate-jest.md`: `vp migrate` does not convert Jest tests or config. Move `jest.config.*` into `test` in `vite.config.ts` (merge `setupFiles` + `setupFilesAfterEnv` into `test.setupFiles`), convert `jest.*` to `vi` from `vite-plus/test`, rewrite `moduleNameMapper` aliases/extension regexes (anchor with `^.*` and absolute paths), remove `'jest'` from `tsconfig` `types`, and uninstall `jest`, `ts-jest`/`babel-jest`, `@types/jest`, and `jest-environment-*`.

## Running Scripts

Run TypeScript and JavaScript files with `vpx <file>`, for example `vpx ./scripts/seed.ts --dry-run`. It handles enums, decorators, JSX, and tsconfig `paths`, so do not add `tsx` or `ts-node` to run scripts. `vpx --watch <file>` reruns the file when a file it uses changes, in place of `tsx watch`. `vp node <file>` runs plain Node.js.

## Tool Versions

Run `vp toolchain` to show versions and relationships in the active Vite+
release. Add a tool name to select part of the graph. For example, run
`vp toolchain vite`. Use `--global` to ignore the local `vite-plus` package. Use
`vp why <package>` to show the package-manager dependency graph.

## Review Checklist

- [ ] Run `vp install` after pulling remote changes and before getting started.
- [ ] Run `vp check` and `vp test` to format, lint, type check and test changes.
- [ ] Check if there are `vite.config.ts` tasks or `package.json` scripts necessary for validation, run via `vp run <script>`.
- [ ] If setup, runtime, or package-manager behavior looks wrong, run `vp env doctor` and include its output when asking for help.

<!--VITE PLUS END-->
