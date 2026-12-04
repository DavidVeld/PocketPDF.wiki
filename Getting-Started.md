## Install

1. Install the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download) if it isn't already on the computer. The app runs on Windows 10 or 11.
2. Download the latest zip from [Releases](https://github.com/DavidVeld/PocketPDF/releases) and unzip it.
3. Run `PurpleStreamPDF.exe`.

When it starts, the app checks GitHub for a newer release and offers to open its download page if there is one. **Help ▸ Check for updates** runs the same check whenever you want. The version you have is shown in the title bar and under **Help ▸ About**.

## Open drawings

- **File ▸ Open** (Ctrl+O), or **File ▸ Open recent**.
- Open a PDF from Explorer. If you open several PDFs together, or open one while the app is already running, they all open as tabs in the same window.
- **File ▸ New sheet** (Ctrl+N) makes a blank page from A4 to A0 or a custom size, in portrait or landscape.

Each tab has its own undo history, page, zoom, scale and compare. Ctrl+Tab and Ctrl+Shift+Tab move between tabs, and Ctrl+W closes the current tab.

## The window

- **Along the top**: the style for new markups (colour, line end, weight, font, text size, box shape, fill). See [[Markups]].
- **Under the style bar**: the commands for selected markups (move, copy, rotate, mirror, order, align).
- **Down the right**: the drawing tools, with the [[tool palette|Tool Palette and Symbols]] beside them if you have switched it on.
- **Status bar**: the page list switch, Snap and its settings, rotate page, page buttons, fit and zoom, the cursor position in real millimetres, and the drawing scale.

**View ▸ Dark mode** switches the window to dark. The drawing itself stays on white paper.

## Move around the sheet

| Do | To |
| --- | --- |
| Mouse wheel | Zoom, keeping the point under the cursor where it is |
| Drag with the middle button | Pan |
| Double-click the middle button, Ctrl+0, or type ZF | Fit the page in the window |
| Page Up / Page Down, Home / End | Go to the previous or next page, or the first or last page |
| Type a number in the status bar | Go to that page |

When you zoom in close on a large sheet, **View ▸ Sharp close zoom** redraws the visible part sharply. If you switch **View ▸ Line weights** off, every line is drawn one pixel wide, which makes dense drawings easier to read.

## Save

**File ▸ Save** (Ctrl+S) writes your markups into the PDF as standard annotations. **Save as** (Ctrl+Shift+S) can also save a copy with the markups *flattened*: they are drawn into the page, so whoever receives the file can't move, edit or hide them. See [[Pages and PDFs]].

## Settings

**File ▸ Settings** has a list of settings on each tab, one row per setting, which you edit in place:

- **General**: how QA boxes, compare clouds and new CAD dimensions look, and the switch that lets [[AI Assistants]] work on the drawing.
- **Tool palette**: the work-in-progress switch, the symbol folders, and which folder rows the palette shows.
- **Shortcuts**: the letters for every command. See [[Keyboard Shortcuts]].

The settings are stored in `%AppData%\PurpleStreamPDF`.
