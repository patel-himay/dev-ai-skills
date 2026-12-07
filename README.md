# dev-workflow-skills

A plugin marketplace for Claude with one plugin per category, so you install only the groups you need.

| Plugin | Skill | What it does |
|---|---|---|
| `workflow` | `git-commit` | Generates a Conventional Commits message from staged changes |
| `workflow` | `project-documentation` | Writes or restructures a project's `README.md` and `docs/` folder |
| `engineering` | `gof-design-patterns` | Picks the right Gang of Four pattern for a design, refactor or review, and flags misuse |

## Install

**claude.ai / desktop app (your account):** Customize → Plugins → Add → Add marketplace → enter `patel-himay/dev-ai-skills`, then **Add** the plugins you want.

**Organization (Owner):** Organization settings → Plugins & skills → Marketplaces → Add → Sync from GitHub / Sync from GitLab. Then set each plugin's access in Inventory.

**Claude Code CLI:**

```
/plugin marketplace add patel-himay/dev-ai-skills
/plugin install workflow@dev-workflow-skills
/plugin install engineering@dev-workflow-skills
```

**Other agents (Cursor, Codex, …):**

```bash
npx skills add patel-himay/dev-ai-skills --skill git-commit
```

## Layout

```
.claude-plugin/marketplace.json      # lists every plugin, one per category
skills/<category>/<name>/SKILL.md    # the skill itself
```

## Add a skill

1. Create `skills/<category>/<name>/SKILL.md` (frontmatter `name` must equal `<name>`).
2. In `.claude-plugin/marketplace.json`, bump the category's `version`. For a new category, copy an existing entry and change its `name`, `description` and `skills` path.
3. Push, then **Check for updates** on the marketplace in Claude (or wait for auto-sync).

## Update a skill

Edit its `SKILL.md`, bump the category's `version` in `marketplace.json`, and push.
