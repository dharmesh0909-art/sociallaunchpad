---
name: analytics-review
description: Runs SocialLaunchpad's own analytics engine on the user's social data — engagement rates, best-time heatmap, format/pillar/platform performance, weekly trends, spikes and drops, forecasts — and produces a dashboard plus next actions. Use when the user says "analytics", "report", "dashboard", "kya chal raha hai", "which posts worked", "growth review", "best time to post".
---

# Analytics review

1. Load `social-core`.
2. Collect post-level data into `posts.csv` (columns in `references/analytics-engine.md`), first route available: ~~analytics connector; the platforms' insights pages through a browser (`social-core` → `references/browser-actions.md`); platform CSV exports or screenshots from the user. Keep a running `posts.csv` in the working folder and append new rows rather than starting over. Never invent a number; leave missing metrics blank.
3. Run the engine from `references/analytics-engine.md`. Open `dashboard.html` yourself (or look at a screenshot) to check it rendered.
4. Deliver the dashboard: publish it as a dashboard or page artifact if the session offers one, otherwise send the HTML file. Keep `metrics.json` for the learning loop.
5. Write the review: 3 wins, 3 problems, 5 specific actions (keep, stop, test), one experiment with its success metric, and the best posting slots from the heatmap (only where there are at least 3 posts in that slot; say so when data is thin).
6. Update the brand profile's `## Learnings` with dated lines (best formats, hooks, times, topics to drop) and the `Schedule` if the heatmap clearly supports a change.
7. Offer to feed the actions into the next `content-calendar`, or to set up the hourly or weekly pulse with `autopilot`.
