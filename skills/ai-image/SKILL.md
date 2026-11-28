---
name: ai-image
description: Creates AI-generated images for posts — illustrations, backgrounds, product scenes, concept art, thumbnails — through an image-generation connector or through Gemini or ChatGPT in the user's own browser, with brand-matched prompts. Use when the user says "AI image", "Gemini se image", "ChatGPT se image banao", "generate an image", "illustration", "background image".
---

# AI images

1. Load `social-core` for brand colours, style and the platform size.
2. Write the prompt: subject, scene, style (e.g. flat illustration, editorial photo, 3D render), brand colours as hex, mood, composition with empty space for text if a headline will go on top, aspect ratio (4:5 feed, 9:16 story/reel, 16:9 thumbnail/landscape), and "no text, no logos, no watermarks". Show the prompt and get a quick OK.
3. Generate, first route available:
   - **An image-generation connector** the user has connected: call it with the prompt and size.
   - **Gemini or ChatGPT in the user's browser** (gemini.google.com or chatgpt.com, where the user is already signed in — follow `social-core` → `references/browser-actions.md`): open a new chat, paste the prompt, wait for the result, download the chosen image, and bring it into the working folder. If the user is not signed in or the account cannot make images, say so and stop there.
   - **Neither:** give the user the finished prompt to paste into Gemini or ChatGPT themselves, and offer `visual-cards` meanwhile.
4. Look at the result. Reject and regenerate if it has garbled text, extra fingers or odd artefacts, a look-alike of a real person, brand or logo, or anything off-brand.
5. Add the headline or brand mark on top with the `photo` template in `visual-cards` (keeps text crisp), then hand off to `post`.
6. Never create images of real, identifiable people, copyrighted characters or trademarks; fake screenshots, receipts or endorsements; or misleading "real" photos of events or products. Label AI images where a platform requires it (Instagram and others ask for an AI label on realistic images).
7. Follow each image tool's own terms; the images belong to the user's account there.
