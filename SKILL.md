---
name: obsidian-plugin-dev
description: Use for any work touching the Obsidian plugin API or a .obsidian/plugins folder — building, modifying, debugging, or publishing Obsidian community plugins. Triggers include scaffolding manifest.json/esbuild; Plugin onload/settings/events/commands; CodeMirror 6 edit-mode work (StateField, Decoration, StateEffect, decorations not showing in edit mode, MarkdownPostProcessor only firing in reading view); the ObsidianReviewBot or eslint-plugin-obsidianmd rejecting a submission; community-plugins.json or obsidian-releases PRs; release tag / version errors. Prefer this over a generic TypeScript session whenever the Obsidian API is involved.
---

# Obsidian Plugin Development

Build Obsidian community plugins in TypeScript using the Obsidian API and CodeMirror 6.

## Project Scaffolding

Every plugin needs these files at the repo root:

```
manifest.json         # Plugin metadata — id, name, version, minAppVersion
package.json          # Dependencies — obsidian as devDep, esbuild for build
tsconfig.json         # TypeScript config
esbuild.config.mjs    # Build script — bundles to main.js
versions.json         # Maps plugin versions to min Obsidian versions
styles.css            # Optional — plugin CSS
src/main.ts           # Entry point — exports default class extending Plugin
```

### manifest.json

```json
{
  "id": "my-plugin",
  "name": "My Plugin",
  "version": "0.1.0",
  "minAppVersion": "1.0.0",
  "description": "What this plugin does.",
  "author": "username",
  "authorUrl": "https://github.com/username",
  "isDesktopOnly": false
}
```

- `id` must be unique, cannot contain "obsidian", must match the folder name in `.obsidian/plugins/`
- `version` must be semver without `v` prefix

### Build Setup

**package.json devDependencies:** `obsidian`, `esbuild`, `typescript`, `tslib`, `@types/node`, `eslint`, `eslint-plugin-obsidianmd`, `@typescript-eslint/parser`, `@typescript-eslint/eslint-plugin`

**esbuild must externalize:** `obsidian`, `electron`, all `@codemirror/*`, all `@lezer/*`, and Node builtins. Format must be `cjs`.

Use the [official sample plugin](https://github.com/obsidianmd/obsidian-sample-plugin) `esbuild.config.mjs` and `tsconfig.json` as-is.

### Linting with eslint-plugin-obsidianmd

**Always set up the [Obsidian ESLint plugin](https://github.com/obsidianmd/eslint-plugin) before submitting for review.** The ObsidianReviewBot runs these same rules — catching issues locally saves round-trips.

Install: `npm install --save-dev eslint eslint-plugin-obsidianmd @typescript-eslint/parser @typescript-eslint/eslint-plugin`

**eslint.config.mjs:**
```javascript
import tsparser from "@typescript-eslint/parser";
import { defineConfig } from "eslint/config";
import obsidianmd from "eslint-plugin-obsidianmd";

export default defineConfig([
  ...obsidianmd.configs.recommended,
  {
    files: ["**/*.ts"],
    languageOptions: {
      parser: tsparser,
      parserOptions: { project: "./tsconfig.json" },
      globals: {
        document: "readonly",
        HTMLElement: "readonly",
        HTMLInputElement: "readonly",
        MutationObserver: "readonly",
      },
    },
    rules: {
      "import/no-extraneous-dependencies": "off", // @codemirror/* are externalized, not listed as deps
      "@typescript-eslint/require-await": "error", // bot requires async methods to have await
    },
  },
]);
```

Add `"lint": "eslint src/"` to package.json scripts. Run `npm run lint` before every commit and before submitting to obsidian-releases.

**Key rules the bot enforces:**
- `obsidianmd/ui/sentence-case` — all UI strings must use sentence case
- `obsidianmd/commands/no-plugin-id-in-command-id` — command IDs must not include the plugin ID
- `obsidianmd/commands/no-plugin-name-in-command-name` — command names must not include the plugin name
- `obsidianmd/settings-tab/no-manual-html-headings` — use `new Setting(el).setName("...").setHeading()` not `createEl("h2")`
- `obsidianmd/settings-tab/no-problematic-settings-headings` — avoid "General", "Settings", or the plugin name in headings
- `@typescript-eslint/no-unsafe-assignment` — no untyped `any` assignments
- `@typescript-eslint/require-await` — async methods must contain await; use `await super.onOpen()` in lifecycle overrides
- Undescribed eslint-disable directives — if you must suppress a rule, include a reason after `--`

### Local Testing

Symlink into vault for live development:
```bash
ln -s /path/to/my-plugin /path/to/vault/.obsidian/plugins/my-plugin
npm run dev    # watch mode — rebuilds on save
```

Disable/re-enable the plugin in Obsidian settings after each rebuild, or restart Obsidian.

## Obsidian API Quick Reference

### Plugin Lifecycle

```typescript
import { Plugin } from "obsidian";

export default class MyPlugin extends Plugin {
  async onload() {
    // Register everything here
    this.addCommand({ id: "my-cmd", name: "Do thing", callback: () => {} });
    this.addRibbonIcon("icon-name", "Tooltip", () => {});
    this.addSettingTab(new MySettingTab(this.app, this));
    this.registerEditorExtension([myCodeMirrorExtension]);
    this.registerEvent(this.app.workspace.on("file-open", (file) => {}));
  }
  onunload() { /* cleanup */ }
}
```

### Reading Note Content

```typescript
const view = this.app.workspace.getActiveViewOfType(MarkdownView);
if (view) {
  const content = view.editor.getValue();  // Full document text
  const file = view.file;                  // TFile
}
```

### Settings (loadData/saveData)

```typescript
interface MySettings { option: string; }
const DEFAULTS: MySettings = { option: "default" };

// In Plugin class:
async loadSettings() {
  this.settings = Object.assign({}, DEFAULTS, await this.loadData() as Partial<MySettings>);
}
async saveSettings() { await this.saveData(this.settings); }
```

Settings stored in `.obsidian/plugins/<id>/data.json` automatically.

### Events — Always Use registerEvent

```typescript
this.registerEvent(this.app.workspace.on("file-open", (file) => {}));
this.registerEvent(this.app.workspace.on("active-leaf-change", (leaf) => {}));
this.registerEvent(this.app.workspace.on("editor-change", () => {}));
```

Never use bare `addEventListener` — `registerEvent` auto-detaches on unload.

## Edit Mode vs Reading View

**Reading view (`MarkdownPostProcessor`):** Only fires in preview/reading mode. Most users work in edit mode. Avoid unless specifically targeting reading view.

**Edit mode (CodeMirror 6):** The correct approach for plugins that modify the editing experience. Use `StateField`, `StateEffect`, and `Decoration` from `@codemirror/view` and `@codemirror/state`.

### CodeMirror 6 Pattern — Line Decorations

To show/hide/style lines in edit mode:

```typescript
import { EditorView, Decoration, DecorationSet } from "@codemirror/view";
import { StateField, StateEffect, RangeSetBuilder } from "@codemirror/state";

// Define effects for communication
const setFilter = StateEffect.define<{ lines: number[] }>();
const clearFilter = StateEffect.define<null>();

const hiddenLine = Decoration.line({ class: "my-hidden-line" });

// StateField tracks decorations
const filterField = StateField.define<DecorationSet>({
  create() { return Decoration.none; },
  update(deco, tr) {
    for (const effect of tr.effects) {
      if (effect.is(clearFilter)) return Decoration.none;
      if (effect.is(setFilter)) {
        const builder = new RangeSetBuilder<Decoration>();
        for (const lineNum of effect.value.lines) {
          const from = tr.state.doc.line(lineNum + 1).from;
          builder.add(from, from, hiddenLine);
        }
        return builder.finish();
      }
    }
    return tr.docChanged ? deco.map(tr.changes) : deco;
  },
  provide: (f) => EditorView.decorations.from(f),
});

// Register in Plugin.onload():
this.registerEditorExtension([filterField]);

// Access the CM editor. GOTCHA: `.cm` is undocumented and not in the public
// types — it can be undefined (e.g. on mobile / legacy editor) and may break
// across Obsidian versions. Always null-check, and prefer registerEditorExtension
// + StateEffect dispatch over reaching for `.cm` when an extension can do the work.
interface ObsidianEditorWithCM { cm?: EditorView; }
const cmView = (view.editor as unknown as ObsidianEditorWithCM).cm;
if (cmView) cmView.dispatch({ effects: setFilter.of({ lines: [0, 5, 10] }) });
```

### Injecting UI Above the Editor

To add a widget above the editor content (not inside it):

```typescript
const editorContainer = view.contentEl;  // inherited from ItemView
const containerEl = document.createElement("div");
const cmEditor = editorContainer.querySelector(".cm-editor");
if (cmEditor?.parentElement) {
  cmEditor.parentElement.insertBefore(containerEl, cmEditor);
}
```

This inserts DOM before the CodeMirror editor element. Use `position: sticky; top: 0; z-index: 10` in CSS to keep it pinned.

## DOM Creation

Use Obsidian's `createEl`/`createDiv`/`createSpan` helpers instead of `innerHTML`:

```typescript
const div = parentEl.createDiv({ cls: "my-class" });
div.createEl("button", { text: "Click", cls: "btn" });
div.createSpan({ text: "label", cls: "label" });
```

Never use `innerHTML`/`outerHTML`/`insertAdjacentHTML` — the review bot rejects them outright. Use the `createEl` helpers above, and `el.empty()` to clear children.

## Publishing

### Release Format

- Tag must be exact version number: `0.1.0` (NOT `v0.1.0`)
- Release title should match version
- Attach as individual files (not in source archive): `main.js`, `manifest.json`, `styles.css`

### Community Plugin Submission

1. Create GitHub release with correct format
2. Fork [obsidianmd/obsidian-releases](https://github.com/obsidianmd/obsidian-releases)
3. Add entry to end of `community-plugins.json`:
```json
{
  "id": "my-plugin",
  "name": "My Plugin",
  "author": "username",
  "description": "What it does.",
  "repo": "username/my-plugin-repo"
}
```
4. PR must use their exact template from `.github/PULL_REQUEST_TEMPLATE/plugin.md`
5. `description` in PR JSON must exactly match `description` in `manifest.json`
6. Bot validates automatically — fix issues and push, don't create new PRs

### Common Bot Failures

| Error | Fix |
|-------|-----|
| Description mismatch | Ensure manifest.json and community-plugins.json descriptions are identical |
| Can't find release tag | Use `0.1.0` not `v0.1.0` |
| Didn't follow PR template | Copy the exact template, check all applicable boxes |

## Required Reading Before Submission

Before submitting a plugin, review these Obsidian docs — they define what the review bot and human reviewers check:

- **Developer Policies:** https://docs.obsidian.md/Developer+policies — rules about data handling, privacy, monetization, and acceptable behavior
- **Plugin Guidelines:** https://docs.obsidian.md/Plugins/Releasing/Plugin+guidelines — common pitfalls and best practices (use `requestUrl` not `fetch`, handle promises, avoid `innerHTML`, etc.)
- **Submission Requirements:** https://docs.obsidian.md/Plugins/Releasing/Submission+requirements+for+plugins — checklist for what the bot validates

When building a plugin, fetch and read these pages to ensure compliance. Violations caught by the bot will block your PR.

## Common Mistakes

- **Using MarkdownPostProcessor for edit-mode features** — only fires in reading view
- **Mapping `.cm-line` DOM indices to document lines** — CM virtualizes rendering, indices don't match
- **Forgetting to externalize obsidian in esbuild** — causes runtime errors
- **Using `v` prefix on release tags** — Obsidian bot rejects these
- **Using `innerHTML`** — use `createEl`/`createDiv` helpers
- **Not wrapping events in `registerEvent`** — causes memory leaks on unload
- **Storing view references directly** — use `getLeavesOfType()` to look up views
- **Using `any` casts** — use `unknown` with typed interfaces (e.g., `view.editor as unknown as ObsidianEditorWithCM` instead of `view.editor as any`)
- **Using `(view as any).contentEl`** — `MarkdownView` inherits `contentEl` from `ItemView`, use `view.contentEl` directly
- **Using `fetch`/`axios` for network calls** — use Obsidian's `requestUrl` instead; `fetch` bypasses CORS handling and is flagged by the review bot
- **Hardcoding vault or `.obsidian` paths** — use the `Vault`/`FileManager` API and `normalizePath`; absolute paths break on other machines and on mobile
- **Untyped `loadData()` return** — cast as `Partial<MySettings>` to avoid unsafe any assignment
- **Title Case in UI strings** — use sentence case everywhere: command names, ribbon tooltips, settings names/descriptions, dropdown options
- **Plugin ID in command IDs** — Obsidian prefixes automatically, use `"toggle-filter"` not `"my-plugin-toggle-filter"`
- **Plugin name in command names** — Obsidian shows it in the UI already, use `"Toggle filter"` not `"Toggle My Plugin"`
- **`createEl("h2")` for settings headings** — use `new Setting(el).setName("...").setHeading()`
- **Problematic settings headings** — don't use "General", "Settings", or the plugin name as a heading
- **Async lifecycle methods without await** — `onOpen`/`onClose` must contain `await`; use `await super.onOpen()` if no other async work
- **Undescribed eslint-disable comments** — always include a reason: `// eslint-disable-next-line rule -- reason`
