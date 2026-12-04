These checks are in the **Tools** menu.

## Compare with an old revision

**Compare with old revision** overlays an old revision on the current one: the old drawing in red and the new one in blue.

1. If the two don't sit on top of each other, line them up on two points.
2. Let the app put a cloud round every change. The clouds use the style set in **File ▸ Settings**.
3. Export the overlay, or carry on marking it up.

## Check text overlaps

**Check text overlaps** puts a QA box round every piece of text on the page that has lines, arrows or fills running through it.

## Check spelling

**Check spelling** puts a QA box round each word on the page that isn't in the dictionary, including text in capitals. It uses the Windows spell checker in your Windows language. Words touching a number (150mm, S355) and short abbreviations (TBC, MEP) are skipped.

## Clear QA markers

**Clear QA markers** removes the boxes the QA checks made from every page of the document in one undo step. Your other markups stay. You can change how QA boxes look in **File ▸ Settings**.

## Redact

The [Mask](Markups) tool only covers content: what's under a mask is still in the file. To take it out of the file for good, use **Apply redactions**:

- Text that reaches under a mask is removed whole, including the part of its line outside the mask.
- Lines and fills are cut at the edge of the mask.
- Images are painted white under the mask.
- Markups that a mask covers completely are removed.

The masks stay to show where something was taken out. The app warns you before it redacts. If something under a mask can't be cut out on its own, the warning says so, and that page becomes an image of itself: its text can no longer be selected or searched, and its lines no longer snap. The file changes when you save.
