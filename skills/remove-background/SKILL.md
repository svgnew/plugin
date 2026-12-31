---
name: remove-background
description: Remove an SVG background using the corresponding original raster image.
---

# Remove an SVG background

Use the SVG.new connection for the selected SVG and its original PNG, JPEG or WebP image. Ask for a missing source image. If disconnected, ask the user to sign in through the connection. Background removal sends the original image to Replicate for processing and uses one credit.

Use `remove_background_file` for an attached raster file. Otherwise use `remove_background` with `image_url` for a public HTTPS image link, `image` for a small image data URL or `upload_id` for an uploaded image. For a local image up to 20 MB, `create_upload` supplies a signed HTTPS upload URL at `my.svg.new`. Send only the selected file there.

Pass the SVG as `svg` text or `svg_url`. Return the resulting SVG or its signed link. Save a separate file unless the user requested an overwrite. If a transparent raster preview is returned, identify it separately from the SVG.
