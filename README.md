# SocialLaunchpad

**by Dharmesh Nilgade**

The all-in-one social media studio for Claude — for founders, startups, creators, agencies, small businesses and nonprofits, in any language (English, Hindi, Hinglish and more). Set up your brand once, then plan, write, design, publish, reply, measure and improve from one place. Nothing ever goes out without your "yes".

## What it does
| Skill | Say | You get |
|---|---|---|
| brand-setup | "set up my brand" | A reusable brand profile (one per brand for agencies) with voice, audience, facts, colours, hashtags, schedule and learnings |
| post | "aaj ka post", "announce this" | Native posts for LinkedIn, Instagram, X, Facebook, Threads, WhatsApp and Telegram, with image and alt text |
| content-calendar | "30 days of content" | An approved calendar, written and scheduled |
| autopilot | "automate my social media" | Weekly planning, daily drafts, comment sweeps, monthly reports and an optional hourly learning pulse, as scheduled tasks that wait for your approval |
| visual-cards | "quote card", "banner" | Branded cards in 7 templates (bold, gradient, split, stat, checklist, quote, photo) in every size, or via your design connector |
| carousel-maker | "carousel banao" | Branded slide PNGs plus a LinkedIn PDF |
| reel-script | "reel script" | Hooks, shot list, on-screen text, caption |
| youtube-studio | "YouTube title" | Titles, thumbnail text, description with chapters, Shorts cut-downs |
| hook-lab | "better hook" | 10 scored hooks and simple A/B tests that feed the learning loop |
| repurpose | "turn this blog into posts" | A week of posts from one long piece |
| trend-research | "what's trending" | Sourced ideas, hashtags and dates to plan around |
| launch-campaign | "we're launching" | Teaser → launch → follow-up campaign and checklist |
| supporter-campaign | "donation campaign" | Honest support page, posts, thank-yous and backer updates |
| ads-copy | "Meta ad likho" | Policy-safe ad variants, creative briefs and a test plan |
| social-selling | "find buyers" | Public-info prospect list, personal notes, follow-ups and a lead tracker, at a human pace |
| community-replies | "reply to comments" | Comments gathered, sorted and answered in drafts; scam warnings |
| analytics-review | "dashboard", "best time to post" | Its own analytics engine: engagement rates, best-time heatmap, format/pillar/platform comparison, weekly trend, spikes and drops, forecast, HTML dashboard, next actions |
| ai-image | "Gemini se image banao" | Brand-matched AI images through your image connector or Gemini/ChatGPT in your browser, with headline overlay |
| post-editor | "caption badlo", "reschedule" | Edits scheduled and live posts (text, image, time, first comment) after your yes, with a change log |
| profile-optimizer | "bio likho" | Bios, headlines, about sections, WhatsApp Business setup |

All skills share **social-core**: brand profiles, honesty and safety rules, platform specs, the learning loop and the publish-only-after-yes flow.

## How it publishes, reads comments and reads analytics
It uses the first route you have:
1. **A connector** you added (a social scheduler or analytics tool).
2. **Your browser** (Claude in Chrome or Claude's built-in browser), on sites where you are already signed in: it fills in the post, comment or report page and stops before the final button until you say yes. It never types passwords, solves CAPTCHAs, changes settings or does bulk actions.
3. **Manual:** copy-ready text, images and one-tap WhatsApp share links.

## What this plugin runs, sends and fetches
- **No server of its own, no tracking, no data sent to the author.**
- **Image cards:** the visual-cards skill carries Pillow drawing code as text instructions; Claude writes it to a file in your working folder and runs it on your machine. It makes no network calls.
- **Analytics engine:** the analytics-review skill carries Python (standard library only) as text; Claude writes it to your working folder and runs it there to build `metrics.json` and `dashboard.html`. No network calls.
- **AI images:** the ai-image skill sends your image prompt (never other data) to an image-generation connector you added, or to Gemini (gemini.google.com) or ChatGPT (chatgpt.com) in your own signed-in browser, and downloads the result to your working folder. Those services' own terms and privacy policies apply.
- **Web search:** trend-research, youtube-studio, ads-copy, supporter-campaign and content-calendar may search the web for current trends, holidays, platform rules and availability, and cite sources.
- **Your connectors and browser:** posts, replies and messages go only to the platforms and accounts you choose, after your yes. Analytics and comments are read only from your own accounts.
- **Scheduled tasks:** autopilot creates scheduled tasks in your Claude account only when you ask; publishing runs wait for your approval, and the optional hourly pulse only reads numbers and updates learnings.
- **Files:** brand profiles are saved as `brand-profile.md` or `brand-profiles/<brand>.md` in your working folder; `posts.csv`, `metrics.json`, `dashboard.html` and `post-changes.md` are kept in your working folder; lead trackers and calendars only if you ask.

## Setup
1. Install the plugin. 2. Say "set up my brand". 3. Optional: connect a social scheduler and an analytics or design tool (see CONNECTORS.md), or use your browser.

## Install
- Claude directory: search "SocialLaunchpad".
- Claude Code: `/plugin marketplace add dharmesh0909-art/sociallaunchpad` then `/plugin install sociallaunchpad-by-dharmesh-nilgade`

## Author
Dharmesh Nilgade

## License
MIT © 2026 Dharmesh Nilgade
