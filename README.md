# dev-workflow-skills

A plugin marketplace for Claude with one plugin per skill, so you install only the ones you need.

| Plugin | Category | What it does |
|---|---|---|
| `git-commit` | workflow | Generates a Conventional Commits message from staged changes |
| `project-documentation` | workflow | Writes or restructures a project's `README.md` and `docs/` folder |
| `gof-design-patterns` | engineering | Picks the right Gang of Four pattern for a design, refactor or review, and flags misuse |

## Install

**claude.ai / desktop app (your account):** Customize → Plugins → Add → Add marketplace → enter `patel-himay/dev-ai-skills`, then **Add** the plugins you want.

**Organization (Owner):** Organization settings → Plugins & skills → Marketplaces → Add → Sync from GitHub / Sync from GitLab. Then set each plugin's access in Inventory.

**Claude Code CLI:**

```
/plugin marketplace add patel-himay/dev-ai-skills
/plugin install git-commit@dev-workflow-skills
```

**Other agents (Cursor, Codex, …):**

```bash
npx skills add patel-himay/dev-ai-skills --skill git-commit
```

## Layout

```
.claude-plugin/marketplace.json                    # lists every plugin
skills/<category>/<name>/.claude-plugin/plugin.json
skills/<category>/<name>/skills/<name>/SKILL.md    # the skill itself
```

## Add a skill

1. Pick a category (`engineering`, `workflow`, or a new one) and create `skills/<category>/<name>/skills/<name>/SKILL.md` (frontmatter `name` must equal `<name>`).
2. Add `skills/<category>/<name>/.claude-plugin/plugin.json` with the same `name`.
3. Add an entry to `.claude-plugin/marketplace.json` with `"source": "./skills/<category>/<name>"`.
4. Push, then **Check for updates** on the marketplace in Claude (or wait for auto-sync).

## Update a skill

Edit its `SKILL.md`, bump `version` in both `plugin.json` and `marketplace.json`, and push.
