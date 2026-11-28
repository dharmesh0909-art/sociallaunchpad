---
name: post
description: Turns one idea, update, photo or link into ready posts for LinkedIn, Instagram, X, Facebook, Threads, WhatsApp and Telegram, with image, and publishes or schedules them after approval. Use when the user says "post karo", "write a post", "aaj ka post", "announce this", "caption", "tweet", "LinkedIn post", or shares something to share.
---

# One idea → every platform

1. Load `social-core` (brand profile, rules, platform specs).
2. Clarify only what is missing: the key message, any number or link, which platforms (default: those in the brand profile).
3. Write one version per platform following its spec — not a copy-paste: LinkedIn story-style, Instagram hook + caption + image brief, X single post or thread, WhatsApp status + broadcast, etc.
4. Give each version a strong first line. Offer 2 alternative hooks for the main platform.
5. Media: use the user's photo or video if given; otherwise make an image card with the `visual-cards` skill. Add alt text for every image.
6. Self-check against the rules (numbers, placeholders, money line, links, limits). Fix before showing.
7. Show everything in one message; ask: publish now, schedule (suggest the best slot from the profile), or edit.
8. Publish only via the core publishing flow after a clear yes. WhatsApp and any platform not connected: copy-ready blocks plus a `https://wa.me/?text=` share link (URL-encoded) for WhatsApp.
