# JCS Agency website: rules for AI agents

Static site, no build step. Pushing to `main` publishes it through GitHub Pages in a few minutes.
The owner is not a developer: explain in simple words.

## Files
- `index.html`: Portuguese page
- `en/index.html`: English page
- `assets/`: styles and images

## You may edit
Visible text: headings, paragraphs, button labels. Also the page `<title>` and description when the text they repeat changes.

## Do not change unless the owner asks for exactly that
- Forms: any `iframe class="zf"`, `ZF:` comments and the script at the bottom of the page. Form fields live in Zoho Forms, not here.
- Tracking: Meta Pixel, PageSense and rlets scripts in `<head>`, and `onclick="...fbq..."`.
- The SMS notice `<p class="consent">`. It is a legal text: suggest checking with the Zoho team first.
- Phone, WhatsApp, privacy and canonical links, and section `id`s.
- File names, folders, `.nojekyll` and `CNAME` (if present).

## How to work
1. Make the smallest edit. Do not redesign, reformat or add libraries.
2. The two pages are separate. If the request names one language, edit only that page, then ask about the other.
3. Show the old and new text and wait for a clear "yes" before anything reaches `main`. If you work in a pull request, the owner's merge is the "yes".
4. To undo, use `git revert`. Never force-push.
5. This repository is public. Never add passwords, keys or customer data.
