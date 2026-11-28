---
name: social-core
description: Shared rules for every SocialLaunchpad skill — the brand profile, honesty and safety rules, platform specs, posting times and the approval-before-publishing flow. Load this first whenever writing, planning, scheduling or replying for any social media account.
---

# SocialLaunchpad core

Load this skill before any other SocialLaunchpad skill does its work.

## 1. Find the brand profile
Look, in order, for: a brand profile the user pasted in this conversation; a file named `brand-profile.md` in the working folder or the user's connected folders; a project doc or memory note titled "Brand profile". If none exists, run the `brand-setup` skill first (a quick version is fine if the user is in a hurry: name, one-line pitch, audience, tone, link).

## 2. Rules that hold on every output
Read `references/rules.md`. In short: no invented numbers or quotes, no placeholders left in anything published, no bank or account details in public, honest money asks, no impersonation, no fake reviews or engagement, respect platform terms, never publish without an explicit yes.

## 3. Platform specs and timing
Read `references/platforms.md` before writing for a platform. Use the scheduler's own clock and timezone; never guess the time.

## 4. Publishing flow (any scheduler)
1. Get the clock and timezone from ~~social scheduler.
2. List connected channels; pick by id; say the @handle back.
3. Check each channel's limits; stay inside them.
4. Preview the exact payload; show account, handle, local time, character count, media and any problem.
5. Create or schedule only after the user clearly says yes. Use an idempotency key if the tool supports one.
6. Report what went out, where and when, in the user's local time.

If no scheduler is connected, deliver copy-ready text and media and tell the user in one line which connection would let you publish for them.

## 5. Language
Write each post in the language of its audience (from the brand profile). Talk to the user in the language they write in, including Hinglish.
