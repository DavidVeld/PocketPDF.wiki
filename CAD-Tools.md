The CAD tools let you draw on the sheet in real millimetres. They are still experimental, and they switch on once the sheet has a [scale](Measuring-and-Scale). Everything you draw with them goes on its own CAD layer, which you can hide with **View ▸ Show CAD layer**.

## Type sizes

With a CAD tool active, you can type a size at any time. It goes into the boxes in the status bar, and Enter applies it.

You can also take a size from the drawing: click the picker beside a size box, then click two points on the sheet. The distance between them goes into the box, and the command carries on.

While drawing, **Shift** limits lines to steps of 0, 30, 45, 60 and 90°, and **Ctrl** keeps them straight across or up.

## The tools

| Tool | Keys | How to use it |
| --- | --- | --- |
| Line | DL | Click two points, or type a length to draw towards the cursor. |
| Polyline | PL | Click several points. Click the first point again to close the shape. |
| Rectangle | DR | Click two corners, or type a width and length. |
| Circle | CI | Click the centre, then a point on the circle, or type a diameter or radius. |
| Offset | OF | Copy a CAD line or circle, or a line of the drawing itself, to one side at the distance you type. A dashed gridline is copied whole. |
| Trim | TR | Click a CAD line to cut it back to the lines that cross it. Drag a window from empty space to trim every line its edge crosses. Hold **Shift** to extend lines to the next line instead. |
| Hatch | HA | Fill a region closed off by CAD lines with hatch, crosshatch or solid, in the fill colour. |
| Dimension | DI | Click two points, then where the dimension line goes. It uses the dimension style set in **File ▸ Settings**. |
| Join | JN | Join the selected CAD lines into one polyline with clean corners. |

## Change a length by its dimension

With the Select tool, double-click a dimension and type a new length:

- A shape that both ends of the dimension sit on stretches. For example, a circle grows.
- A shape that only the far end sits on moves.
- Dimensions on those shapes update to match.

## DXF in and out

With the [[tool palette|Tool Palette and Symbols]] switched on:

- **File ▸ Import DXF…** places the lines, polylines, arcs and circles of an ASCII DXF file on the page at the sheet's scale. Press R or Space to turn it, then click to place it.
- **File ▸ Export DXF…** saves the page's CAD lines and circles as a DXF file in real millimetres.
