# SocialLaunchpad

**by Dharmesh Nilgade**

An all-in-one social media studio for founders, startups, creators, small businesses and nonprofits — in any language.

## What it does
| Skill | What you say | What you get |
|---|---|---|
| brand-setup | "set up my brand" | A reusable brand profile: voice, audience, facts, colours, hashtags, schedule |
| post | "aaj ka post", "announce this" | Native posts for LinkedIn, Instagram, X, Facebook, Threads, WhatsApp, Telegram + image |
| content-calendar | "weekly plan", "30 days of content" | Approved calendar, written and scheduled |
| carousel-maker | "carousel banao" | Branded slide PNGs + LinkedIn PDF |
| visual-cards | "quote card", "story image" | Branded image cards in every size |
| reel-script | "reel script" | Hooks, shot list, on-screen text, caption |
| repurpose | "is blog se posts banao" | A week of posts from one long piece |
| trend-research | "trending kya hai" | Sourced ideas, hashtags and dates |
| launch-campaign | "we're launching" | Full teaser → launch → follow-up campaign |
| supporter-campaign | "donation campaign" | Honest support page, posts, thank-yous, donor updates |
| community-replies | paste comments | Sorted reply drafts, scam warnings, saved replies |
| analytics-review | "monthly report" | Numbers computed, wins, problems, next actions |
| profile-optimizer | "bio likho" | Bios, headlines, about sections, WhatsApp Business setup |

All skills share **social-core**: brand profile, honesty and safety rules, platform specs and the publish-only-after-yes flow.

## Setup
1. Install the plugin. 2. Say "set up my brand". 3. Optional: connect a social scheduler (e.g. Posty) and an analytics tool — see CONNECTORS.md.

Nothing is ever published, scheduled, deleted or sent without your explicit "yes".

## What this plugin runs, sends and fetches
- **No server of its own, no tracking.** The plugin is instructions (skills) plus one local Python script.
- **Image cards:** the visual-cards skill carries Pillow drawing code as text instructions. Claude writes it to a file in your working folder and runs it on your machine to draw PNG cards, carousels and a PDF. It makes no network calls.
- **Web search:** the trend-research, supporter-campaign and content-calendar skills may ask Claude to search the web for current trends, holidays and platform availability, and cite the sources.
- **Your connected tools:** if you connect a social scheduler or analytics tool, Claude uses that tool to preview, schedule or publish posts and to read your stats, and only after you say yes. The plugin does not send your data anywhere else.
- **Files:** the brand-setup skill saves a `brand-profile.md` file in your working folder so other skills can reuse it.

## Install
- Claude directory: search "SocialLaunchpad" (after it is listed).
- Claude Code: `/plugin marketplace add dharmesh0909-art/sociallaunchpad` then `/plugin install sociallaunchpad-by-dharmesh-nilgade`

## Author
Dharmesh Nilgade

## License
MIT © 2026 Dharmesh Nilgade
