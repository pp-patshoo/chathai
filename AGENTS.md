# AGENTS.md — ChaTHAI

ChaTHAI is an offline desktop app (Electron + React + TypeScript) that teaches
programming to absolute beginners. Python runs in the browser via Pyodide in a
Web Worker. Lesson content is Thai; UI labels are English. No server, no login.

**Current phase: Phase 0 — Technical spike** (update this line when the phase changes)

## Read first
- `docs/SPEC.md` is the single source of truth. Before any task, read the
  sections relevant to it. Key sections:
  §4 project layout · §5 architecture/IPC/worker protocol · §6 data & profiles ·
  §7 lesson file format · §8 UI/UX & color tokens · §9 running & checking code ·
  §10 progress rules · §11 visualizer · §15 phase checklists
- Start every session with `git status` and `git log -5` to see where work stopped.

## Golden rules
1. **Small, scoped changes.** One task per session. Do not refactor unrelated code.
2. **Offline-first.** No runtime network requests except electron-updater.
   No CDN URLs. Fonts and Pyodide are bundled locally.
3. **Free & open source only.** Do not add a dependency without asking first.
   Allowed licenses: MIT, Apache-2.0, BSD, ISC, MPL-2.0, OFL-1.1, CC0, CC BY 4.0.
   No paid services, no telemetry, no analytics.
4. **Language split.** UI strings in English, only via
   `src/renderer/src/i18n/strings.ts`. Learner-facing explanations (errors,
   hints, check results) in Thai, via `i18n/errors-th.ts` or lesson files.
5. **Contracts are frozen unless SPEC changes.** Do not change the lesson format,
   profile schema, settings schema, IPC API, or worker protocol without updating
   `docs/SPEC.md` (incl. §17 Change Log) and bumping `schemaVersion` with a migration.
6. **Electron security.** `contextIsolation: true`, `nodeIntegration: false`,
   `sandbox: true`. Renderer never touches Node APIs. Validate every IPC argument.
   Every file path must resolve inside the data root (`Documents/ChaTHAI`).
7. **Python only in the worker.** Never block the renderer main thread. Keep
   COOP/COEP headers so `crossOriginIsolated` stays true.
8. **Never write to the real user data folder in tests.** Use a temp directory.
9. **Do not edit generated or vendor files:** `src/renderer/public/pyodide/`,
   `out/`, `dist/`, `node_modules/`.
10. **When unsure, stop and ask.** Do not invent features or requirements that
    are not in SPEC. List assumptions explicitly.

## Commands
| Task | Command |
|---|---|
| Install (also copies Pyodide) | `npm install` |
| Run app (dev) | `npm run dev` |
| Type check | `npm run typecheck` |
| Lint & format check | `npm run lint` |
| Unit tests | `npm test` |
| Python helper tests | `npm run test:py` |
| E2E smoke test | `npm run test:e2e` |
| Validate lessons | `npm run lint:lessons` |
| Windows build | `npm run dist:win` |

If a script does not exist yet, it is created during Phase 0 as defined in SPEC §16.

## Definition of done
- `npm run typecheck`, `npm run lint`, and `npm test` pass.
- New logic in parser, checker, normalizer, merge, or progress rules has unit tests.
- Behavior changes are reflected in `docs/SPEC.md` and the §17 Change Log.
- Finish with a short summary: what changed, files touched, how to verify
  manually (step by step), known limitations, and a proposed commit message.

## Code conventions
- TypeScript `strict`. No `any`; use `unknown` and narrow.
- React function components and hooks. Global state lives in Zustand stores
  under `src/renderer/src/stores/`.
- Styling: CSS Modules + CSS variables from `theme/tokens.css`. Sizes in `rem`.
  No hard-coded colors. Never put white text on `--color-primary`.
- Files: `kebab-case.ts`; React components: `PascalCase.tsx`.
- Shared types and the lesson parser live in `src/shared/`.
- Python helpers live in `src/renderer/worker/py/*.py`, imported with `?raw`.
  They must run on the pinned Pyodide Python version and use only the stdlib.
- Code comments in English. Thai is allowed in content and message strings.
- Write files atomically (write `.tmp`, then rename).

## Git
- Conventional Commits: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.
- Do not commit, push, or tag unless explicitly asked; propose a commit message instead.
- Two AI tools (Codex, Antigravity) are used on this repo, one at a time.
  Always leave the working tree in a buildable state at the end of a session.

## Writing or converting lessons
- Follow SPEC §7 exactly, then run `npm run lint:lessons`.
- Thai, friendly, plain language for absolute beginners. One concept per `##` step.
- Each lesson: at least one `python run` example; a `mermaid` diagram wherever
  control flow matters; at least one `exercise` with ≥2 tests, 2–3 progressive
  hints, and a `solution`; quizzes are optional but need an `id`.
- `choice` quiz `answer` is a 0-based index.
- Never rename a published lesson/exercise/quiz `id`; learner progress is keyed by id.
- Content must be original or compatible with CC BY 4.0.