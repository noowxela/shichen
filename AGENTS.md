# For coding agents

Single-page 时辰 explainer (Vite + React + React Three Fiber). `npm run build` type-checks and builds; `npm test` runs Vitest.

After changing `src/`, prove the page still works with [`.cursor/skills/verify-shichen/SKILL.md`](.cursor/skills/verify-shichen/SKILL.md).

| Rule | Enforced by |
| --- | --- |
| Type errors and build failures do not reach `main` | `npm run build` (`tsc --noEmit && vite build`) in CI `.github/workflows/ci.yml` |
| The 时辰 boundaries (子 spans 23:00-01:00) and HUD behaviour keep working | `npm test` in CI `.github/workflows/ci.yml` |
| The Pages build uses base `/shichen/`, local dev and preview use `/` | `vite.config.ts` (`GITHUB_ACTIONS`) |
