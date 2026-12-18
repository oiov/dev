---
{
  "title": "I built Iconce to make matching icons for projects",
  "slug": "iconce-icon-generator",
  "description": "Use Iconce to edit original 3D icons or your own artwork, try materials, compare versions, and export transparent images or a Web favicon pack. A rocket walkthrough shows the result.",
  "publishedAt": "2026-12-18T02:11:23.000Z",
  "categories": ["工具分享", "建站"],
  "cover": "/article/iconce-icon-generator/images/cover.webp"
}
---

I've been working on [Iconce](https://iconce.com/), an online icon generator and editing studio. Start with an original icon or upload your own SVG or image, change its colors and finish, try motion, and export the files your project needs.

Websites often need a few visual pieces after the code is done: an illustration for the hero, icons for feature cards, and something recognizable in a browser tab. I wanted to put that work in one place, with a way to keep a set of icons visually consistent.

Here's a walkthrough with a little rocket.

## Pick an icon or bring your own

The [original icon library](https://iconce.com/icons) includes rockets, planets, animals, cameras, and other objects. Open an icon's detail page to download its transparent PNG or GLB model, or choose **Use in studio** to edit it.

I chose [Cinder Rocket](https://iconce.com/icons/cinder-rocket), which starts with red fins. The studio puts assets on the left, the canvas in the middle, and style, editing, 3D, motion, and export controls on the right.

For your own artwork, use **Add assets** to upload SVG, PNG, JPEG, or WebP. Convert SVG text to paths first. For designs with linked images or unsupported effects, export a transparent PNG from your design tool before importing it.

For search, download, and menu buttons, the earlier [Lucide SVG icon guide](/en/blog/free-svg-icons-lucide) covers a practical starting point. Here, I'm using a 3D icon as an illustration.

## Give the rocket a different finish

With the rocket selected, open **Style → 3D materials**, choose **Gold**, and click **Save this style version**. A second version appears beneath the canvas, while the red original remains available.

![Iconce studio with a gold rocket, an asset list on the left, and 3D material, roughness, metalness, lighting, and rotation controls on the right](/article/iconce-icon-generator/images/studio-3d.webp)

I kept both the original and the metallic version. The **3D** panel lets you adjust roughness, metalness, lighting, and rotation. You can also drag the model on the canvas to find an angle. Increasing roughness spreads out a sharp highlight when the surface looks too shiny.

The **PNG crafts** tools offer 24 finishes, including clay, knit, layered paper, frosted glass, and pixel art. Applying a craft to an image creates an image version; a 3D model keeps its material controls.

For a matching set, choose a palette and material first, then check the whole set together. An icon that is much brighter, larger, or more dramatically angled than its neighbors often needs a small adjustment before it fits the page.

Uploads, local recoloring, material adjustments, and exports are free to use. You can start with library artwork and try the editing workflow straight away.

## Describe a change to the design assistant

The **Design assistant** at the top of the studio can prepare edits from natural language. Sign in, select a 3D icon, and try a request such as:

> Keep the rocket's shape. Change the material to champagne gold and soften the highlights. Show a preview before applying the changes.

Inspect the preview, then apply it if you like the result. Follow up with a specific change, such as keeping the color and adjusting only the highlights. The [design assistant guide](https://iconce.com/docs/edit-a-3d-icon-with-ai) walks through materials, roughness, and a looping rotation using a planet model.

To generate new artwork from text, use **Add assets → AI generate** and describe the object, palette, and intended use. For example:

> An open book icon for a reading app. Rounded 3D style, cream pages, orange cover, transparent background, no lettering, clear at small sizes.

AI image generation uses credits; the submission button shows the cost, and signup includes trial credits. Existing artwork can go through local editing and export without generating a new image.

There's also an **MCP** entry for connecting an external agent to the open studio. It can inspect assets, preview changes, and apply or undo edits. The [agent connection guide](https://iconce.com/docs/connect-an-agent) has the setup details.

## Export the version you want

Open **Export** and check the source version. An approved version takes priority; otherwise, export uses the currently selected version. This is worth checking after trying several finishes.

| Next use | Format |
| --- | --- |
| A website, cover, or design mockup | Transparent PNG or WebP |
| Further editing of vector paths | SVG, when the source has vector paths |
| Another viewing angle or a 3D scene | GLB, when the asset has geometry |
| A playing animation | An available motion format such as GIF |

I exported the metallic rocket as a **512 × 512 transparent PNG**. The preview shows the actual generated file before download. Checking the downloaded file confirmed a 512 × 512 image with an alpha channel containing transparent and opaque pixels.

![Iconce export preview showing the metallic rocket as a transparent PNG, its actual 512 × 512 dimensions, and the download button](/article/iconce-icon-generator/images/export-preview.webp)

A PNG with 3D lighting records a single view. A GLB model can retain geometry for other viewing angles. Applying a metallic finish to a flat image produces an image, rather than a model you can rotate. The [PNG and GLB explanation](https://iconce.com/blog/3d-icon-or-glb) covers that distinction.

## Download the favicon files together

The export panel also has a **Platform resource pack** option.

I selected **Web / PWA / favicon** and downloaded a ZIP containing 11 files: PNGs at 16, 32, 48, 180, 192, and 512 pixels, a maskable icon, `favicon.ico`, `manifest.webmanifest`, and two files with instructions and provenance. The PNG dimensions matched the file list after extraction.

Copy the files you need into your project's public directory and update the references. Edit the generated manifest's application name, theme color, and start URL for your site. Before release, check the browser tab and a phone's home screen; a detailed illustration may need a simpler companion at 16 pixels.

If your tool still needs a public URL, the [Cloudflare Workers website guide](/en/blog/cloudflare-workers-free-tool) covers deployment.

Original 3D library artwork can be used in personal and commercial projects without attribution, subject to the license on each icon's detail page. Source files cannot be resold as an icon pack or used to mirror the library. Uploaded artwork and third-party marks retain their own terms.

[Pick an icon in Iconce](https://iconce.com/icons), try your website's main color, and drop the exported result into the page. That's a useful first run before making the rest of the set.
