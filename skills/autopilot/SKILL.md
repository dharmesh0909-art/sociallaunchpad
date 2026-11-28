---
name: autopilot
description: Sets up a recurring social media routine — a weekly planning run, daily post drafts, a weekly comments sweep and a monthly report — as scheduled tasks that prepare everything and wait for the user's approval. Use when the user says "autopilot", "har hafte apne aap", "automate my social media", "daily automation", "set and forget".
---

# Autopilot

1. Load `social-core`. Confirm the brand profile and the publishing route that will be used.
2. Agree the routine with the user (defaults in brackets):
   - Weekly planning run [Monday morning]: `trend-research` → `content-calendar` draft for the week
   - Daily draft [1 hour before the posting slot]: today's posts ready to approve
   - Comments sweep [Wed and Sat]: `community-replies` drafts
   - Monthly report [1st of the month]: `analytics-review` and learnings update
3. Create each run with the session's scheduling tools (call them "scheduled tasks" to the user). Write every task prompt so it stands alone: brand name, where the brand profile is, which skill to run, and the rule that nothing is published, scheduled or sent without the user's explicit yes in that run.
4. Prefer push notifications so the user knows a run is ready. Do not turn on email unless the user asks.
5. Tell the user what was scheduled, when (their local time), and that each run will wait for approval. If no scheduling tool is available, say so in one line and give a weekly checklist instead.
6. Never set a task to publish unattended.
