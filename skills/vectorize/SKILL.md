---
name: vectorize
description: Convert PNG, JPEG and WebP images into editable SVGs. Use for tracing an image, downloading or editing a saved design or drawing new vector paths.
---

# Convert an image to SVG

Use the connector included with this plugin. Trace the supplied original directly. Preserve shapes and colors unless the user requests changes. Each successful trace uses one credit. Send only artwork the user chose to share.

## Choose the original

Use the attachment tool when Claude provides a compatible file reference. Follow the file input shown by Claude. For a public HTTPS image link, use the tracing tool with that link. For multiple images, use the batch tracing skill.

If only a preview or filename is visible, ask for the original file or a usable link. Never guess a reference or redraw an image requested for tracing. Respect requests to avoid uploads. If disconnected, let the user authorize the connector in Claude, then resume. Never ask for credentials in chat.

## Return the file

Return the actual SVG or its one-hour download link and the editor link. Keep links and design identifiers private. For an expired download, use the connector's download tool with the saved identifier. There is no need to repeat a conversion. If a paid operation times out, reuse its original operation identifier and inputs when supported.

## Other requests

For earlier work, search the connected account's history. Ask which design to use if several match. Preview the selected artwork, edit a copy and keep its new identifier. Retain the original if the user wants both versions.

For a new icon or diagram, create explicit paths using the requested canvas dimensions, fills and strokes. Drawing paths, previews, editing and downloads use no credits. Check the account balance only on request. Keep the account email private unless requested.
