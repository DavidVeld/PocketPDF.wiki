The tool palette is a side panel of ready-made tools and symbols. It is still a work in progress, so it is off by default. To switch it on, tick **File ▸ Settings ▸ Show tool palette (WIP)**. **View ▸ Tool palette** then shows and hides it.

![The tool palette beside a 1:20 sheet of steel sections](https://raw.githubusercontent.com/DavidVeld/PocketPDF/master/img/tool-palette.png)

Drag the left edge of the palette to make it wider or narrower, and the app keeps that width for next time. The gear button at the top opens **Settings ▸ Tool palette**, where you choose which steel families and other folder rows the palette shows.

## Review tools

Dashed-box callouts whose colour says **delete**, **edit** or **add**. Use them for review markups that a script or an [AI assistant](AI-Assistants) can act on. The magenta **Comment** is a note for the reviewer to read and doesn't ask for a change.

## My tools

You can save a markup's tool and style under a name: right-click the markup and choose **Save to tool palette…**. To rename or remove a saved tool, right-click it in the palette. A saved tool keeps its own style and doesn't change the style of the tool it's based on.

## Place a symbol

Click a symbol to carry it onto the page, or drag it there. Press **R** or **Space** to turn it before you click to place it.

Sections come with a centre line each way through their centroid, which makes them easy to snap to, and a hatched section. These are separate lines and a hatch, so you can delete them. Sections are drawn in black whatever colour is picked, in the current line weight, and their hatch uses the current fill type.

A folder inside a section, such as Steel\UB, is a single row. The small button at the right end of the row lists the folder's symbols. When you pick one, the app places it and remembers it as the row's symbol, so clicking the row again places the same size.

Some symbols have a length or depth. While you place them, type it in the **Length** or **Depth** box in the status bar and press Enter (or move the mouse) to redraw the symbol. The app remembers the last value.

## What's included

| Section | Contents |
| --- | --- |
| Steel | UK universal beams (UB, including UKB), universal columns (UC, including UKC), parallel flange channels (PFC), square, rectangular and circular hollow sections (SHS, RHS, CHS), equal and unequal angles (EA, UKA), and European HEA, HEB, HEM and IPE. All are drawn with their root and corner radii and placed by their centroid. |
| Timber | UK regularised and CLS sizes (38x63 to 200x300), drawn with a diagonal cross. A Grain row has a knot and grain marks for timber seen in elevation. |
| Fixings | **Bolt side** (M8 to M39, with the clamped length typed while placing) and **Bolt top**, general **Screws** (ø3.5 to ø12), **Coach screws** (ø6 to ø20), **Shear studs** (ø16 to ø25, height after welding), and **Resin anchors** (M8 to M30, embedment depth). |
| Masks | **Opaque break line**: a break line over a white mask that blanks out the drawing beyond the break. Type its Length and Depth while placing it. Like the Mask tool, it only covers what's under it. |
| Symbols | Break line, section mark, round target, square target and grid line. These are drawn at a fixed size on paper, so they look the same at any scale. Add the section letter or grid name with a text markup. |

Steel, timber and fixings are drawn in real millimetres, so the sheet needs a [scale](Measuring-and-Scale).

## Your own symbols

The palette reads symbols from three places: the program's own Symbols folder, a shared folder (which it only reads) and a local folder. You set the shared and local folders in **File ▸ Settings ▸ Tool palette**. Each subfolder becomes a section of the palette.

A symbol can be either of these:

- a **DXF file**, drawn 1:1 in mm with its insertion point at 0,0
- a **.script file**, which draws a family of sizes from simple commands

A script has one `size` line per size, followed by the drawing commands that run for each size:

```
# A plain rectangle in each size, centred on 0,0
size 100x50 b=100 h=50
size 200x100 b=200 h=100
move -b/2 -h/2
line b/2 -h/2
line b/2 h/2
line -b/2 h/2
close
```

| Command | Does |
| --- | --- |
| `move x y`, `line x y`, `close` | Start a line, draw a line to a point, close the shape |
| `arc cx cy r start sweep`, `circle cx cy r` | Draw an arc or a circle |
| `fill` | Close the line and fill it solid |
| `mask` | Close the line and fill and outline it in white |
| `repeat n` … `end` | Repeat the lines between n times, with `i` counting 0, 1, 2… |
| `paper` | Use mm on paper instead of real mm |
| `asdrawn` | Place the symbol without the hatch and centre lines that sections get |
| `nohatch` | Place it without the hatch only |
| `linewidth 0.5` | Draw lines no thicker than 0.5 pt |
| `length 100`, `depth 300` | Give the symbol a length `L` or depth `D` that's typed while placing |

Any number can be a sum using the size's values, written without spaces, such as `b/2-tw`. A `#` starts a comment. Look at the shipped scripts in the Symbols folder for complete examples.
