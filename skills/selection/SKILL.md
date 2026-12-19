---
name: selection
description: Add this unstyled, copy-and-paste Base UI selection toolbar to a React 19 project — fetch src/selection.tsx, adapt it safely to the project's conventions, component location, framework and styling system, then wire Selection.Root/Area/Portal/Positioner/Popup/Item into an editor or text surface so selecting text opens a floating, actionable toolbar. Use when asked to add a selection toolbar, a text-selection formatting bubble/menu, or actions on selected text, or when given this skill from base-ui-selection.
---

# selection

base-ui-selection is one unstyled file — [`src/selection.tsx`](https://raw.githubusercontent.com/gilsmt/base-ui-selection/main/src/selection.tsx) — a floating toolbar for actionable text selections, built on Base UI's Popover, Toolbar and floating positioning. Selecting text opens it; its items act on that selection. It ships no styles, takes no focus on open, and never auto-opens for touch selections.

Fetch the component file itself; do not reimplement it from the examples below or from memory. The [README](https://github.com/gilsmt/base-ui-selection/blob/main/README.md) is the full API reference for anything this skill does not cover.

## Work in passes

Don't build a whole editor command surface unasked. Start small, see it work, and go deeper only when the small one works or the user asks.

- **Pass 1, a minimal toolbar.** One text surface, one or two items wired to actions the project already has, the default shortcut/announcement, and only the CSS the positioner/popup/arrow need. Verify it (below), then stop and report.
- **Later passes, when asked:** more items/separators, `closeOnClick={false}` picker items, controlled `open`, a custom `focusShortcut` or `announcement`, entry/exit animation, or reconciling the toolbar with an existing editor command layer. One addition per pass, each verified and reported.

## The loop (each pass)

1. **Read the project first.** Its package manager (lockfile), React version (19 required — parts take `ref` as a prop), framework, where shared components and styles live, how its neighbours import, and — above all — how its editor/text surface already runs commands, if it has one. You'll add the toolbar _inside_ that setup, not next to it.
2. **Pick one surface and its items** (table below), and confirm the surface really is selectable text, not a form control.
3. **Install** only what's missing: `@base-ui/react` and `@base-ui/utils` with the project's package manager. Don't switch managers or add a second lockfile.
4. **Get the file** (below) into the project's component directory, following its naming and location conventions.
5. **Adapt it safely** (below) — the smallest edits that make it belong in this codebase.
6. **Wire it in** around the content, styling at the call site in the project's system — not inside the copied parts.
7. **Verify** with the project's own typecheck/lint/test/build commands, plus real selections in a browser.
8. **Report only what you ran and saw**: files changed, the surface and items chosen, adaptations made to the copied file, commands and their actual output, and anything left unresolved.

## Pick the surface

One `Selection.Area` per `Root`; use nested (or sibling) Roots for nested/multiple areas. The toolbar opens only for a selection that is not collapsed, contains more than whitespace, starts and ends in the same innermost Area, is not inside an `input`/`textarea`/`select`, and was not made with touch.

| Situation                                                                  | Setup                                                                                                                                                                                                           |
| -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `contenteditable` editor                                                   | `Selection.Area` around the editable element; items call `restore()` then the project's existing editor commands                                                                                                |
| Read-only article / static text                                            | Same anatomy around the text; items run whatever action the project defines (copy, comment, annotate, …)                                                                                                        |
| Several disjoint text surfaces                                             | One `Root` per surface/Area — never one Root spanning areas a selection could cross                                                                                                                             |
| Opening must be programmatic (button, shortcut, or a touch/custom trigger) | Controlled `open` + `onOpenChange`, typically with `autoOpen={false}`; `open` is a consumable request — a dismissal wins over it staying `true`, and a new valid selection or a `false`→`true` change renews it |
| An item opens a picker/panel that must not dismiss the toolbar             | `closeOnClick={false}` on that `Selection.Item`                                                                                                                                                                 |

Deliberate v1 boundaries — don't paper over them unasked: desktop pointer/keyboard only (no touch auto-open or long-press menu), no `input`/`textarea`/`select` support, no shadow-DOM selections, horizontal text flow only, and Firefox is not yet in the project's test matrix.

## Install and get the file

```sh
# with the project's manager — one of:
npm install @base-ui/react @base-ui/utils
pnpm add @base-ui/react @base-ui/utils
bun add @base-ui/react @base-ui/utils
```

React 19 and `@base-ui/react` are peer dependencies; the package is ESM-only in its published form (CommonJS consumers need dynamic `import()`).

Fetch the single source file into the project's component directory (e.g. its `components/ui/` folder, under whatever name its conventions use):

```text
https://raw.githubusercontent.com/gilsmt/base-ui-selection/main/src/selection.tsx
```

- If a file already sits at the destination, diff it against the fetched one first and merge deliberately. Never overwrite local modifications silently.
- The file imports `@base-ui/react/toolbar`, `@base-ui/react/popover`, and several `@base-ui/utils/*` helpers. Confirm those resolve against the installed versions. If they don't, report the version conflict — don't rewrite the selection/positioning logic against guessed APIs, and don't pin or downgrade packages unasked.
- If the file can't be fetched (no network), ask the user to drop it into the repo rather than reconstructing it.

## Adapt safely

Copy first, adapt second, and keep every adaptation as small as the project's standards allow. When in doubt, prefer the upstream file unchanged plus styling at the call site over editing its internals.

Do:

- **Match the neighbourhood**: file location and name, path alias vs relative, and the project's formatter/lint rules — run its formatter/config on the copied file, don't hand-impose foreign style.
- **Keep the namespace import.** The file exports generic names (`Root`, `Area`, `Popup`, `Item`, …) designed to be used as the README shows: `import * as Selection from "<path>"`, then `Selection.Root`, `Selection.useSelection()`. Named imports of those bare names will collide with the host project's own components. Rename only if the project truly requires it, consistently at every call site and type.
- **Keep the `"use client"` directive only if the project needs it** (a server-component framework where this file crosses the boundary). In a plain client app it is inert; follow the project's convention for client modules. The parts rely on React 19's `ref`-as-prop — don't rewrite them to `forwardRef`, and don't target React 18 without flagging it as a version problem.
- **Style at the call site**: parts accept `className`/`style` and Base UI `render` props. Use the project's system — Tailwind classes, CSS module, sibling `.css`, or global stylesheet — and don't introduce a second styling system or component library.

Don't:

- **Change behavior while adapting.** The 150 ms settle after `selectionchange`, drag suppression, validity gates, focus-freeze while the popup is interacted with, collision-close, side selection, touch boundary, focus/selection restore semantics, and the snapshot nature of `rects`/`boundingRect` are the component's contract — preserve them. If a project standard truly conflicts, raise it and get agreement before changing semantics, and call the change out in your report.
- Add autofocus or focus-management props: the popup deliberately disables initial/final focus so opening never steals focus from typing. Escape/Tab restore is built in.
- Remove, duplicate, or restyle away the live region `Selection.Area` always renders, or give decorative toolbar labels/shortcuts to assistive technology — the toolbar `aria-label`, `aria-keyshortcuts` and that live region already carry the meaning. Keep the visual labels `aria-hidden` if you add any.
- Invent editor commands. Wire items to APIs the project already exposes; use `document.execCommand` only if that is genuinely the project's existing mechanism (as in the README quick start), not as a new default.
- Leave example content or debug logging (e.g. the README's `console.log` in `onOpenChange`) in the integration.

## Wire it in

```tsx
import * as React from "react";
import * as Selection from "<the component path chosen above>";

function BoldItem() {
    const selection = Selection.useSelection();

    return (
        <Selection.Item
            onClick={() => {
                // The live range must be active when the command runs.
                selection.restore();
                document.execCommand("bold"); // project’s own command instead, if it has one
            }}
        >
            Bold
        </Selection.Item>
    );
}

export function Editor() {
    return (
        <Selection.Root label="Text formatting">
            <Selection.Area>
                <div contentEditable suppressContentEditableWarning>
                    Select some text to open the toolbar.
                </div>
            </Selection.Area>
            <Selection.Portal>
                <Selection.Positioner className="selection-positioner">
                    <Selection.Popup className="selection-popup">
                        <Selection.Arrow className="selection-arrow" />
                        <Selection.Viewport className="selection-viewport">
                            <BoldItem />
                        </Selection.Viewport>
                    </Selection.Popup>
                </Selection.Positioner>
            </Selection.Portal>
        </Selection.Root>
    );
}
```

Rules of the wiring:

- `label` on `Selection.Root` is required — it becomes the toolbar's accessible name. Override `announcement` when the default English text doesn't fit the product's language.
- `useSelection()` belongs **inside the popup subtree** (it stays available while the popup exits); `useSelectionState()` belongs inside the Root but outside the popup. Both throw outside their boundary.
- An item's `onClick` runs first; with the default `closeOnClick`, the toolbar then closes and restores focus and the range. Actions that need the editor focused or the live range must call `selection.restore()` first, inside that handler.
- Don't wrap the editable in extra focusable chrome the toolbar doesn't own. Focus moving into the popup freezes the stored selection — that is intended, and the saved range is what items act on.

Style only what the component leaves to you, in the project's stylesheet idiom. `Selection.Positioner` and `Selection.Popup` already apply structural styles Base UI needs for measurement — treat `width`, `height`, `max-width` and `position` as owned by the component and override them only if you re-verify positioning and collision behavior:

```css
.selection-positioner {
    z-index: 50; /* above app chrome, as needed */
}
.selection-popup {
    transform-origin: var(--transform-origin);
    transition:
        opacity 120ms ease-out,
        scale 120ms ease-out;
}
.selection-popup[data-starting-style],
.selection-popup[data-ending-style] {
    opacity: 0;
    scale: 0.96;
}
.selection-viewport {
    display: flex;
    align-items: center;
}
.selection-viewport > [data-current] {
    display: flex;
    align-items: center;
    gap: 0.125rem;
}
.selection-arrow {
    position: relative;
    display: block;
    width: 0.75rem;
    height: 0.375rem;
    overflow: clip;
}
.selection-arrow::before {
    position: absolute;
    bottom: 0;
    left: 50%;
    width: 8.49px;
    height: 8.49px;
    content: "";
    background: white;
    border: 1px solid #d4d4d8;
    transform: translate(-50%, 50%) rotate(45deg);
}
.selection-arrow[data-side="bottom"] {
    top: -6px;
}
.selection-arrow[data-side="top"] {
    bottom: -6px;
    rotate: 180deg;
}
```

Stable hooks if you need them: `[data-base-ui-selection-area]` on the Area, `[data-base-ui-selection-item]` on items, and Base UI's `data-open`/`data-closed`/`data-side` state attributes on popup/positioner/arrow. Positioner offsets are props already: `sideOffset` (8), `collisionPadding` (8), `arrowPadding` (5).

## Rules that matter

- **One Area per Root**; a selection crossing an Area boundary (or going collapsed/whitespace-only) closes the toolbar with `selection-clear` — don't try to widen this.
- **Keyboard is part of the contract**: `Alt+F10` (configurable via `focusShortcut`, `false` disables) focuses the first enabled item, arrows/Home/End rove via Base UI Toolbar, Escape closes and restores focus _and_ selection, Tab closes and restores focus _without_ leaving the editor (press Tab again to leave). Outside presses, focus loss and collision closes do not restore focus. Don't reimplement any of this at the call site.
- **Controlled `open` is a request, not a latch**: a dismissal wins while the parent keeps `open={true}`. Handle `onOpenChange` reasons (`auto-open`, `escape-key`, `tab-out`, `selection-clear`, `collision`, …) instead of forcing the toolbar back open.
- `rects`/`boundingRect` in `useSelection()` are a snapshot from when the selection was read — they don't update on scroll. The toolbar's own position always follows the live range; don't build call-site math off the snapshot.
- Non-goals stay out unless explicitly asked: touch/long-press handling, form-control selections, shadow DOM, vertical writing modes, storing selections itself, or an editor/command system of its own.

## Verify

Run the project's existing commands (discovered from its `package.json`/lockfile — typecheck, lint, tests, build). Don't add a new test harness for a pass-1 integration.

Then, in a browser, confirm with real selections:

- Mouse-drag selecting text opens the toolbar above the first line (below the last line when above doesn't fit), without flicker mid-drag and without stealing focus from the editor; keyboard (Shift+arrow) selection opens it too.
- Collapsing the selection, selecting only whitespace, or selecting across an Area boundary closes it; Escape restores focus and the selection; Tab exits in the two-step way described above.
- `Alt+F10` (or the configured shortcut) moves focus into the toolbar; arrow/Home/End navigation and disabled items behave; outside press closes without restoring focus.
- An item's action runs against the live range — call `restore()` first wherever the action needs the editor focused or the range active (the README's `execCommand("bold")` pattern).
- Scrolling, resizing, or opening near a viewport edge keeps the toolbar anchored to the selection, shifts it rather than overflowing, and closes it with `collision` when neither side has room.
- Touch selection does _not_ auto-open (deliberate), selections in `input`/`textarea`/`select` do nothing, and the visually hidden live region announces the toolbar (check assistive-technology behavior manually).

## Report

Tell the user: the destination path and any adaptations made to the copied file (and why each was necessary), the surface/items wired and which existing project actions they call, dependencies and styles added, the commands you actually ran with their output, the browser checks you performed, and any unresolved prerequisite (touch/mobile expectations, Firefox verification, a Base UI version conflict, non-English announcement still owed, assistive-technology check still owed).
