# Conventions

## Git flow
1. Open an issue with a task checklist and a requirement checklist.
2. Branch `feat/<issue>-<slug>` from `develop`.
3. Merge into `develop` for testing (direct merges allowed).
4. Open a PR from the same feature branch into `main`. PR only, no auto-merge. Include `Closes #<issue>`.
5. After each release merge, sync `main` back into `develop`.

Forbidden, for everyone including agents:
- Force-pushing any branch (`--force`, `--force-with-lease`, `+ref`).
- Deleting `main`, `develop` or any remote branch. Feature branches are not auto-deleted.
- Merging into `main` (locally or on GitHub) without the Product Owner's (PO) explicit approval for that merge.

Merging into `develop` is allowed.

## Issues
Keep the task and requirement checklists current: update them after every push.

## Commits
[Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.
No AI or agent credit lines in commits, PRs or issues.

## Debugging
Find the root cause (systematic debugging) before any fix. No speculative fixes.

## Code
- Clean and small: no unrequested abstractions, dead code or "for later" code.
- Money is an integer in the currency's smallest unit plus an ISO 4217 code. No floating point.
- Add a dependency only when a few lines of code cannot do the job.
- Keep RAM use and APK size low: lazy-load heavy screens, avoid large assets, check package size when adding a dependency.

## Files that stay out of git
- **Never commit:** signing keystores and their passwords, `.env` files, API keys, tokens, `google-services.json`, any personal or real budget data (databases, exports). The public repo and its history are permanent: a leaked secret must be rotated, not just deleted.
- **Never commit generated files:** `node_modules/`, build output, APK/AAB files, native build caches, logs. Dependencies come from the lockfile and builds from source.
- Keep `.gitignore` current: add a pattern in the same change that introduces a new tool or generated file. Check `git status` before every commit and never use `git add -A` blindly.
- Commit `.env.example` (names only, no values) when env vars are introduced.
