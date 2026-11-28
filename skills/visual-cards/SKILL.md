---
name: visual-cards
description: Creates branded image cards — quote cards, announcement cards, stat cards, story frames, thumbnails and link previews — in any platform size. Use when a post needs an image and the user has none, or says "image bana do", "quote card", "story image", "thumbnail", "banner".
---

# Visual cards

1. Load `social-core` for brand colours and sizes.
2. Choose the size from the platform (see platforms.md). Keep text under 12 words per card; one focal message.
3. Render with `python3 ${CLAUDE_PLUGIN_ROOT}/skills/visual-cards/scripts/make_cards.py --spec card.json --out ./cards` (same spec as carousels; one slide = one card; optional `"kicker"` small top label and `"stat"` big number per slide).
4. Check the image visually before using it. Never include people's photos, logos or artwork the user doesn't own.
5. Return the image and alt text; hand off to `post` or the scheduler's media upload.
