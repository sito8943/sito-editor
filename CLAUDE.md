# sito-editor

Agentic programming workbench (Tauri desktop app) with a lightweight text editor and file tree. Not a Markdown editor; no rendered-preview architecture.

Roadmap: `ROADMAP.md` (pointer only, read on demand). Also on demand: `PROJECT_CONTEXT.md` (task-routing table: start from the owner named there), `ARCHITECTURE_RULES.md` (read before any code change), `AGENTS.md`.

## Stack
- Tauri 2 (Rust edition 2021, `src-tauri/`), React 19, TypeScript 5.8, Vite 7, pnpm 10.
- CodeMirror 6 (editor), xterm.js 6 or ghostty-web 0.4 (terminal engines), FontAwesome 7.
- @sito/ui, @sito/plugin-workspace, @sito/commands, @sito/feature-usage, @sito/file-icons; local plugin `tauri-plugin-sito-workspace`.

## Commands
- Dev (web): `pnpm dev`; app: `pnpm tauri dev`
- Build web: `pnpm build 2>&1 | tail -40`; app bundle: `pnpm tauri build`
- Rust check: `cd src-tauri && cargo check -q`; tests: `cargo test -q` (no JS test runner configured)
- No lint script. Typecheck is `tsc` inside `build`.

## Structure
- `src/app` - app wiring (App.tsx, commands, hooks, usage).
- `src/features/{agents,editor,explorer,navigation,search,terminal,workbench}` - product behavior, each exposing a public API via `index.ts`.
- `src/shared` - cross-feature code only (components, services, settings, usage, utils).
- `src/lang` - user-facing strings; `src/styles/theme.css` - semantic tokens.
- `src-tauri/src/{terminal,agents,git,lib,main}.rs` - native PTY host, agent processes, git.
- `patches/` - pnpm patches; `homebrew/`, `scripts/` - packaging.

## Conventions
- Features never import another feature's internals. UI leaves never call Tauri directly; use `@sito/plugin-workspace` or explicit plugin bindings.
- Reuse `@sito/ui` before new primitives; plain CSS, one stylesheet per component/view, scoped by root class.
- CodeMirror owns editing (no parallel textarea). Document state keyed by path/URI; never overwrite externally changed files without a conflict flow.
- Terminal: PTY lives behind `src-tauri/src/terminal.rs`; render via `src/features/terminal/engines.ts`; never hand-roll emulation. Agent integrations use typed adapters; never scrape terminal output.
- Blocking filesystem work off Tauri's async executor; commands return structured errors; destructive ops need confirmation.
- Existing repo policy (AGENTS.md): do not run scripts/builds/tests/installs/dev servers unless the developer authorizes that exact command; give commands instead. Ask before touching pre-existing git changes; never commit unless asked. If an owner isn't documented, say: `No conozco este proyecto lo estudio primero?`
- Not published to npm (`private`). Releases: version branch, `CHANGELOG.md` with hashes, PR merged with `--merge --delete-branch`.
- After finishing: `git checkout main`, `git fetch -p`, `git pull --ff-only`, build, delete `node_modules`/`src-tauri/target`/junk.

## Don't read
- `node_modules/`, `dist/`, `src-tauri/target/`, `src-tauri/gen/`, `pnpm-lock.yaml`, `src-tauri/Cargo.lock`, `.env`.
