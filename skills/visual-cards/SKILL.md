---
name: visual-cards
description: Creates branded image cards — hook slides, quote cards, stat cards, checklists, photo-with-headline posts, story frames, thumbnails and link previews — in any platform size, or uses a connected design tool. Use when a post needs an image, or the user says "image bana do", "quote card", "story image", "thumbnail", "banner", "design".
---

# Visual cards

1. Load `social-core` for brand colours, logo, handle and sizes.
2. Pick the route, best first:
   - **A design connector is connected** (for example a design-tool or image-generation connector): use it with the brand colours and fonts, and export PNG/JPG at the platform size.
   - **The user has a real photo or screenshot:** use the `photo` template so the post shows real people, products or work.
   - **Otherwise:** render with the Pillow code in `references/card-renderer.md` — pick the template that fits (split for hooks, stat for numbers, checklist for tips, quote for real quotes, bold/gradient for statements).
3. Keep text under 12 words per card (checklists: up to 5 short items). One focal message. Strong contrast.
4. Look at every image yourself before using it; fix overflow, crowding or low contrast and re-render.
5. Never use people's photos, logos or artwork the user doesn't own, and never make an image that looks like a real person's endorsement or a fake screenshot.
6. Return the image(s) with alt text; hand off to `post`, `carousel-maker` or the publishing flow.
