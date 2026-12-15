# fictionary

## Git, CI and deploy rules

`main` is production. Vercel deploys every merge to `main` to production, and builds a preview for every PR.

- Never push to `main` directly and never force-push it. Every change goes through a pull request.
- One session, one branch, one PR. Keep the `claude/...` branch a session starts on; if you name a branch yourself, use `feat/`, `fix/`, `chore/`, `docs/` or `hotfix/` plus a short slug.
- Start from the latest `main` and keep each PR to one purpose; put unrelated work in a separate PR.
- Before pushing, run the checks below and fix what fails. If a tool is missing in your environment, say so in the PR instead of skipping it quietly.
- Finish by opening a PR into `main` (as a draft if unfinished). Title: a plain summary. Body: what changed, how you checked it, and what you could not check.
- CI (`.github/workflows/ci.yml`) must be green before merge. Never skip, disable or loosen a lint rule or test to make it pass.
- Merging is the owner's call: squash and merge, then delete the branch.
- If another open PR edits the same files, name it in your PR.
- Never commit secrets (`.env*`), build output or dependency folders.
- CI runs lint and the server tests; the Vercel preview is the build check. Run the Playwright tests (`npm run test:e2e`) yourself for UI changes.

### Checks to run before pushing

```bash
npm ci
npm ci --prefix server   # the server has its own packages
npm run lint
npm test
npm run test:e2e   # Playwright, before UI changes
```
