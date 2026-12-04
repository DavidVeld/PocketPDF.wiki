An AI assistant on your computer can look at the open drawing and mark it up while you watch. For example, you can ask it to "highlight every UB on this sheet" or "cloud the gridlines". The assistant has to support MCP; Claude does, for one.

## Switch it on

1. Open **File ▸ Settings** and tick **Let AI assistants work on the open drawing**.
2. Connect your assistant:
   - **Claude desktop app**: press **Register with Claude** next to the setting, then quit Claude fully and open it again. PurpleStreamPDF then appears among the connectors in a chat's **+** menu.
   - **Claude Code**: run
     ```
     claude mcp add --transport http purplestream http://127.0.0.1:47823/mcp
     ```
   - **Other assistants**: connect them to `http://127.0.0.1:47823/mcp`.

Only programs on the same computer can connect, so Claude on the web or on a phone can't reach the app.

## What it can do

- Read the page list and the scales, and view a page or part of one as an image
- Read and search the text on the page
- Add highlights, rectangles, clouds, lines, arrows, pen strokes and text
- Draw CAD lines, circles and dimensions on the CAD layer
- Set the drawing scale, for example "draw this detail at 1:10 in CAD lines"
- List, change and delete markups that are already there, for example "list every Delete markup" or "turn the Comments blue"

The review tools in the [[tool palette|Tool Palette and Symbols]] (delete, edit, add) are designed for this: mark up what you want changed, then ask the assistant to act on it.

## Staying in control

- You can undo each request in one step with **Undo**.
- Markups the assistant adds or changes carry your name followed by "(AI)".
- The assistant never saves the file. Saving is up to you.
