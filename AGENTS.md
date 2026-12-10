# AGENT.md

This file defines repository-wide common rules for AI coding agents.

---

## Scope and Priority

Use rules in this order:

1. Directory-specific AGENT.md (frontend/, docs/, backend/) when present
2. Instructions under .github/instructions/\* and .github/copilot-instructions.md
3. This root AGENT.md

When rules conflict, prefer the rule with narrower scope.

---

## Repository Baseline

- Monorepo: frontend (Vue/Vite), backend (Rust/Tauri), docs (Nuxt)
- Package manager: pnpm only
- Keep this repository template-generic; do not add product-specific logic
- .env is the source of truth for app metadata/version; do not manually desync version fields

---

## Agent Skills Policy (Template)

- Do not commit local skill caches/directories (for example: `.agents/`, `.claude/skills/`).
- Treat `skills-lock.json` as the repository-level skill registry (source, path, and hash metadata).
- Prefer reproducible, opt-in setup for local environments:
  - `npx skills list`
  - `npx skills add <repo-url> --skill <skill-name>`
  - `npx skills update`
- If a required skill is not available locally, propose the install command and continue with repository instructions without blocking work.
- Do not assume local skill files exist in a fresh clone.

---

## Downstream App Specification (Fill This Section)

This repository is a template. When it is used for a concrete app, fill in this section first.

### App Profile

- App name:
- Domain/business context:
- Target users:
- Supported platforms: (Windows/macOS/Linux)
- Release constraints: (offline support, enterprise policy, etc.)

### Core Features

- Feature 1:
- Feature 2:
- Feature 3:

### Functional Requirements

- FR-1:
- FR-2:
- FR-3:

### Non-Functional Requirements

- Performance:
- Security:
- Accessibility:
- Localization:
- Observability/logging:

### Out of Scope

- Explicitly excluded items:

### Project-Specific Decisions

- Naming/domain terms:
- API/command naming conventions:
- Storage and data retention policy:
- Error handling policy:

Rule: Before implementing app-specific features, check this section and align implementation decisions with it.

---

## Documentation Comment Rule (Mandatory)

For all generated code, documentation comments in English are mandatory.

### TypeScript / JavaScript

Add JSDoc-compliant comments for generated:

- functions (including exported arrow functions)
- constants
- classes

Use tags when applicable:

- @param
- @returns
- @throws
- @example

### Rust

Add Rustdoc comments for generated:

- functions
- constants
- types (struct, enum, trait)

Use sections when applicable:

- # Arguments
- # Returns
- # Errors
- # Panics
- # Examples

This applies to newly created symbols and symbols modified during refactoring.

---

## Directory Guides

- frontend/: frontend/AGENT.md
- docs/: docs/AGENT.md
- backend/: backend/AGENT.md

## Linting and formatting

- After making code changes, run `npx oxlint --fix`, then run `npx oxfmt`.
- Before finishing, run `npx oxlint --deny-warnings --format=agent`.

<!--VITE PLUS START-->

# Using Vite+, the Unified Toolchain for the Web

This project is using Vite+, a unified toolchain built on top of Vite, Rolldown, Vitest, tsdown, Oxlint, Oxfmt, and Vite Task. Vite+ wraps runtime management, package management, and frontend tooling in a single global CLI called `vp`. Vite+ is distinct from Vite, and it invokes Vite through `vp dev` and `vp build`. Run `vp help` to print a list of commands and `vp <command> --help` for information about a specific command.

Docs are local at `node_modules/vite-plus/docs` or online at https://viteplus.dev/guide/.

## Built-in Commands vs Scripts

`vp <name>` runs a built-in command. `vp run <name>` runs a `package.json` script or a `vite.config.ts` task. Scripts cannot overwrite built-ins, so `vp dev` and `vp run dev` may do different things. Check `package.json` and `vite.config.ts` first, and run `vp run <name>` when the project defines a script or task with that name.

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
