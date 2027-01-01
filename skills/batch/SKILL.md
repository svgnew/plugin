---
name: batch
description: Trace multiple selected images into SVGs and report the result for each image in a batch.
---

# Trace several images

Use the connector included with this plugin. Confirm the set of images when the selection is ambiguous. Each successful trace uses one credit and a batch holds up to ten PNG, JPEG or WebP images.

Send only the images the user chose to the batch tracing tool. Use compatible attachment references when available or the supplied image data. Ask for missing sources. Keep the returned batch identifier and check only unfinished work. Use the per-image links directly when complete. Do not repeat a submission that is still running. If the job needs more time, report its current state and retain the identifier.

Return the completed SVG files in the input order. Retry only corrected failures as a new job. Report individual failures and the actual counts. Preserve the source images.
