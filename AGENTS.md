# French TEF Daily Journal - Repository Instructions

## Mandatory last-edited timestamp

- **Every time `index.html` is modified, update the existing `#last-updated` element in the same change.** This applies to every lesson, exercise, new tab, correction, styling change, or other edit, no matter how small.
- Use the actual date AND time of the edit in Pacific time (`America/Los_Angeles`), including the appropriate PST/PDT abbreviation. Do not reuse the previous timestamp, omit the time, or use the date of the lesson in place of the edit time.
- Keep the single `#last-updated` element in the shared header, outside every tab panel, so it stays visible on every tab.
- Keep the display format `Last edited: December 21, 2026 at 8:12 PM PST` (example only; always obtain the current timestamp).
- Before committing or publishing, verify that the displayed timestamp is current and that there is exactly one `#last-updated` element.

## Preserve the journal

- Append new study material; preserve existing lessons, tabs, styling, and prior entries unless the user explicitly requests changes.
- Check this file before making any repository edits.


## Maintain the study hub structure

- The Overview (`#journal`) is a concise visual neighborhood map and navigation hub, not a chronological dump. Keep the familiar fixed landscape inspired by the warmth of Aftab's rainy neighborhood: four buildings for sentence basics, verb tenses, grammar, and vocabulary; a park for speaking and listening; a simple road and cloudy sky. Keep existing topic links directly visible and accessible from the map; new lessons belong inside existing buildings unless a genuinely distinct category is necessary. The map is an original illustration, not the actual location or private photos. Maintain the regular grouped navigation on lesson pages, the accurate topic count, and searchable lesson index as material grows. Do not add dashboard heroes, progress bars, decorative cards, detailed study directions or suggested session schedules to the website. It is reference material, not a coach.
- Put reusable explanations in their existing subject tab first. Create a new tab only for a genuinely distinct, useful learning area; update its navigation group, Overview links, search index and URL routing together. Keep tab labels and counts accurate.
- Put dated practice, class transcripts' useful corrections and session-specific examples directly in the relevant lesson or Speaking Practice as a clearly labeled exercise. Do not create a Study History tab. Preserve original historical context in STUDY_ARCHIVE.md when needed. Keep original exercises and unique learning content; consolidate repeated rules and use cross-links instead of copying whole lessons.
- Keep Opportunities, Needs Reinforcement and Recurring Errors in the separate, muted Assistant notes group at the bottom of navigation, below all learning tabs, in smaller type. They are assistant-maintained bookkeeping, not learning tabs or tasks for Aftab. Link to the corresponding lessons and move reusable examples into subject tabs; do not duplicate the learning material here. Track observed recall separately from coverage; never infer a TEF score or mastery percentage just from the amount of content.
- Preserve existing hash URLs (including deep lesson URLs), existing listening checklists. Check that existing tabs, links, filters, search, and any new route work before publishing. Use ordinary section links rather than expandable reference panels. Preserve answer-reveal controls for genuine exercises. Make the site feel like a polished, inviting personal study book: warm off-white page, clean lesson cards, readable headings, restrained ink-blue accent (not a green theme), clear typography and generous spacing. Use color meaningfully, including grammar distinctions in diagrams and examples. Avoid both dull monochrome and loud dashboard styling.
- Prefer small, clearly named, single-topic tabs (e.g. Questions, Imparfait, Conjugation, Negation) over broad catch-all grammar pages. Group tabs by subject to keep navigation clear. For large conjugation tables, provide a simple tense selector with an all-tenses option. Preserve older deep-link IDs when moving material.
- **Assistant-maintained progress:** Read `STUDY_PROGRESS.md` at the start of each substantive study session and update it after practice with dated observations, mistakes, independent successes, and the next revision priorities. Never ask Aftab to rate topics or maintain progress dropdowns, status forms, checklists, or other bookkeeping on the website. Keep the Overview focused on finding learning material. Use study evidence to plan the next session, not fabricated mastery scores.

## Permanent writing and design preferences

- Never use em dashes in any new or edited website text, notes, repository documentation, or messages to Aftab. Use a hyphen, comma, colon, or separate sentence instead. Before committing, check the edited content for em dashes and their HTML entity equivalents.
- No decorative emojis, loud multicolored callout cards, thick colored borders, gradient heroes, ornamental badges, oversized emphasis, or gratuitous section numbering. Use subtle tinted examples, polished tables, clear heading hierarchy, warm neutral cards, and understated dividers. Use compact structured grids for actual learning content when they help recall, such as French numbers. Preserve useful grammar diagrams, example labels, and genuine exercise answer reveals.
- Use concise descriptive links with the destination as their label (e.g. French numbers (1–100)), not generic action-prefixed labels such as Open French Numbers. Avoid unnecessary links and instruction-like filler.
- Keep assistant notes visually secondary below the learning navigation and below the map and search on the Overview, in reduced type and a neutral color. Exclude bookkeeping from lesson search; maintain it yourself, never require Aftab to update it.
