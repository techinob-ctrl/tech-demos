# tech-demos

Daily tech demo playground. One bookmarked library or tool gets a small, runnable app so it is easy to see what the tech actually feels like.

This is a sticky monorepo: every demo lives here. Do not create a new repository per pick.

## Layout

```
apps/<slug>/                 # one self-contained demo app per pick
apps/<slug>/PLAN.md          # MVP plan written before implementation
skills/project-planning/     # planning recipe cloud agents must follow
tracking/seen-bookmarks.json # scout state (proposed / approved / built / skipped)
AGENTS.md                    # rules for cloud agents working in this repo
bunfig.toml                  # root Bun install policy (minimumReleaseAge)
```

## Run a demo

Each app under `apps/<slug>/` is self-contained:

```bash
cd apps/<slug>
bun install
bun run dev
```

Use Bun as the runtime and package manager. Every app must include its own `bunfig.toml` with `minimumReleaseAge = 259200` before any install.
