---
name: project-planning
description: Plan a single-user MVP for a tech demo app in this monorepo. Use before writing any app code; output PLAN.md under apps/<slug>/.
---

# Project planning

Write a short, opinionated plan for one demo app, then stop. Implementation comes after the plan is written to `apps/<slug>/PLAN.md`.

## Stance

- MVP-first. Optimize for a vertical slice one person can run and understand, not a platform.
- Use Bun as the runtime and package manager.
- Start from an official scaffold with `bunx create-*`. Do not invent a custom project skeleton when a scaffold exists.
- Before any install, the app must have `bunfig.toml` with:

  ```toml
  [install]
  minimumReleaseAge = 259200
  ```

- Use shadcn/ui in a minimalist style for UI.
- Prefer prebuilt libraries and components over bespoke implementations.
- Choose one opinionated framework and commit to it. Do not mix competing stacks in the same app.
- Add tests only for critical logic. Skip test theater and exhaustive coverage of glue or UI chrome.
- If git hooks are needed, use them for formatting only.

## Output

Write `apps/<slug>/PLAN.md` with these sections, in this order:

1. **Goal** — one or two sentences on what this demo should make obvious.
2. **Single-user MVP + outs** — the smallest path a single user can complete, plus explicit non-goals (what is out of scope).
3. **Vertical-slice task list** — ordered tasks that produce a working slice end to end. No work that is only useful later.
4. **Stack** — the chosen framework and key libraries, each with a one-line rationale.
5. **Deferred items** — ideas that are intentionally postponed, so they are not sneaked into the first PR.

Do not implement in the planning step. The plan is done when those five sections are written and the outs are clear.
