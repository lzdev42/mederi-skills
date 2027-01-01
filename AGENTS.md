# AGENTS.md — mederi-skills repository guide

This repository is the **single source of built-in skills** for the Mederi AI agent app.
Everything synced from this repo is treated as built-in on the user's machine —
adding or removing a skill here adds or removes a built-in skill in the product.
No product code changes are ever needed for skill changes.

## What is a skill?

A skill is a **top-level directory** in this repository containing at minimum a
`SKILL.md` file:

```
<skill-name>/
├── SKILL.md          # required — the skill's full workflow document
└── ...               # optional — references/, scripts/, assets/, anything
```

- `SKILL.md` starts with a YAML frontmatter block:

  ```yaml
  ---
  name: my-skill
  description: One paragraph telling the agent when to load this skill.
  ---
  ```

- The `name` field must match the directory name.
- The `description` is what the agent sees when deciding whether to load the
  skill, so describe *when to use it*, not what it contains.
- The body of `SKILL.md` is the workflow itself — written for the agent, mounted
  into its context when the skill is loaded.
- A skill may stay a single `SKILL.md` forever, or grow extra files
  (`references/*.md`, `scripts/*.sh`, images, anything). Both are fine — the
  client syncs the whole directory.

## skills.json — the manifest

`skills.json` at the repository root declares the current skill list and version:

```json
{
  "version": "2027.01.01",
  "skills": ["prd-writing", "plan-writing", "..."]
}
```

- `version`: any non-empty string. The client compares it with the last synced
  version; if unchanged, nothing is downloaded. **Bump it on every change to the
  skill list or any skill content.**
- `skills`: directory names to sync. Only directories listed here are synced.

### When you change anything, follow this checklist

| You did | What to update |
|---|---|
| Added a new skill directory | Add its name to `skills` + bump `version` |
| Deleted a skill directory | Remove its name from `skills` + bump `version` |
| Edited any file inside a skill | Bump `version` (no list change needed) |

Commit both the change and `skills.json` together. A stale `version` means users
keep the old content forever; a stale `skills` list means new skills are never
delivered.

## Syncing behavior (for reference)

- The client fetches `skills.json` from the CDN on refresh/startup, compares
  `version` with the locally recorded one, and only downloads the repository
  archive when the version changed.
- Each listed skill directory is fully replaced on the user's machine —
  files removed from the repo disappear locally too. Do not rely on local edits
  to synced skill directories persisting.
- Users can disable a built-in skill in the app, but cannot uninstall it;
  uninstall protection follows from the synced state, not from a hardcoded list.

## Rules

- One skill per top-level directory; no nesting skills inside skills.
- Do not rename a skill directory without also renaming it in `skills` and
  bumping `version` (a rename is delete + add).
- Keep `SKILL.md` in English or Chinese as appropriate for its audience —
  agents read both.
- This file, `skills.json`, `LICENSE`, and `.gitignore` live at the root and are
  not skills.
