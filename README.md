# FreeCAD agent skills

Agent skills (Claude Code, OpenCode) for FreeCAD addon and macro development.
Each skill is a directory with a `SKILL.md` entry point plus reference files the agent
loads on demand.

## Skills

### `freecad-addons` — FreeCAD 1.1+ addon and macro development

Use when creating, reviewing, refactoring, packaging, or debugging a FreeCAD
addon: workbenches, commands, preferences, translations, FeaturePython document
objects, extensions, observers, Pivy/Coin3D view providers, and Qt Quick/QML
interfaces and task panels. Also for single and multi-file macros. Covers the
modern namespaced layout, `package.xml` metadata, testing, security, Addon Index admission, AI/MCP safety, and release
quality. Not for FreeCAD core C++ work.

| Reference | Contents |
|---|---|
| `macros.md` | Macros: metadata, single and multi-file, dialogs, command line, distribution |
| `layout-and-manifest.md` | Directory layout, entry points, `package.xml`, `pyproject.toml`, release |
| `ui-and-commands.md` | Workbench, commands, menus/toolbars, Qt dialogs, logging |
| `qml-and-qtquick.md` | QML/Qt Quick hosting, bridges, models, theme, task panels, docks, overlays |
| `preferences-and-widgets.md` | Preference pages, presets, validation, input widgets, progress |
| `resources-i18n.md` | Icons, SVG, translations, Qt tooling |
| `document-objects.md` | FeaturePython objects, properties, extensions, ViewProviders, migrations |
| `rotations-and-placements.md` | Rotations and placements: constructors, composition order, rotation about a point, global placement through links |
| `pivy-coin.md` | Coin3D scene graphs, display modes, camera, context menus, drag/drop |
| `events-and-lifecycle.md` | Document/object/selection observers, view callbacks, cleanup |
| `freecad-api-map.md` | Key FreeCAD API methods by area |
| `quality-checklist.md` | Tests, security, CI, Addon-Reports checks, review checklist |
| `addon-index-qualities.md` | Addon Index admission: governance, GDPR/consent, licensing, dependencies, AI/MCP safety |

## Install

### Claude Code

This repo is a Claude Code plugin marketplace (`freecad-skills`) that provides
the `freecad-addons` plugin:

```text
/plugin marketplace add mnesarco/freecad-skills
/plugin install freecad-addons@freecad-skills
```

On Claude Code 2.1.275 or later, a single command does both steps:

```text
/plugin install freecad-addons --marketplace mnesarco/freecad-skills
```

### Opencode or similar

```bash
npx skills add mnesarco/freecad-skills --skill freecad-addons
```

### Direct clone

Clone and copy into your OpenCode skills directory:

```bash
git clone https://github.com/mnesarco/freecad-skills.git
cp -r freecad-skills/skills/freecad-addons ~/.config/opencode/skills/
```

Restart OpenCode; the skill is picked up from its `SKILL.md` frontmatter.

## Layout

```text
.claude-plugin/
├─ marketplace.json
└─ plugin.json
skills/
└─ freecad-addons/
   ├─ SKILL.md
   └─ references/*.md
```

