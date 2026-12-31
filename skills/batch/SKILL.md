---
name: batch
description: Convert a specific set of PNG, JPEG or WebP images to SVG and check the results of a batch.
---

# Trace a batch

Use the SVG.new connection. If disconnected, ask the user to sign in through the connection. Select only the images the user specified. Confirm ambiguous selections before sending files. A batch takes up to ten images and costs one credit per image.

For attached files, pass their supplied references to `batch_vectorize_files`. For other inputs, pass public HTTPS links as `image_urls`, small image data URLs as `images` or upload references as `upload_ids` to `batch_vectorize`. For a local image up to 20 MB, `create_upload` supplies a signed HTTPS upload URL at `my.svg.new`. Upload only that image.

Keep the returned batch ID. Use `get_batch_status` to check the job. If it is still running, report the actual status and retain the ID for a later check. Avoid resubmitting the same job. Report successful and failed items separately.

Return the actual download links for completed items or save the files to the requested destination without overwriting unrelated files. For a saved design with an expired link, call `download_svg` with its saved ID.
