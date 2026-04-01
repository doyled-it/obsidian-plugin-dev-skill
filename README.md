# obsidian-plugin-dev

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill for building Obsidian community plugins.

## What It Covers

- Project scaffolding (manifest.json, esbuild, TypeScript)
- Obsidian API patterns (Plugin lifecycle, settings, events, DOM creation)
- Edit mode development with CodeMirror 6 (StateField, Decoration, StateEffect)
- Injecting UI above the editor
- Building and testing locally via symlink
- Publishing: release format, community plugin submission, bot validation
- Links to Obsidian developer policies and plugin guidelines

## Install

```bash
# Clone and symlink
git clone git@github.com:doyled-it/obsidian-plugin-dev-skill.git
ln -s /path/to/obsidian-plugin-dev-skill ~/.claude/skills/obsidian-plugin-dev

# Or just copy the SKILL.md
mkdir -p ~/.claude/skills/obsidian-plugin-dev
cp SKILL.md ~/.claude/skills/obsidian-plugin-dev/
```

## Usage

The skill activates automatically when you ask Claude Code to build or modify an Obsidian plugin. You can also reference it directly with `/obsidian-plugin-dev`.

## License

MIT
