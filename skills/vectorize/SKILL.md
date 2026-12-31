---
name: vectorize
description: Draw SVG icons and diagrams from paths, trace PNG, JPEG or WebP images, and preview, edit or download SVG.new designs.
---

# Create and edit SVGs

Use SVG.new for the design or image the user requested. If disconnected, ask the user to connect through Claude and approve access on SVG.new. In Claude Code, the connection is under `/mcp`. Resume the request after approval. Never ask for credentials in chat.

## Draw a design

For an original icon, logo or diagram, compose explicit vector paths and use `create_svg` with `width`, `height` and `paths`. Each path needs its own `d` geometry. Use hex colors for fills and strokes. A design drawn from paths does not need a reference image.

## Trace an existing image

Use only the source the user specified. If it is missing, ask for it. Accept PNG, JPEG or WebP up to 20 MB per image. A trace uses one credit.

- For an attached file, use `vectorize_file` with the provided file reference.
- For a public HTTPS image link, pass `image_url` to `vectorize`. For a small local image use a base64 image data URL in `image`.
- For a larger local image, use `create_upload` and send only that image to the returned signed HTTPS upload URL on `my.svg.new`. Pass the `upload_id` to `vectorize`.

## Inspect, edit or download

Use the saved ID from the current task. For a request about earlier work, use `list_vectorizations` to find the intended design. Clarify ambiguous choices. Check `get_account` only if the user asks about the connection or credit balance.

Use `inspect_svg` with `preview: true` to see indexed shapes. Apply the requested changes with `edit_svg`. Use the new ID for subsequent edits and previews. Preserve the original ID if the user wants both versions.

For a saved design, use `download_svg` with the chosen ID and a safe .svg filename. Set `inline: true` to request a small embedded SVG. Save the actual result if the client supports files or give the user the one-hour link. Keep links private and avoid overwriting existing files without permission. Drawing paths, inspecting, editing and downloading use no credits.
