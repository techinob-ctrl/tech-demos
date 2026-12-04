# Agent rules

These rules apply to every cloud agent and automated change in this repository.

## Scope

- Only add or update files under `apps/<kebab-slug>/` for the approved demo.
- Never create a new GitHub (or other) repository for a demo. This monorepo is the only place demos land.
- Do not touch `tracking/` except when a task explicitly says to update `tracking/seen-bookmarks.json`.
- Do not rewrite root docs, skills, or tooling unless the task explicitly asks for that change.

## Plan first

1. Read and follow `skills/project-planning/SKILL.md`.
2. Write `apps/<slug>/PLAN.md` in that app folder before implementing.
3. Keep the plan to a single-user MVP, then implement only what the plan lists.

## App shape

- One demo per kebab-case slug: `apps/<kebab-slug>/`.
- Each app must be self-contained. From that folder, `bun install && bun run dev` is enough to run it.
- Bun is the runtime and package manager. Do not introduce npm, yarn, pnpm, or Node-only package scripts as the primary workflow.
- Before any install in an app, add `apps/<slug>/bunfig.toml` with:

  ```toml
  [install]
  minimumReleaseAge = 259200
  ```

- Start from an official scaffold via `bunx create-*`. Do not hand-roll a framework boilerplate when a scaffold exists.
- Use shadcn/ui in a minimalist style for UI. Prefer prebuilt components over bespoke chrome.
- Pick one opinionated framework for the app and stay on it.

## Pull requests

- Open one pull request per demo.
- Every PR **must** include at least one screenshot **and** at least one video of the running app. These are mandatory validation artifacts, not optional extras. A PR without both is incomplete.
- Keep the diff inside `apps/<kebab-slug>/` plus the required plan and validation artifacts for that demo.
