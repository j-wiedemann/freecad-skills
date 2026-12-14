# Macros

A macro is a Python script that FreeCAD runs on demand from the user's macro
directory. It can call the same APIs as an addon, but does one specific task
and registers nothing at startup. Target: **FreeCAD 1.1+**, Python 3.11, Qt 6.

## 1. Macro or addon?

Write a **macro** when the user starts one task, it finishes or shows one
dialog, and nothing must exist before that. Write an **addon**
(`layout-and-manifest.md`) when it needs any of these:

- code at FreeCAD startup, a workbench, menus, importers, or preference pages;
- several commands, or observers that outlive one dialog;
- translations or third-party dependencies;
- parametric objects in documents shared with other people (see section 6).

If the user asked for a macro but it needs one of these, say so before building.

Do not imitate an addon inside a macro, and do not emulate a "startup macro"
with legacy `InitGui.py` files. Move shared code to an addon instead.

## 2. How FreeCAD runs a macro

| Fact | Consequence |
|---|---|
| `.FCMacro` runs in a copy of `__main__`; `__name__ == "__main__"` and `__file__` is the macro path. | Use a `main()` guard. Locate resources with `Path(__file__).parent`, never the working directory. |
| A `.py` file given on the command line is *imported*, so `__name__` is the module name. | The guarded `main()` silently never runs. Use `.FCMacro` for entry points. |
| The macro directory is configurable: `App.getUserMacroDir(True)` is the configured one, `App.getUserMacroDir(False)` the default. | Never hardcode it; since 1.1 the default path is versioned. |
| Both directories are added to `sys.path` at startup. | Helper packages beside the macro import normally. After changing the directory, restart FreeCAD. |
| The macro dialog lists `*.FCMacro` and `*.py` files: only top-level ones in 1.1.x, subdirectories too since 26.3. | Keep helpers in a package, and make them harmless if run directly: no work at import. |
| Helper modules stay in `sys.modules`; only the `.FCMacro` is re-read per run. | Restart FreeCAD after editing a helper. Do not ship `importlib.reload`. |
| The GUI recomputes the active document after the macro; it opens no transaction. | Open your own transaction, or the user gets no clean undo step. |

## 3. Metadata

Module-level dunder strings, directly after the docstring. The Addon Manager
does **not** execute them; it scans the text line by line.

```python
__Name__ = "Selection Bounding Box"
__Comment__ = "Creates a box around the selected objects, with a margin."
__Author__ = "Jane Doe"
__Version__ = "1.0.0"
__Date__ = "2026-12-12"
__License__ = "LGPL-2.1-or-later"
__Web__ = "https://github.com/you/SelectionBoundingBox"
__Wiki__ = ""
__Icon__ = "SelectionBoundingBox.svg"
__Help__ = "Select one or more objects, then run the macro."
__Status__ = "Stable"
__Requires__ = "FreeCAD >= 1.1"
__Communication__ = "https://github.com/you/SelectionBoundingBox/issues"
__Files__ = "SelectionBoundingBox.svg"
```

Omit keys that have no value.

Parser rules:

- One plain quoted string per key, on one line, starting at column 0, within
  the first 500 lines. No f-strings, concatenation, parentheses, or calls.
- **No `#` inside a value**: the rest of the line is dropped and the field is
  lost. This includes URL fragments.
- **No one-line `"""value"""`**: the parser keeps reading to the next triple
  quote and swallows the metadata in between.
- `__Comment__` is plain text; HTML is stripped and it is cut at 512 characters.
- `__Version__`: SemVer or CalVer. `__Date__`: `YYYY-MM-DD`. Update both on
  every release. `__License__`: exact SPDX identifier; an empty value means "All
  rights reserved".
- `__Files__`: comma-separated paths relative to the macro, with `/`, listing
  every helper, `.ui`, and icon, but not the macro itself.
- `__Icon__`: an SVG path relative to the macro, or a direct-download URL (not a
  wiki `File:` page). Do not embed `__Xpm__` in new macros.
- `__Name__`, `__Help__`, `__Status__`, `__Requires__`, and `__Communication__`
  are for readers. The Addon Manager ignores them, so `__Requires__` enforces
  nothing.

File names: `CamelCase.FCMacro`, starting with the thing it acts on
(`ViewRotation`, not `RotateView`), without a `Macro` or `FC` prefix.

## 4. Single-file macro

Default to one file. This is a complete, undoable, unit-aware example:

```python
# SPDX-License-Identifier: LGPL-2.1-or-later
"""Create a box around the selected objects.

Select one or more objects, run the macro, and enter a margin.
"""

__Name__ = "Selection Bounding Box"
__Comment__ = "Creates a box around the selected objects, with a margin."
__Author__ = "Jane Doe"
__Version__ = "1.0.0"
__Date__ = "2026-12-12"
__License__ = "LGPL-2.1-or-later"
__Requires__ = "FreeCAD >= 1.1"

import FreeCAD as App
import FreeCADGui as Gui
import Part
from PySide import QtWidgets

TITLE = "Selection Bounding Box"


def selected_shapes():
    """Return the selected shapes in global coordinates."""
    shapes = [
        Part.getShape(sel.Object, sub, needSubElement=False)
        for sel in Gui.Selection.getSelectionEx("", 0)
        for sub in (sel.SubElementNames or ("",))
    ]
    return [shape for shape in shapes if not shape.isNull()]


def ask_margin():
    """Return the margin in mm, or None if the user cancels."""
    text = App.Units.Quantity(1, App.Units.Length).UserString
    text, ok = QtWidgets.QInputDialog.getText(
        Gui.getMainWindow(), TITLE, "Margin:", text=text
    )
    if not ok:
        return None
    margin = App.Units.Quantity(text)
    if margin.Unit != App.Units.Length or margin.Value <= 0:
        raise ValueError("Enter a length greater than zero, with a unit, for example 5 mm.")
    return margin.Value


def bounding_box(shapes, margin):
    box = App.BoundBox()
    for shape in shapes:
        box.add(shape.BoundBox)
    box.enlarge(margin)
    return box


def create_box(doc, bounds):
    doc.openTransaction(TITLE)
    try:
        box = doc.addObject("Part::Box", "BoundingBox")
        box.Length, box.Width, box.Height = (
            bounds.XLength,
            bounds.YLength,
            bounds.ZLength,
        )
        box.Placement.Base = App.Vector(bounds.XMin, bounds.YMin, bounds.ZMin)
        doc.commitTransaction()
    except Exception:
        doc.abortTransaction()
        raise
    doc.recompute()
    return box


def main():
    shapes = selected_shapes()
    if not shapes:
        QtWidgets.QMessageBox.information(
            Gui.getMainWindow(), TITLE, "Select at least one object with a shape."
        )
        return
    try:
        margin = ask_margin()
    except ValueError as error:
        QtWidgets.QMessageBox.warning(Gui.getMainWindow(), TITLE, str(error))
        return
    if margin is not None:
        create_box(App.activeDocument(), bounding_box(shapes, margin))


if __name__ == "__main__":
    main()
```

Rules:

- Validate the document, selection, and input first; then change the document in
  one transaction. Ask for input **before** opening the transaction.
- Separate reading the selection, calculating, and writing the document.
  Functions take their inputs as arguments instead of reading globals.
- Read the selection with `getSelectionEx("", 0)`, as above: it keeps the root
  object and path, so shapes come out in global coordinates even inside linked
  containers. If you need the placement instead of the shape, pass both to
  `App.GeoFeature.getGlobalPlacementOf()` (`rotations-and-placements.md`,
  section 7).
- Leave early with `return` from `main()`, not `sys.exit()`.
- Tell the user about expected problems; let unexpected exceptions reach the
  Report view. Never `except: pass`. Log with `App.Console`, not `print`.
- Prefer native objects with properties and expressions over dead shapes
  (`Part.show(shape)`), so that the result stays editable.
- A recorded macro is a draft, not a deliverable. Remove view and selection
  noise, replace hardcoded object names with arguments or the selection, and
  put the rest in functions.

## 5. Multi-file macro

Split only when one file is hard to read, when logic needs tests, or when
section 6 applies.

```text
<macro directory>/
├─ PanelCutList.FCMacro        # metadata + thin entry point
└─ panel_cut_list/             # unique lowercase package name
   ├─ __init__.py
   ├─ core.py                  # logic, no Qt or FreeCADGui
   ├─ gui.py                   # dialog
   └─ dialog.ui
```

```python
"""Export a cut list of the panels in the active document."""

__Name__ = "Panel Cut List"
__Version__ = "1.0.0"
# ... remaining metadata from section 3 ...
__Files__ = "panel_cut_list/__init__.py, panel_cut_list/core.py, panel_cut_list/gui.py, panel_cut_list/dialog.ui"

from panel_cut_list.gui import main

if __name__ == "__main__":
    main()
```

- The package is a **global** import name. Derive it from the macro name; never
  use `utils`, `core`, `lib`, or `gui` at the top level.
- Inside the package use relative imports, and locate files with
  `Path(__file__).parent` of the module that needs them.
- Do not touch `sys.path`. To run from a development checkout, set it as the
  macro directory, or start FreeCAD with `--python-path <checkout>`.

## 6. Parametric objects from macros

A FeaturePython proxy is saved as `module.ClassName`, so the class **must not be
defined in the `.FCMacro`**. Its module would be `__main__`; on reopening, the
proxy is restored as `None` and the object is dead.

In order of preference:

1. Native objects plus expressions or a `VarSet`: no proxy, opens everywhere.
2. A proxy in the macro's helper package (section 5). FreeCAD only restores
   proxies from its own modules, installed addons, and the macro directories,
   so the package must be installed there, not just on `sys.path`.
3. An addon, when documents are shared: anyone without the macro gets an object
   that can no longer recompute.

The module path is then permanent. Follow `document-objects.md`.

## 7. Dialogs

- One or two values: `QInputDialog`. A form: `QDialog` with `exec()`. Interaction
  with the 3D view: a task panel or a modeless dialog. Use unit-aware input
  widgets for lengths and angles (`preferences-and-widgets.md`).
- The macro's variables disappear when it ends. An unparented modeless dialog is
  destroyed immediately, so give it a parent, and reuse it on the next run:

```python
def show_dialog():
    window = Gui.getMainWindow()
    dialog = window.findChild(QtWidgets.QDialog, "PanelCutListDialog")
    if dialog is None:
        dialog = QtWidgets.QDialog(window)
        dialog.setObjectName("PanelCutListDialog")
        dialog.setAttribute(QtCore.Qt.WA_DeleteOnClose)
        # ... build the widgets ...
    dialog.show()
    dialog.raise_()
```

- Check `Gui.Control.activeDialog()` before `Gui.Control.showDialog(panel)`; only
  one task panel can be open.
- Remove observers and view callbacks when the dialog closes
  (`events-and-lifecycle.md`).
- With a modeless dialog, open one transaction per applied action, not one for
  the dialog's lifetime, and fetch the active document again for each action.

## 8. Command line

```bash
freecadcmd PanelCutList.FCMacro --pass input.FCStd output.csv
```

- Everything after `--pass` is left for the script, but `sys.argv` holds the whole
  command line: read `sys.argv[sys.argv.index("--pass") + 1 :]`.
- For a macro that supports both modes, branch on `App.GuiUp` and import
  `FreeCADGui` and Qt only in the GUI branch.
- **An uncaught exception still exits with status 0.** In a batch macro, catch at
  the top level, log the error, and call `sys.exit(1)`. This is the one good use
  of `sys.exit` in a macro.

## 9. Distribution

| Channel | Use for |
|---|---|
| Copy into the macro directory | Personal or in-house macros. |
| [FreeCAD-macros](https://github.com/FreeCAD/FreeCAD-macros) pull request | Single-file macros for everyone. No `package.xml`. Post to the forum for review first; title commits `[MacroName] Short description`; run `pre-commit`. |
| Own repository with `package.xml` | Multi-file macros. |

Prefer your own repository for multi-file macros. For macros listed through
`__Files__`, the Addon Manager moves each top-level item into the macro directory.
An existing helper directory is not replaced on update, so users can keep
running the old helpers, and uninstalling can leave it behind.

In a packaged macro only the `.FCMacro` files are copied to the macro directory.
Everything else stays in `Mod/<Package>/`, so put helpers in the namespace layout:

```text
PanelCutList/
├─ PanelCutList.FCMacro        # from freecad.panel_cut_list.gui import main
├─ freecad/                    # no __init__.py here
│  └─ panel_cut_list/
│     ├─ __init__.py           # empty: FreeCAD imports it at startup
│     ├─ core.py
│     └─ gui.py
├─ package.xml
├─ README.md
└─ LICENSE
```

```xml
<content>
  <macro>
    <name>Panel Cut List</name>
    <file>PanelCutList.FCMacro</file>
  </macro>
</content>
```

Use the rest of the manifest template, and the Index admission rules, from
`layout-and-manifest.md` and `addon-index-qualities.md`. `__Files__` is not used here,
and the versions in the macro and in `package.xml` must match.

## 10. Legacy patterns to reject

Many published macros are old. Do not copy these from them:

| Legacy | Modern |
|---|---|
| `PySide2`, `PySide6`, `PyQt`, or `try/except` import chains | `from PySide import QtCore, QtGui, QtWidgets` |
| `QtGui.QDialog` and other widgets from `QtGui` | `QtWidgets.QDialog` |
| `dialog.exec_()` | `dialog.exec()` |
| `QObject.connect(x, SIGNAL(...), f)` | `x.clicked.connect(f)` |
| `setupUi`/`retranslateUi` generated code | A `.ui` file with `Gui.PySideUic.loadUi()`, or layouts in code |
| `setGeometry(...)` positioning | Qt layouts |
| Code at module level, `global` state | Functions and a `main()` guard |
| `from FreeCAD import *`, injected `App`/`Gui` names | `import FreeCAD as App`, `import FreeCADGui as Gui` |
| `App.ActiveDocument.Box001` | The selection, or the object returned by `addObject` |
| `obj.getGlobalPlacement()` | `App.GeoFeature.getGlobalPlacementOf(target, root, subname)` |
| Hardcoded `~/.FreeCAD/Macro` | `Path(__file__).parent` |
| `sys.path.append(...)` | Helper package in the macro directory |
| `exec(open(...).read())` to share code | `import` |
| `eval()` on user input | `App.Units.Quantity(text)` or an input widget |
| Downloading code or `pip install` at run time | An addon with declared dependencies |
| Base64 or `__Xpm__` icons in the source | SVG file in `__Icon__` |

## 11. Checklist

- [ ] One task; nothing that requires an addon.
- [ ] Metadata is plain one-line strings; version and date are current; every
      extra file is in `__Files__` or in the package.
- [ ] `main()` guard; no work at import.
- [ ] No document, empty or wrong selection, invalid input, and cancel all end
      cleanly without changing the document.
- [ ] One undo reverts everything; an error leaves nothing behind.
- [ ] Running it twice works.
- [ ] Parametric results survive save, **restart**, and reopen.
- [ ] Logic has a test that runs with `freecadcmd` or plain Python.
- [ ] `ruff check` passes (add `extension = { FCMacro = "python" }` to its
      configuration).
