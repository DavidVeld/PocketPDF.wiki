## Set the scale

Measuring and the [[CAD Tools]] need to know the sheet's scale. The scale is shown at the right of the status bar in one of three colours:

| Colour | Meaning |
| --- | --- |
| Green | A scale is set. |
| Orange | The scale was read from the sheet but hasn't been confirmed yet. Click it and confirm it from its menu. |
| Red | There is no scale. |

You can set the scale in three ways:

- **Pick it**: click the scale in the status bar and choose 1:50, 1:100 and so on.
- **Calibrate** (CB): click both ends of a length you know and type its real length.
- **Read it from the sheet**: if a page has no scale set, the app uses the "1:###" written furthest towards the bottom right of the page. "NTS" is skipped.

Each page keeps its own scale. If you change the scale after adding CAD dimensions, the app asks whether to update them to the new scale. **No** keeps their values, and new dimensions use the new scale.

## Measure

Pick **Measure** (ME) to measure distances, lengths along several points, and areas, all at the sheet's scale.

Measurements are temporary: they disappear when you press Esc or pick another tool. To keep a dimension on the sheet, use the CAD **Dimension** tool (DI) instead. See [[CAD Tools]].

The status bar also shows the cursor position in real millimetres.

## Snap

Points you click snap to:

- the drawing's line ends, crossings, circle centres and midpoints
- a right angle from the last point you placed (perpendicular)
- the corners, edges, circle centres and quarter points of markups and CAD lines

**Snap** in the status bar (or SO) switches snapping on and off, and the button next to it chooses which kinds of snap are on. Hold **Ctrl** while clicking to place a single point without snapping.
