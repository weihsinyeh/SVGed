# SVGed

A small and simple SVG editor that runs in the browser. You can draw shapes, edit paths node by node, change colors and attributes, and edit the SVG source directly. The canvas and the code stay in sync, and files save straight back to disk.

It is a single HTML file with no build step and no dependencies to install.

## Quick start

Open `index.html` in Chrome or Edge:

```bash
google-chrome index.html
```

Firefox and Safari also work, but saving falls back to a regular download (see [Saving](#saving)).

Fonts load from Google Fonts. Offline, the editor still works and uses system fonts instead.

## Features

**Drawing**
- Rectangle, ellipse, line, freehand pencil, and text tools
- New text uses the **Linux Biolinum O** font. It isn't embedded in the SVG, so the font must be installed on the computer that shows the file; otherwise the text falls back to Noto Sans TC or another sans-serif font
- Change the font of the selected text in the **Font** box under **Text**. Pick from the list (the default font, fonts already in the drawing, and common fonts installed on this computer) or type any font name; names with spaces are quoted for you. It works on several texts at once and on text inside groups, and removes fonts set on parts of a text (`<tspan>`) so the whole text changes. A note appears when the font isn't installed on this computer
- Hold Shift for squares, circles, and lines locked to 45°
- Optional 10 px grid snapping

**Paint bucket**
- Press B (or the bucket in the toolbar), choose a fill and stroke color in the right panel, then click shapes to recolor them
- Click sets the fill, Shift-click sets the stroke, Alt-click picks up a shape's colors
- Inside a group, such as an imported SVG, only the part you click changes. The part is outlined before you click

**Editing**
- Select, move, and resize. Shift-click adds to the selection, and dragging on empty space selects everything inside the box
- Group and ungroup, duplicate, delete, and change stacking order
- Rotate by dragging the round handle above the selection box. Hold Shift to snap to 15° steps. Several shapes rotate together around the center of the selection
- Type an exact angle (degrees, clockwise) in the **Angle** box, or use the ↺ 90° / ↻ 90° buttons. Rotation is saved as `transform="rotate(θ cx cy)"`
- A rotated shape keeps its own selection box: the handles turn with it, resizing stretches it along its own sides, and W / H show its own width and height
- Resizing keeps stroke widths. The new size is written into the shape's own coordinates (including path data and every shape inside a group) instead of a scale transform
- **Reset stroke scale** removes the scale transform from the selected shapes (for example, ones resized by an older version) without changing their size or position, so their strokes show at their `stroke-width` value again
- Set fill, stroke, stroke width, and opacity with a color picker, preset swatches, or any CSS color value
- **= Fill** (next to Stroke) copies each selected shape's fill color to its stroke, and **= Stroke** (next to Fill) copies the stroke color to the fill. Inside a group, such as an imported SVG, every part uses its own color, and the color it had is replaced. Parts with no color to copy are left alone, and lines never get a fill
- Setting the fill to none (the **None** button, typing `none`, or the paint bucket) never makes a shape disappear: any part without a stroke first gets a stroke in its current fill color. Parts that already have a stroke keep it, and inside a group (such as an imported SVG) each part uses its own color. Ctrl+Z undoes the fill and the stroke together
- Select several shapes and drag the opacity slider, or type a percentage (0–100) next to it, to give them all the same opacity. The box shows **Mixed** when they differ. **Make opacity uniform** also removes the `opacity`, `fill-opacity`, and `stroke-opacity` inside them (for example, inside an imported SVG), so every part looks equally see-through
- Type exact X / Y / W / H values
- Edit, add, or remove any attribute on the selected element

**Path and curve editing**
- Double-click a path to edit its nodes. Rectangles, ellipses, lines, and polygons are converted to paths first
- Drag a node to move it, or drag its round handles to change the curve. Handles on smooth nodes stay mirrored; hold Alt to move one side only
- Double-click the outline to add a node without changing the shape
- Smooth a node, turn a segment into a curve or a straight line, or delete a node

**Source code**
- The **Code** tab shows the full SVG. Edits apply to the canvas as you type, and syntax errors are reported
- Paste SVG code anywhere with Ctrl+V to add it to the drawing
- Drag an `.svg` file onto the canvas to open it, or drop a PNG or JPG to insert it as an image

**Combining several SVGs**
- **Import** adds one or more `.svg` or image files to the current drawing without replacing it. You can also drop several files on the canvas at once, or hold Shift while dropping a single file
- Each SVG becomes its own group named after the file, so you can move, resize, or ungroup it, and it shows by name in the Layers tab
- Files keep their real size (`mm`, `pt`, `in` and other units are converted) and are laid out in a grid to the right of what is already on the page. The page grows to fit them, and Ctrl+Z undoes the import and the size change together
- If an imported file uses an `id` or a `<style>` class name that the drawing already uses, it is renamed (for example `grad1` to `grad1-2`) and every `url(#…)`, `href`, and CSS selector that points to it is updated, so gradients, clip paths, and styles don't affect the wrong file. Pasting SVG code gets the same fix

**Page size**
- Set the page width and height in the right panel when nothing is selected
- **Fit page to drawing** shrinks or grows the page to the edges of everything drawn, including strokes, and moves the drawing to the top-left corner. Ctrl+Z undoes it

**Themes**
- Pick a color theme from **Theme** at the top right. The choice is remembered
- **Macaron**: soft pastel colors (cream, pistachio, sky, peach, lavender, raspberry). It follows the system's light or dark mode
- **Picasso**: bold colors in tension (cobalt, vermilion, ochre, emerald, violet) with heavy black outlines and offset shadows
- The preset color swatches change with the theme. Your drawing's colors are never changed

**Safety net**
- Undo and redo (up to 200 steps)
- The current drawing is autosaved in the browser's local storage and restored when you reopen the page
- A `•` next to the file name means there are unsaved changes

## Saving

| Action | Shortcut | Behavior |
|---|---|---|
| Save | Ctrl+S | Writes back to the file you opened. A new drawing asks where to save the first time |
| Save as | Ctrl+Shift+S | Always asks for a new location |
| Copy SVG | | Copies the SVG code to the clipboard |

Writing straight to disk uses the [File System Access API](https://developer.mozilla.org/docs/Web/API/File_System_API), so it only works in Chromium-based browsers (Chrome, Edge, Brave, and others). The browser asks for permission the first time you save to a file. In other browsers, Save downloads the `.svg` to your downloads folder instead.

VS Code's built-in preview (Simple Browser / Live Preview) usually blocks both the color picker and saving, so open the file in a real browser.

## Keyboard shortcuts

| Key | Action |
|---|---|
| V R E L P T B H | Select, Rectangle, Ellipse, Line, Pencil, Text, Paint bucket, Pan |
| Space + drag | Pan |
| Scroll / Ctrl + scroll | Pan / Zoom |
| F | Fit the page in view |
| Ctrl+Z / Ctrl+Shift+Z | Undo / Redo |
| Ctrl+S / Ctrl+Shift+S | Save / Save as |
| Ctrl+A | Select all |
| Ctrl+C / Ctrl+V | Copy / Paste |
| Ctrl+D | Duplicate |
| Ctrl+G / Ctrl+Shift+G | Group / Ungroup |
| Arrow keys | Nudge 1 px (Shift: 10 px) |
| Delete | Delete the selection, or the selected node while editing nodes |
| Esc | Finish node editing, or clear the selection |
| Enter | Finish node editing |

## Notes and limitations

- **Path data is rewritten after a node edit.** Once you change a path's nodes, its `d` attribute is saved with absolute coordinates, and `S`/`T` commands are expanded to `C`/`Q`. The shape stays the same.
- **Arcs (`A` commands) have no handles.** You can move their end points, or use **Make curve** to turn the arc into a Bézier curve you can bend.
- **CSS-styled files.** Files exported from Illustrator, Inkscape, or Figma often set colors with `<style>` classes. When a class would override a color you pick, the editor writes it as an inline `style="fill:…"` so the change shows up.
- **Styles in imported files are not scoped.** Class names are renamed when they clash, but a rule such as `rect { fill: red }` or `* { … }` in one imported file still applies to the whole drawing.
- **Some resizes still use a transform.** Text, `<use>`, shapes with a skewed transform, and anything that uses a clip path, mask, filter, pattern, or `userSpaceOnUse` gradient are scaled with a transform, and their stroke widths are divided by the scale to compensate. Stretching one of these in only one direction still makes its horizontal and vertical strokes differ in thickness.
- **Arcs become curves when stretched.** Stretching a path in only one direction turns rotated arcs (`A` commands) into Bézier curves of the same shape.
- **Imported files are cleaned.** `<script>`, `<foreignObject>`, and `on…` event attributes are removed when you open or paste an SVG.
- **Exported files** use `width`, `height`, and `viewBox="0 0 W H"` from the document size, which you can set in the right panel when nothing is selected.

## Project structure

```
svgedit/
├── index.html   # the whole editor: HTML, CSS, and JavaScript
└── README.md
```
