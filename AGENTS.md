# career-market: agent guide

README.md explains how the parts fit together; docs/UI-RULEBOOK.md holds the
interface rules.

## Proving a change

- `pnpm typecheck`, `pnpm lint` and `pnpm test`. For the API integration
  tests, set `TEST_DATABASE_URL` to a scratch Postgres you may wipe.
- Web changes: also `pnpm web:check-ui`, `pnpm web:build` and
  `pnpm web:test-phone`.

## Boundaries

- Job data comes from krill. This repository never scrapes a job board.
- A production deploy (`deploy/deploy-main.sh`) is its own step. Never
  deploy from a task unless the task says so.

## Lab principles (Tiny Experiments)

- Keep the scope small and the architecture as simple as it can be.
- No accounts unless the experiment needs them.
- Build it accessible.
- Credit every data source in the interface and the README.
- AI-generated audio and visual assets are allowed.

## Working rules

- One pull request per user-visible capability, kept reviewable with small
  commits. Split only for a different risk, a different area, or a part that
  should merge early. Put screenshots or a short recording of every visible
  change in the pull request.
- Build the approach the task names. Do not offer alternative approaches or
  wait for a choice.
- Verify your own work before you report: typecheck, lint and tests, then use
  the change the way a person would. Run on your own ports, never the
  project's default development ports. Never start, stop or remove shared
  containers. Stop what you started and delete scratch data when you finish.
- Never change a real external system to test a change. When a check needs
  one, write it up as a "manual test" with numbered steps for the maintainer.

## Code conventions (TypeScript repositories)

- TypeScript and React, 2-space indent.
- Parse every external input with Zod: request bodies, query strings, socket
  messages and third-party responses.
- Structured logging only. No `console.log` in application code.
- Comments only where the why is not obvious.
- One config module reads environment variables; everything else imports it.
  Never edit `.env`; only the maintainer does.

## Commits

- `<type>(<scope>): <summary>` with type feat, fix, refactor, perf, test,
  docs, chore, build or ci. The scope names the area, never a whole layer
  such as `backend`.
- Atomic commits. Check `git status` first and stage each path by name.

## Git safety

- No destructive git operations (`reset --hard`, `clean -f`, restoring files
  to older commits), no amended commits and no skipped hooks without the
  maintainer's written word.
- Force-push only with `--force-with-lease`, only to your own pull request
  branch, after bringing it up to date with the main branch.
