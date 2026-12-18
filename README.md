# Dharmendra Kumar • Portfolio handoff

18 December 2026

## Current state

This is a static, single-page portfolio built with plain HTML, CSS, JavaScript and inline SVG. It needs no install, backend, API key or build step. Everything below is built and tested in a browser. **Nothing has been published yet.**

- **Hero.** Name, role, a 12+ years summary, the portrait, an animated layer stack and the agent window. The agent window sits top right on desktop and below the buttons on phones.
- **Agent window.** It plays a simulated agent run over the selected work. Visitors can type a question in the box at the bottom. Pressing Enter stops the simulation and shows an answer drawn from the portfolio's own content. Reloading the page starts the simulation again.
- **Selected work.** Ten expandable cards. AI visibility comes first and spans the full width. The rest are:
  - Image Protection
  - AI photo scanning
  - Event-driven architecture
  - Profile Protection
  - Data synchronization
  - Credit-based billing
  - Bulk location updates
  - End-to-end testing
  - Releases & CI/CD
- **Current exploration.** The Agentic AI card covers agentic workflows, reusable skills for repetitive work, and vibe coding with guardrails.
- **Other sections.** Experience (seven roles), skills, education and contact.

## Files

| Path | What it is |
| --- | --- |
| dist/index.html | Source of truth: all markup, CSS and both scripts |
| dist/photo.jpg | Portrait used by the page |
| Dharmendra_Kumar_Portfolio.html | Offline copy with the photo embedded. `node export.cjs` writes it, so never edit it by hand |
| export.cjs | Writes the offline copy |
| check.cjs | Automated checks, run against the offline copy |
| originals/ | The full vector portrait and the first stack artwork. Keep private |
| Dharmendra_Kumar_Resume_Selection.md | Résumé notes. Contains a phone number, so keep private |
| .claude/launch.json | Lets the Claude desktop app start the local server (config name "portfolio") |
| Archive.zip | An earlier zip of this folder. It has the old README and includes the private files above, so don't share it as is |

## Preview and run

For an offline preview, open Dharmendra_Kumar_Portfolio.html in a browser.

For development, run this from the project folder and visit http://127.0.0.1:8080/:

    python3 -m http.server 8080 --bind 127.0.0.1 --directory dist

To test the reload behaviour, use the local server. A file:// page opened again at the same address may be reused rather than loaded fresh.

## Edit the site

Edit dist/index.html, then run:

    node export.cjs
    node check.cjs

**First `<script>`: motion button and employment history**

- This script holds the motion button and the `roles` array (employment history).
- check.cjs runs only this script, against a mocked `document`.

**Second `<script>`: agent window**

- `work`: `[title, note]` pairs for the simulation. Each title must match the `<h3>` of a Selected work card exactly, because clicking a line opens that card.
- `kb`: the question-and-answer rows. Each row holds, in order:
  1. strong keywords (2 points);
  2. weak keywords (1 point);
  3. phrases separated by `|` (3 points);
  4. the answer;
  5. the source label;
  6. what the "Open …" link scrolls to, either a `#id` or a card title;
  7. a minimum score (default 2).
- **How matching works.** The row with the highest score wins. If no row reaches its minimum score, the visitor gets the "not on this portfolio" reply with suggestion chips.
- **No AI.** There is no AI model, API key or network call.
- **Keeping answers current.** When page content changes, update the `kb` answers so they never contradict the page.

**What check.cjs also asserts**

- seven job `<details>` elements;
- three `class="plate` elements;
- the embedded photo;
- a matching `id="x"` for every `href="#x"`.

Because of the last check, never write a literal `href="#` inside the second script.

**Portrait.** Replace dist/photo.jpg with a square image. The `.portrait` rules control the mask and opacity: 13.5% on desktop and 12% on mobile.

**Motion.** The motion button pauses both the layer stack and the agent simulation, and the simulation also pauses while it is off screen. With reduced motion turned on, visitors see everything at once.

**Contact.** The contact link opens the visitor's email app.

## Content decisions

- **Years.** The site says 12+ years, though the résumé says 14. Keep 12+ unless Dharmendra changes it.
- **Internal details.** Internal product code names, table names, ticket IDs and internal links stay off the site. Projects are described by what they do.
- **AI visibility.** Dharmendra built the dashboard and moved it onto the shared microservice. Other engineers built the service itself, so keep that wording.
- **Agent answers.** They are written in the third person and only restate what the page says.
- **Illustrative examples.** The Agentic AI card's examples and the RAG workflow are illustrative.

## Verified

- `node check.cjs` passes.
- In Chromium (the Claude desktop app's browser), the following were checked:
  - the agent window layout at 1440, 1024, 760 and 375 px wide;
  - the simulation's pause button, its pause when off screen, and its card links;
  - 40 visitor questions, including off-topic and Hinglish ones;
  - pressing Enter stops the simulation;
  - a real reload on the local server starts the simulation again;
  - the question box uses a 16px font on phones.
- Not yet checked: Safari, Firefox, real phones and screen readers.

## Deploy (not done)

Publish only the two files in dist/: index.html and photo.jpg.

**GitHub Pages**

1. Create a **public** repository. Free accounts need a public repository for Pages.
   - Name it `<username>.github.io` to serve the site at `https://<username>.github.io/`.
   - Any other name serves it at `https://<username>.github.io/<name>/`.
2. Upload index.html and photo.jpg to the repository root.
3. Under **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. The site goes live within a minute or two.

Do not upload the résumé notes, originals/, README.md, .claude/, Archive.zip or the offline copy.

**Earlier attempt.** A private ChatGPT Sites project exists with the slug dharmendra-kumar-dev. Its source push failed because the workspace could not resolve git.chatgpt-team.site, and no live URL was confirmed.

## Before publishing (owner to confirm)

- The email address (dy0572@gmail.com) and the portrait are fine to show publicly.
- SingleInterface is comfortable with the Selected work details: the Google Business Profile photo review, the EventBridge and SQS design, and credit billing.
- The overlapping Tangence and Olive e-Business dates on the résumé are correct.

## Possible next steps

- **Real AI answers.** This needs a small server function, for example on Vercel or Cloudflare, that keeps the API key secret and limits requests. GitHub Pages cannot run server code. Keep the local `kb` as the fallback.
- **Custom domain** on GitHub Pages.
