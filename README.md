# SVG.new for Claude

Draw a vector icon from paths or turn a PNG, JPEG or WebP image into an editable SVG. Preview the result, adjust individual shapes and save the original and an edited copy.

## Connect

Add SVG.new from the Claude directory and approve the connection on SVG.new. You can create an account there or sign in to an existing one. In Claude Code you can also install the plugin from this repository.

```text
/plugin marketplace add svgnew/plugin
/plugin install svg-vectorizer@svg-new-tools
```

Open `/mcp`, choose the plugin’s `svg-new` server and select **Authenticate**. The plugin uses OAuth with `https://svg.new/api/mcp`. Account credentials stay on the sign-in page.

## Try it

- “Draw a two-color sailboat icon using vector paths. Show me a preview and save it as sailboat.svg.”
- “Make a copy with orange sails at 64 pixels wide. Keep the original and give me both files.”
- “Trace this logo, remove the background using the original image and reduce it to four colors.”

## Skills

| Claude Code command | Task |
| --- | --- |
| `/svg-vectorizer:vectorize` | Draw an icon, trace an image, inspect a saved design, edit a copy or download an SVG |
| `/svg-vectorizer:recolor` | Replace fill colors or change selected shapes |
| `/svg-vectorizer:simplify` | Reduce the palette |
| `/svg-vectorizer:remove-background` | Use the original raster to remove an SVG background |
| `/svg-vectorizer:batch` | Trace up to ten images per batch |

## Files and credits

An SVG.new account is required. Tracing and background removal each use one credit per image. Drawing paths, previews, edits and downloads use no credits. `get_account` checks the signed-in email and remaining credits.

`create_svg` draws explicit vector paths. `inspect_svg` returns a shape list and an optional preview. `edit_svg` preserves the original and saves a copy with a new ID. Use that ID with `download_svg` to get a fresh one-hour download link. Keep signed links, editor links and design IDs private. Browser-only changes to a design stay in that browser.

## Privacy and support

The plugin sends the requested image, SVG, paths or edit instructions to SVG.new. Tracing, drawing and editing save designs in your SVG.new account history. The service retains that history while the account exists. The connector uses `https://svg.new/api/mcp` and SVG.new file storage at `https://my.svg.new` for uploads and downloads. Background removal sends the source image to Replicate for processing.

[Privacy policy](https://svg.new/privacy) · [Terms](https://svg.new/terms) · [Support](https://svg.new/support) · contact@svg.new
