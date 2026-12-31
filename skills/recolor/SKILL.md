---
name: recolor
description: Replace colors in SVG files or change specific shapes in a saved SVG.new design.
---

# Recolor an SVG

Use the SVG.new connection and the user's chosen design. If needed, ask the user to sign in through the connection. Ask which colors to replace when the intended mapping is unclear.

For a saved design, use its ID from the conversation or locate the requested item with `list_vectorizations`. Check `inspect_svg` with `preview: true` for shape indices and colors. Use `edit_svg` with the chosen `color_map` or `shapes`. Preview the new copy and call `download_svg` with its new ID when the user wants a file.

For a supplied SVG, use `recolor_svg` with the SVG text in `svg` or the user’s HTTPS link in `svg_url`. For example, `{"#ff0000":"#0000ff"}` replaces red fills with blue. Return the actual SVG or its signed link. Save a separate file unless the user requested an overwrite. Recoloring uses no credits.
