# okane-plus

Offline Android budget app (React Native, Expo SDK 58, TypeScript, `expo-sqlite`). Recurring expenses and incomes, safe-to-spend, forecast, multiple accounts and currencies. No backend, no login, no network needed.

Design spec: `docs/superpowers/specs/2026-12-15-okane-plus-design.md`. Rules: `CONVENTIONS.md`.

## Agent instructions
- Follow `CONVENTIONS.md` (git flow, Conventional Commits, no AI credit lines in commits, PRs or issues).
- Never force-push, delete branches, or merge into `main` without the PO's explicit approval. Never push or open PRs to `main` unless the owner explicitly asks.
- Money is integer minor units plus an ISO 4217 code; never floats.
- Keep dependencies, RAM use and APK size minimal.
- Debug root causes before fixing.
- Tests: Jest for calculations, Maestro for on-device flows. No Playwright (no web target).
