# base-ui-selection

An unstyled floating toolbar for actionable text selections in React 19. Made to be used alongside [Base UI](https://base-ui.com).

Paste this into your agent:

```text
Read https://raw.githubusercontent.com/gilsmt/base-ui-selection/main/skills/selection/SKILL.md and follow it. Add this unstyled selection toolbar to this project: copy the component file it points to, wire it around the text surface I name (or the most obvious editor/article surface), and adapt it to this codebase's standards, patterns, and styling system reasonably and safely, without changing its behavior unasked.
```

## 1. Dependencies

```bash
npm install @base-ui/react @base-ui/utils
```

```bash
pnpm add @base-ui/react @base-ui/utils
```

```bash
bun add @base-ui/react @base-ui/utils
```

## 2. Copy the file into your project

[src/selection.tsx](./src/selection.tsx). Copy it into your repository, read it, and change it to match your team's standards and goals.

## Anatomy

Import the parts, and assemble them together:

```tsx
import * as React from "react";
import * as Selection from "@/components/ui/selection";

function BoldItem() {
    const selection = Selection.useSelection();

    return (
        <Selection.Item
            onClick={() => {
                // The live range must be active when the command runs.
                selection.restore();
                document.execCommand("bold");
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
                            <Selection.Separator />
                            <Selection.Item>Italic</Selection.Item>
                        </Selection.Viewport>
                    </Selection.Popup>
                </Selection.Positioner>
            </Selection.Portal>
        </Selection.Root>
    );
}
```

## Behavior

A selection opens the toolbar when all of these are true:

- It is not collapsed.
- It contains more than whitespace.
- Its start and end belong to the same innermost `Selection.Area`.
- It is not inside an `input`, `textarea`, or `select`.
- It was not made with touch.

The component waits 150 ms after `selectionchange` before it reads the
selection. Pointer drags are suppressed until the drag ends, so the toolbar
does not flicker mid-drag. Keyboard selections use the same settle delay.

While the toolbar is open:

- A valid selection change updates the stored range, text, and anchor.
- Focus moving into the popup freezes the stored selection.
- A collapsed, empty, or cross-boundary selection closes the toolbar with
  `selection-clear`.
- The stored selection stays available while the popup exits.

`contenteditable` and ordinary static text are supported. Native form controls
are not supported. Selections inside shadow roots are not detected.

### Touch

Touch-originated selections never open the toolbar automatically. A controlled
`open` request can still open it. This is a deliberate v1 boundary: no
touch-specific selection overlay or long-press menu is included.

## Controlled state

`open` is a controlled open request, not a direct render flag. The effective
state is open only when the request is active, the selection is current, and a
snapshot exists. A dismissal wins over `open` staying `true`.

```tsx
const [open, setOpen] = React.useState(false);

<Selection.Root
    label="Text formatting"
    open={open}
    onOpenChange={(nextOpen, reason) => {
        setOpen(nextOpen);
        console.log(nextOpen, reason);
    }}
>
    {/* ... */}
</Selection.Root>;
```

A dismissal closes the toolbar even while the parent keeps `open` set to
`true`. A new valid selection renews the request. A change from `false` to
`true` also renews it. This makes `open` behave like a consumable command
instead of a latch that reopens the toolbar after every dismissal.

`defaultOpen` is the initial request for an uncontrolled root.

### Change reasons

| Reason            | Meaning                                                     |
| :---------------- | :---------------------------------------------------------- |
| `auto-open`       | A valid selection opened the toolbar.                       |
| `outside-press`   | A pointer press outside the popup closed it.                |
| `escape-key`      | Escape closed it and restored the selection.                |
| `tab-out`         | Tab closed it and restored the selection.                   |
| `focus-out`       | Focus left the popup.                                       |
| `close-press`     | An item closed it, or Base UI requested a close press.      |
| `selection-clear` | The selection became empty, collapsed, or crossed an Area.  |
| `collision`       | Neither side of the selection has room for the toolbar.     |
| `none`            | Another source, such as the focus shortcut, requested open. |

## Keyboard and focus

The toolbar does not take focus when a selection opens it. This keeps typing,
caret movement, and the native selection untouched.

- `Alt+F10` moves focus to the first enabled item. Change the shortcut with
  `focusShortcut`, or pass `false` to disable it.
- Arrow keys, Home, and End use the Base UI Toolbar roving focus behavior.
- Escape closes the toolbar and restores focus and the selection.
- Tab closes the toolbar and restores focus without moving focus past the
  editor. Press Tab again to leave the editor. This two-step exit prevents a
  single Tab press from both closing the toolbar and skipping the editor.
- Outside presses, focus loss, selection loss, and collision closes do not
  restore focus.

The shortcut is parsed leniently. `Alt+F10`, `Option+F10`, `Ctrl+Shift+K`, and
similar combinations are accepted. Invalid shortcuts are ignored, and
`aria-keyshortcuts` is omitted when no valid shortcut exists.

## Accessibility

- `Selection.Popup` renders a `role="toolbar"` element with the required
  `aria-label`.
- `aria-keyshortcuts` is set from the focus shortcut when it is valid.
- `Selection.Area` always renders a visually hidden `role="status"` live
  region with `aria-live="polite"` and `aria-atomic="true"`.
- The default announcement is English and names the toolbar plus the focus
  shortcut. Override it per root with `announcement`.
- Items use Base UI `Toolbar.Button`, including keyboard behavior and disabled
  state handling.
- Decorative labels and shortcuts in your visual toolbar should stay
  `aria-hidden`; the live region and toolbar label already carry the meaning.

The live region is always mounted so assistive technology announces changes
reliably. It is inside `Selection.Area`.

## Hooks

### `useSelection()`

Returns the selection that the open toolbar belongs to, plus `restore()`:

```ts
interface SelectionValue {
    range: Range;
    text: string;
    rects: readonly DOMRect[];
    boundingRect: DOMRect;
    restore: () => void;
}
```

Use it inside the popup subtree. The value stays available while the popup
exits. `rects` and `boundingRect` are captured when the snapshot is read. They
do not update on scroll; the toolbar position itself always follows the live
range.

Call `restore()` before an action that needs the editor focused or the live
range, such as `document.execCommand`. The item closes and restores after your
`onClick` handler returns.

### `useSelectionState()`

Returns the selection and the effective open state. Use it inside
`Selection.Root` but outside the popup:

```ts
interface SelectionState {
    selection: SelectionData | null;
    open: boolean;
}
```

## Positioning

The toolbar anchors to the selection, not to the whole Area:

- The range client rectangles are grouped into text lines.
- The side is chosen before placement. The top side is preferred when the
  popup height plus `sideOffset` fits above the first visible line. The bottom
  side is used when it only fits below the last visible line.
- If neither side has room, the toolbar closes with `collision` instead of
  covering the selection.
- On the top side, the horizontal center comes from the first line. On the
  bottom side, it comes from the last line.
- Horizontal collision shifts the popup with Base UI alignment avoidance.
- Position and side are recomputed on scroll, resize, `visualViewport` changes,
  and popup or Area resizes.
- Only fully or partly visible lines take part in placement.

`sideOffset` defaults to 8, `collisionPadding` to 8, and `arrowPadding` to 5.

## Styling

The component ships no styles. The Area and each item expose stable hooks:

```css
[data-base-ui-selection-area] {
    /* selectable content */
}
[data-base-ui-selection-item] {
    /* toolbar button */
}
```

Base UI also adds state attributes such as `data-open`, `data-closed`,
`data-starting-style`, `data-ending-style`, and `data-side` to its popup,
positioner, and arrow parts.

### Required layout styles

`Selection.Positioner` and `Selection.Popup` apply structural styles that Base
UI needs for measurement and collision handling:

```css
/* Applied by the component. Do not remove these. */
.selection-positioner {
    width: var(--positioner-width, auto);
    height: var(--positioner-height, auto);
    max-width: var(--available-width);
}

.selection-popup {
    position: relative;
    width: var(--popup-width, auto);
    height: var(--popup-height, auto);
}
```

Treat `width`, `height`, `max-width`, and `position` as owned by the
component. Override them only if you also verify positioning and collision
behavior.

`Selection.Viewport` renders an inner `div[data-current]` container. Layout
styles on the outer viewport do not reach the toolbar items by themselves:

```css
.selection-viewport {
    display: flex;
    align-items: center;
}

.selection-viewport > [data-current] {
    display: flex;
    align-items: center;
    gap: 0.125rem;
}
```

### Animation

Base UI exposes `data-starting-style` and `data-ending-style` while the popup
enters and exits. The popup also provides `--transform-origin`:

```css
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
```

Set a `z-index` on the positioner when the toolbar must sit above application
chrome.

### Arrow

`Selection.Arrow` is Base UI `Popover.Arrow`. Give it a size and draw the tip
with a pseudo-element:

```css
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

## API reference

Every part accepts a React 19 `ref` as a normal prop. The component does not use
`forwardRef`. `Selection.Root` renders no element and therefore has no ref.

### `Selection.Root`

| Prop            | Type                                      | Default      |
| :-------------- | :---------------------------------------- | :----------- |
| `open`          | `boolean`                                 | -            |
| `defaultOpen`   | `boolean`                                 | `false`      |
| `onOpenChange`  | `(open: boolean, reason: Reason) => void` | -            |
| `autoOpen`      | `boolean`                                 | `true`       |
| `label`         | `string` (required)                       | -            |
| `announcement`  | `string`                                  | English text |
| `focusShortcut` | `string \| false`                         | `"Alt+F10"`  |
| `children`      | `React.ReactNode`                         | -            |

### `Selection.Area`

Accepts every `div` prop except `children`, plus `children` and a forwarded
ref. `tabIndex` defaults to `-1`. It sets `data-base-ui-selection-area` and
renders the always-mounted live region.

### `Selection.Portal`

Accepts every Base UI `Popover.Portal` prop except `keepMounted`.

### `Selection.Positioner`

| Prop               | Type                                     | Default |
| :----------------- | :--------------------------------------- | :------ |
| `sideOffset`       | `number`                                 | `8`     |
| `collisionPadding` | `number \| { top, right, bottom, left }` | `8`     |
| `arrowPadding`     | `number`                                 | `5`     |
| `className`        | Base UI positioner class                 | -       |
| `style`            | Base UI positioner style                 | -       |
| `render`           | Base UI positioner render                | -       |

The anchor, side, alignment, and collision policy are internal. The
positioner renders nothing until a valid selection exists.

### `Selection.Popup`

Accepts Base UI `Popover.Popup` props except `initialFocus`, `finalFocus`,
`role`, `aria-label`, `aria-keyshortcuts`, and `render`. `render` accepts a
`Toolbar.Root` render target; the toolbar behavior stays on the element.

The popup composes `Toolbar.Root`, disables initial and final focus, prevents
pointer-down from clearing the selection, and handles the Tab exit.

### `Selection.Item`

Accepts Base UI `Toolbar.Button` props plus:

| Prop           | Type      | Default |
| :------------- | :-------- | :------ |
| `closeOnClick` | `boolean` | `true`  |

Your `onClick` runs first. With `closeOnClick`, the toolbar then closes with
`close-press` and restores focus and the range. Set `closeOnClick={false}` for
items that should keep the toolbar open, such as a color picker.

### `Selection.Separator`

Base UI `Toolbar.Separator` with a forwarded ref.

### `Selection.Arrow`

Base UI `Popover.Arrow` with a forwarded ref.

### `Selection.Viewport`

Base UI `Popover.Viewport` with a forwarded ref. Use it around content that
should animate between popup states.

## Preconditions and limitations

- Desktop pointer and keyboard only. Touch selections do not auto-open.
- No `input`, `textarea`, or `select` support.
- A selection must start and end in the same innermost Area.
- No shadow DOM support.
- Firefox is not in the test matrix yet.
- The default announcement is English.
- One Area per Root. Use nested Roots for nested Areas.
- ESM-only; CommonJS consumers need dynamic `import()`.
- Positioning assumes horizontal text flow. Vertical writing modes are not
  covered.

### Consumer responsibilities

- Own the toolbar's items and the actions they run. Call `restore()` before an
  action that needs the editor focused or the live range, and set
  `closeOnClick={false}` on items that should keep the toolbar open.
- Pass the required `label`, and override `announcement` when the default
  English text does not fit your product.
- Own the presentation: styles for the positioner, popup, arrow and viewport
  (including its inner `[data-current]` container), without removing the
  structural styles the component applies.
- Verify assistive-technology behavior manually — the live region, toolbar
  label and keyboard flow are guaranteed semantically, not visually.

## Contributing

Open to pull requests & suggestions.

## License

Licensed under the MIT License - see the [LICENSE file](LICENSE) for details.
