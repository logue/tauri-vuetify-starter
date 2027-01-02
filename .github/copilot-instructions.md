# Tauri Vue3 Template — AI Agent Instructions

## Architecture

**Tauri v2 desktop app** — Vue 3 (TypeScript) frontend + Rust backend, pnpm monorepo.

| Layer     | Location        | Key Tech                             |
| --------- | --------------- | ------------------------------------ |
| Frontend  | `frontend/src/` | Vue 3, Vuetify 4, Pinia, vue-i18n 11 |
| Backend   | `backend/src/`  | Rust (edition 2024), Tauri v2        |
| Docs site | `docs/`         | Nuxt 3 Content (separate workspace)  |

**Prerequisites**: Node.js ≥ 24, pnpm ≥ 10, Rust ≥ 1.94, Tauri CLI

> **Template note**: This is a base template project. Downstream projects fork this repo and customize `.env`. Keep the template generic — no project-specific logic should be added here.

## Build & Test Commands

```bash
# Install (repo root)
pnpm install

# Development — hot reload for frontend + Rust
pnpm run dev:tauri

# Frontend only
pnpm run dev

# Type-check / lint
pnpm run type-check
pnpm run lint

# Tauri builds
pnpm run build:tauri                     # current platform
pnpm --filter frontend build:tauri:mac   # macOS Universal binary (Apple Silicon + Intel)
./scripts/docker/docker-build.sh x64    # Linux via Docker (see docs/content/en/build-linux-docker.md)
pnpm run package:chocolatey              # Windows .nuspec
pnpm run package:homebrew               # macOS .rb formula

# Rust only
cd backend && cargo test
cd backend && cargo build --release
```

## Critical Conventions

### Skills Reference (Mandatory)

When handling tasks, always check and use relevant skills based on `skills-lock.json` before implementation.

- Prefer each skill's `SKILL.md` as the entry point.
- Use the linked `references/*.md` files when deeper details are required.
- If skill guidance conflicts with directory-level instructions (`backend/AGENTS.md`, `docs/AGENTS.md`, `.github/instructions/*`), follow the narrower-scope instruction.
- Do not assume local skill directories exist in a fresh clone.
- If a required skill is missing locally, suggest opt-in setup commands:

```bash
npx skills list
npx skills add https://github.com/antfu/skills --skill nuxt
npx skills add https://github.com/nodnarbnitram/claude-code-extensions --skill tauri-v2
npx skills add https://github.com/hyf0/vue-skills --skill vue-best-practices
npx skills add https://github.com/harlan-zw/vue-ecosystem-skills --skill vue-i18n-skilld
npx skills add https://github.com/harlan-zw/vue-ecosystem-skills --skill vuetify-skilld
```

### Version & Config — `.env` is the Source of Truth

All app metadata (name, version, URLs, author) lives in [.env](.env). When changing the version, run `scripts/sync-version.sh` (or `scripts/update-version.ps1`) — this syncs to `Cargo.toml`, `package.json`, and `tauri.conf.json`. **Never edit those files directly.**

### Rust Backend

**Adding a new command** — add to [backend/src/command.rs](backend/src/command.rs), then register in [backend/src/main.rs](backend/src/main.rs):

```rust
#[tauri::command]
async fn my_command(app: AppHandle, param: String) -> Result<String, String> {
    send_log_with_handle(&app, LogLevel::Info, "Starting my_command");
    // ...
    Ok(result)
}
```

- **Logging**: Use `send_log_with_handle(&app, LogLevel::Info, "…")` from [backend/src/lib.rs](backend/src/lib.rs). Never use `println!`.
- **Date/time**: Use `jiff` crate (not `chrono`).
- **Errors**: Add variants to `AppError` in [backend/src/error.rs](backend/src/error.rs) (thiserror-based). Tauri commands must return `Result<T, String>`.
- **Module privacy**: Keep modules private; re-export only public API via `lib.rs`.

### Frontend

**UI strings** — must be added to **all 6 locale files**: `frontend/src/locales/{en,ja,fr,ko,zhHans,zhHant}.yaml`. Never hard-code display text.

**Calling Tauri commands**:

```typescript
import { invoke } from '@tauri-apps/api/core';
const result = await invoke<string>('my_command', { param: 'value' });
```

**HTTP requests** — use `unified-network` (already configured), not native `fetch`.

**State management**:

- `ConfigStore` — theme + locale (persisted via `pinia-plugin-persistedstate`)
- `GlobalStore` — transient UI state (loading, progress, messages)

**pnpm scoping**: Always `pnpm --filter frontend <cmd>` for frontend-only operations.

## Key Files

| File                                                                               | Purpose                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------- |
| [backend/src/command.rs](backend/src/command.rs)                                   | Tauri commands — add new commands here         |
| [backend/src/main.rs](backend/src/main.rs)                                         | App entry — register commands + plugins        |
| [backend/src/error.rs](backend/src/error.rs)                                       | `AppError` variants                            |
| [backend/src/lib.rs](backend/src/lib.rs)                                           | Public API: `send_log_with_handle`, `LogLevel` |
| [frontend/src/components/MainContent.vue](frontend/src/components/MainContent.vue) | Main UI component                              |
| [.env](.env)                                                                       | App metadata & version (source of truth)       |

## Platform Build Docs

See `docs/content/en/` for detailed platform guides:

- [build-linux.md](docs/content/en/build-linux.md) / [build-linux-docker.md](docs/content/en/build-linux-docker.md)
- [build-macos.md](docs/content/en/build-macos.md)
- [build-windows.md](docs/content/en/build-windows.md)
- [publishing.md](docs/content/en/publishing.md) — Chocolatey & Homebrew packaging

## Notes

- `AI_INSTRUCTIONS.md` in the repo root is a legacy migration guide for converting the original image app to this template — it can be ignored for regular development.
- Platform-specific Rust code: `#[cfg(target_os = "macos")]` / `#[cfg(windows)]`.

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
