# Praxis 5086 Study Buddy

Free, static, single-folder website for preparing for the Praxis Social Studies: Content and Interpretation (5086) exam.

100% client-side (Tailwind CDN + vanilla JS + localStorage). Works offline after first load (videos need internet). Designed for GitHub Pages or local use. No build step.

## Quick Start
- Double-click `index.html` (or `open index.html` / right-click → Open With browser).
- Or run a simple local server: `python3 -m http.server` or `npx serve .`
- All navigation is via the hub or direct links between pages.
- Hard refresh (⌘⇧R / Ctrl+Shift+R) after updates to see latest.

## Site Structure
- **index.html** — Hub with overview, quick tips, and cards linking to every dedicated module + the full practice test.
- Dedicated pages (one per content area for focus):
  - us-history.html (15%)
  - world-history.html (15%)
  - government.html (15%)
  - economics.html (11%)
  - geography.html (11%)
  - behavioral.html (8%)
  - interpretation.html (25% — sample constructed-response questions + full model answers with cross-disciplinary links)
  - full-practice.html — Large mixed ~80-question selected-response practice test (timer, shuffle, instant or end scoring, full review with explanations)
- Each content page includes:
  - High-yield summary (brief bullets + deep expandable "Additional details")
  - 6+ mnemonics & study hints (pastel cards)
  - Video Vault (short, recommended public YouTube embeds — click thumbnail to play inline)
  - 12+ interactive flip flashcards
  - 15-question mini quiz with instant feedback + explanations on every selection
  - "Key Facts Mastered" checkboxes (persist in localStorage)
  - (History + Gov pages) Drag-and-drop timeline challenges for chronological/continuity-change practice
- Global features: Dark mode, responsive, keyboard-friendly, confetti on perfect quiz scores.

## Coverage Rule (Important)
Every question that appears in any module quiz or the full practice test is explicitly covered with facts, context, and explanations in the **High-Yield Summary** and "Additional details" sections of the relevant page(s). 

All questions in the quizzes and full practice test are supported with explanations in the high-yield summaries on the relevant pages.

## Content Sources & Alignment
- Official ETS Praxis 5086 test companion / content outline (6 content categories + Interpretation/constructed response).
- High-yield prioritization and audio-visual tactics drawn from detailed research briefs (e.g. Ricky's) + widely recommended free resources (Crash Course US/World/Gov/Psych, Khan Academy econ/geo videos, teacher communities).
- Topics emphasize cause-effect, timelines/continuity & change, key cases/documents, mnemonics, cross-disciplinary connections (especially rewarded on the 25% CR section), and source analysis skills (sourcing, contextualization, corroboration, TEA structure).

Approximate weights shown on the hub and page headers reflect the exam distribution.

## Progress & Data
- All interactive state (checkboxes, quiz attempts for scoring) is saved per-browser in localStorage under keys like `praxisCheckboxes-xxx`.
- Clear via DevTools → Application → Storage → Clear site data if desired (per-user, not shared).
- No server, no tracking, no accounts.

## Customization / Maintenance
- All content is plain HTML + embedded JS objects (easy to edit in any text editor).
- To add a question: update the quizData array + make sure the concept/facts are described in the high-yield summary on that page.
- To add a timeline event: edit the timelineData array for that section.
- To expand the full practice pool: add more objects to fullTestQuestions in full-practice.html (they are shuffled and sampled).
- Each topic is on its own dedicated page for easier focus and navigation.
- Images in /images/ are used for the friendly cartoon section avatars (replace or regenerate as desired).

## Deploy to GitHub Pages (free hosting)
1. Create a new repo (or use an existing one) and push these files to the root of `main`.
2. Repo → Settings → Pages → Source: "Deploy from a branch" → Branch: `main` / (root) → Save.
3. Wait ~1 minute. Your site will be live at `https://<yourname>.github.io/<reponame>/`.
4. (Optional) Add a simple `.nojekyll` file if you see 404s on assets, or a README for visitors.

## Local Testing Tips (for you)
- Open in multiple browsers (Safari, Chrome, Firefox) + mobile simulation (DevTools responsive).
- Test: quizzes (instant feedback + explanations, reset), flashcards (tap/click flip), timelines (drag reordering, shuffle, check, show correct — only on US/World/Gov), full test (start, answer or skip, timer, early end, scoring + review list).
- Check that every practice question's core concept appears in at least one high-yield "Additional details" block on the matching module.
- Dark mode, search (on hub), mobile nav drawer, video playback.
- Hard refresh after any edit.

## Credits & License
- Content synthesized from the official ETS 5086 outline + high-yield lists, Crash Course, Khan Academy, and educator-shared briefs.
- Design prioritizes audio-visual learners: bite-size + expandable, mnemonics, short videos, active recall (flashcards/quizzes/timelines), and cross-subject essay practice.
- Free for personal exam prep use. Not affiliated with ETS.

Enjoy the prep — you've got this! If something feels uncovered or a question slips through on test day that wasn't in the study content, note it and it can be added.

(Last major updates: added Government timeline challenge, expanded practice test, and refined content focus.)
