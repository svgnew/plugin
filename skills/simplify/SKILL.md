---
name: simplify
description: Reduce the color palette of a supplied SVG or a saved SVG.new design.
---

# Simplify SVG colors

Use the SVG.new connection for the requested file or design. If disconnected, ask the user to sign in through the connection. Choose `max_colors` from the requested palette size, from 1 through 256. Clarify the target if needed.

For a saved design, use the ID from the task or find the requested item with `list_vectorizations`. Check `inspect_svg` with `preview: true`, use `edit_svg` with `max_colors` and preview the saved copy. Use the new ID with `download_svg` for a fresh link.

For a supplied SVG, use `simplify_svg` with `max_colors` and the SVG text in `svg` or the user's HTTPS link in `svg_url`. Return the simplified SVG or the actual download link. Report color counts when available. Keep the source intact unless the user requests an overwrite. Simplifying colors uses no credits.
