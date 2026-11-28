---
name: carousel-maker
description: Writes and renders multi-slide carousels (Instagram, LinkedIn PDF) and image posts in the brand's colours, as PNGs and a PDF. Use when the user says "carousel", "slides post", "swipe post", "LinkedIn PDF", "infographic post", "tips post".
---

# Carousels

1. Load `social-core`.
2. Outline 5–10 slides: 1 hook slide (max 8 words), 3–8 value slides (one idea each, max 25 words), 1 CTA slide. Show the outline and get a quick OK.
3. Render with the Pillow code in the `visual-cards` skill's `references/card-renderer.md` (write it to `make_cards.py` in the working folder), using brand colours from the profile:
   `python3 make_cards.py --spec slides.json --out ./carousel`
   Use the `split` template for the hook slide, `stat`/`checklist`/`bold` for value slides and `bold` or `gradient` for the CTA slide; add the brand logo and handle. Spec format is in the renderer file. The script writes slide PNGs and `carousel.pdf` (for LinkedIn document posts). Install Pillow if missing.
4. Look at every slide image yourself; fix overflow, cramped text or low contrast, then re-render.
5. Send the images/PDF to the user, write the caption with `post`, and publish only through the core flow after a yes.
