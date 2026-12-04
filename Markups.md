The markup tools are down the right of the window and in the **Draw** menu. Pick a tool, draw on the sheet, and press **Esc** to go back to the select arrow.

## The tools

| Tool | Keys | How to use it |
| --- | --- | --- |
| Text | TX | Click to place text, or drag a box for the text to wrap in. |
| Callout | CA | Mark an area (box, circle or polygon), then click where the text goes. |
| Tag | TG | Click the spot the arrow points at, then where the text goes. The text has no box. |
| Cloud | CL | Draw a revision cloud round a box, circle or polygon. |
| Pen | PE | Draw freehand in the current line weight. |
| Highlight | HL | Draw a see-through marker stroke. |
| Line | LI | Draw a straight line ending in an arrow, a dot or a plain end. |
| Rectangle | RT | Click one corner, then the opposite corner. |
| Mask | MK | Draw a white box with no outline to blank out part of the drawing. Note that it only covers what's under it: that content is still in the file until you [apply redactions](Compare-and-QA-Checks#redact). |
| Select text | ST | Select the drawing's own text to copy it, or right-click it to highlight it. |

While drawing, **Shift** keeps lines straight across or up, and **Ctrl** places a point without snapping.

## Style

The bar along the top sets how new markups look. If markups are selected, changing a style changes them too.

| Group | What you can set |
| --- | --- |
| Line | Colour (also used for text), line end (arrow, dot, none), line weight (0.5 to 3 pt, or type any value from 0.1 to 20 and press Enter) |
| Text | Font, text size (8 to 24 pt, or type any value from 2 to 200 and press Enter), and left, centre or right alignment |
| Box | Shape of clouds and callouts (box, circle, polygon), outline (cloud, dashed, solid, none), fill colour, fill type (hatch, crosshatch, solid) |

Each tool remembers the style you last used with it, even after a restart. For example, turning the highlighter yellow doesn't change the other tools.

### Fills

You can fill any closed shape: a rectangle, cloud, callout area, closed CAD polyline or circle. Choose a fill colour and a fill type (hatch, crosshatch or solid).

In the fill picker, **Company colours** switches to your company's material colours (existing structure, concrete, steel, timber and so on). **Standard colours** switches back. The company colours are read from `company-colours.txt` in `%AppData%\PurpleStreamPDF`. The app writes that file with default colours the first time it runs. Each line holds one colour as `#RRGGBB name`, so you can edit it to change the colours.

## Select and edit

With the **Select** tool (MD):

- Click a markup to select it. Shift+click adds a markup to the selection or removes it.
- Drag a window over empty space to select everything it touches.
- Drag a markup to move it, or Ctrl+drag to drag a copy. Hold Shift to keep the move straight across or up.
- Double-click a markup, or press **F2**, to edit its text.
- Ctrl+click a selected cloud's edge to add a corner, and Ctrl+click a corner to remove it.

When you drag text, its box snaps in line with the edges and middles of nearby text boxes, and dashed guides show the alignment. Hold Ctrl, or switch Snap off, to place it freely.

**Edit** has Copy, Paste, **Paste in place** (Ctrl+Shift+V, which pastes at the same spot on the sheet), Delete and Select all. You can copy and paste markups between open documents. Ctrl+A selects every markup on the page, and pressing it again selects every markup in the document.

## Text boxes and leaders

All text sits in a box, which may be shown or hidden, with eight grips: the four corners and the middle of each side.

- **Add a leader**: select text that has no leader and drag one of its eight grips to where the leader should point. Text with a leader is a tag. You can also right-click one of the grips and choose **Add leader**.
- **Edit a leader**: click the leader to show the box grips, the break point and the end. Drag the start to another grip, or drag the end to another spot (the end snaps to the drawing; hold Ctrl to place it freely).
- **Bend a leader**: drag the break point in the middle of the leader. Near level or plumb, it snaps square so the legs run straight. Hold Ctrl to place it freely, or Ctrl+click it to straighten the leader again.
- **Remove a leader**: use **Remove leader** (RL), or right-click the leader and choose **Delete leader**.
- **Resize the box**: drag the small grip just off the bottom-right corner, and the text wraps to the new width.

When you move the text, the end of the leader stays on what it points at. Callouts work the same way: drag the text to move it without moving the marked area.

## Modify commands

These work on the selected markups. You'll find them in the row under the style bar and in the **Modify** menu. If you start Move, Copy, Rotate or Mirror with nothing selected, the app first asks you to select markups: select them, then press Enter.

| Command | Keys | How to use it |
| --- | --- | --- |
| Move | MV | Click a base point, then where it goes, or type a distance in real mm and press Enter. Shift locks the angle. Ctrl copies instead. |
| Copy | CO | Works like Move but keeps the original. |
| Rotate | RO | Click the centre, a reference point, then where the reference turns to, or type an angle. Ctrl rotates in 5° steps. Shift copies. |
| Mirror (draw a line) | DM | Click two points on a mirror line. The original stays; Ctrl moves instead. |
| Mirror (pick a line) | MM | Click a line of the drawing or the straight edge of a markup to mirror in. |
| Align | AL AC AR / AT AM AB | Line up the left edges, centres or right edges, or the tops, middles or bottoms. |
| Distribute | DH / DV | Space three or more markups evenly. The outermost two stay where they are. |
| Align text box widths | AW | Make text boxes as wide as the widest one, so their leaders start in line. |
| Bring to front / forward | FF / FW | Put the markup over the others, all the way or one step at a time. |
| Send backward / to back | BW / BB | Put the markup under the others, one step at a time or all the way. |

Text turns where it sits but stays level. Rectangles and box or round clouds turn only in steps of 90°.

## Who made a markup

Each markup is saved with your Windows user name and the time it was made, so other PDF viewers can list markups by author. Markups made by an [AI assistant](AI-Assistants) carry your name followed by "(AI)".
