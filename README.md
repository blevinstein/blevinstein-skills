# blevinstein-skills

Personal agent skills plugin for Claude Code, Cursor, and Codex.

## Install

### Claude Code

**Docs:** [Plugins](https://code.claude.com/docs/en/plugins) · [Marketplaces](https://code.claude.com/docs/en/plugin-marketplaces) · [Discover & install](https://code.claude.com/docs/en/discover-plugins)

The repo's `.claude-plugin/marketplace.json` catalogs this plugin as a
single-entry marketplace, so you can install it like any other Claude Code
plugin.

From a local clone:

```
/plugin marketplace add ~/dev/blevinstein-skills
/plugin install blevinstein-skills@blevinstein-skills
/reload-plugins
```

Or directly from GitHub once published:

```
/plugin marketplace add blevinstein/blevinstein-skills
/plugin install blevinstein-skills@blevinstein-skills
```

For quick development without installing, use `--plugin-dir`:

```bash
claude --plugin-dir ~/dev/blevinstein-skills
```

Verify with `/plugin` (Installed tab) or invoke `/blevinstein-skills:datadog-api`.

### Cursor

**Docs:** [Plugins → Test plugins locally](https://cursor.com/docs/plugins#test-plugins-locally) · [Plugin reference](https://cursor.com/docs/reference/plugins)

Cursor automatically loads plugin directories under `~/.cursor/plugins/local/`.
Symlink the repo in:

```bash
mkdir -p ~/.cursor/plugins/local
ln -s ~/dev/blevinstein-skills ~/.cursor/plugins/local/blevinstein-skills
```

Then in Cursor: **Cmd+Shift+P** → `Developer: Reload Window`.

Verify in **Cursor Settings → Rules** (skills appear in the "Agent Decides"
section).

### Codex

**Docs:** [Plugins](https://developers.openai.com/codex/plugins) · [Build plugins](https://developers.openai.com/codex/plugins/build)

Add a personal marketplace entry pointing at this repo. Create or edit
`~/.agents/plugins/marketplace.json`:

```json
{
  "name": "personal",
  "interface": { "displayName": "Personal Plugins" },
  "plugins": [
    {
      "name": "blevinstein-skills",
      "source": {
        "source": "local",
        "path": "./dev/blevinstein-skills"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Productivity"
    }
  ]
}
```

(`source.path` is relative to the marketplace root, which is the parent of
`.agents/` — i.e. `~/` — so `./dev/blevinstein-skills` resolves to
`~/dev/blevinstein-skills`.)

Then in Codex CLI:

```
/plugins
```

Select **Personal Plugins** → `blevinstein-skills` → **Install plugin**.

Or, once published, use the CLI to add directly from GitHub:

```bash
codex plugin marketplace add blevinstein/blevinstein-skills
```

---

## Namespacing

When loaded as a plugin, skills are invoked with a namespace prefix:
`/blevinstein-skills:datadog-api` (Claude Code) or `@blevinstein-skills:datadog-api`
(Codex). The model still invokes them automatically based on each
`SKILL.md` `description` — namespacing only affects user-typed invocations.

## Adding a new skill

1. Create `skills/<skill-name>/SKILL.md` with frontmatter (`name`, `description`).
2. Add any helper scripts/references in the skill folder.
3. Run `/reload-plugins` (Claude Code) or reload your editor (Cursor/Codex).
