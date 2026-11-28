# Connectors

## How tool references work
Plugin files use `~~category` as a placeholder for whatever tool you connect in that category. Every skill works without them: it falls back to your browser (where you are signed in) and then to copy-ready output. Connectors make publishing, scheduling and reporting faster. Nothing is published or sent without your approval.

## Connectors for this plugin

| Category | Placeholder | Options |
|---|---|---|
| Social scheduler / publisher | `~~social scheduler` | Posty, Ayrshare, Typefully (no Instagram), So-me Studio, Zapier |
| Social analytics | `~~analytics` | Windsor.ai, Supermetrics, platform CSV exports |
| Design / images | design or image-generation connector | Any connected design or image-generation tool; otherwise Gemini or ChatGPT in your browser, or the built-in card renderer |
| Browser | — | Claude in Chrome or Claude's built-in browser |

WhatsApp: no scheduler publishes to it; the plugin gives WhatsApp texts with a one-tap wa.me share link, or opens WhatsApp Web in your browser for you to send.
