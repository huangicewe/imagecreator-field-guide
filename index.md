---
title: Check a screenshot before uploading it
---

# Check a screenshot before uploading it

A directory can reject a screenshot that looks sharp if it falls below the required width or height. Check both dimensions from the actual file you plan to upload.

On macOS, the sips command reports the width and height in pixels.

```sh
sips -g pixelWidth -g pixelHeight screenshot.jpg
```

Suppose the form asks for at least 1480 by 987 pixels and your original screenshot is 1440 by 900. The original ratio is 8:5. A 1600 by 1000 copy clears both limits and preserves that ratio. When you can, capture a fresh screenshot at the larger size to keep the interface text clear.

```sh
sips -Z 1600 screenshot.jpg --out screenshot-upload.jpg
sips -g pixelWidth -g pixelHeight screenshot-upload.jpg
```

This example assumes a landscape screenshot. Zoom in on the finished copy and check small text before submitting. Keep the original and the upload copy as separate files so you can return to the source if another directory asks for a different crop.

For generated assets in a screenshot, capture the interface with a representative example. [ImageCreator’s public prompt library](https://imagecreator.app/prompts) has editable starting points for product visuals and illustrations.
