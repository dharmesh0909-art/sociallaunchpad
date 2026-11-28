---
name: post-editor
description: Changes posts that are scheduled or already live — fix typos, update captions, swap images, change the time, add a link or first comment, or delete — through the scheduler or the platform in the browser, after approval. Use when the user says "post change karo", "edit post", "caption badlo", "reschedule", "delete that post", "fix the typo".
---

# Post editor

1. Load `social-core`. Ask which post (platform, date or first words) and what should change.
2. Find it: the scheduler's post list for scheduled posts; the platform in the browser for live posts.
3. Show the current text next to the new text (and old vs new image or time) and wait for a yes.
4. Apply, by case:
   - **Scheduled post:** use the scheduler's edit if it has one; otherwise delete that one post and create the corrected one at the same time (tell the user this is how the change is made).
   - **Live post, platform allows edits** (LinkedIn, Facebook and Instagram captions, YouTube titles and descriptions): edit in place through the browser and save.
   - **Live post, platform doesn't allow that edit** (images on most platforms, X without an edit window): offer to add a correction comment, or delete and repost — delete only after a separate, explicit yes, because likes and comments are lost.
5. Confirm what changed and where, and keep a short change log in the working folder (`post-changes.md`: date, platform, post, before → after).
6. Never edit or delete someone else's post or comment, and never edit a post to change its meaning after people have reacted without saying so (add "Edited:" where it matters).
