# French TEF Daily Journal - Repository Instructions

## Mandatory last-edited timestamp

- **Every time `index.html` is modified, update the existing `#last-updated` element in the same change.** This applies to every lesson, exercise, new tab, correction, styling change, or other edit, no matter how small.
- Use the actual date AND time of the edit in Pacific time (`America/Los_Angeles`), including the appropriate PST/PDT abbreviation. Do not reuse the previous timestamp, omit the time, or use the date of the lesson in place of the edit time.
- Keep the single `#last-updated` element in the shared header, outside every tab panel, so it stays visible on every tab.
- Keep the display format `Last edited: December 21, 2026 at 8:12 PM PST` (example only; always obtain the current timestamp).
- Before committing or publishing, verify that the displayed timestamp is current and that there is exactly one `#last-updated` element.

## Private working preview and batched publishing

- Use the existing private working journal Page at `https://chatgpt.com/space/page_2f8da358bbac81918f0d14f4c5061b9a` to stage the full original `index.html` during French study sessions. Preserve all existing tabs, scripts and links. A staging notes file is not the working HTML.
- For substantive HTML changes, update the same visualization embed on the Page so the learner can keep it open and refresh the full journal anytime. Use the currently staged preview HTML as the baseline, read it back and verify. Do not push to GitHub during ordinary practice unless requested.
- Record responses, corrections, next retrieval dates and unfinished lesson topics in `STUDY_PROGRESS.md`, not as chronological entries in the HTML reference.
- When the learner asks to publish or ends the session, compare staged HTML with the current GitHub source, resolve unexpected concurrent changes, and commit the HTML and progress together. Aim for one consolidated commit and deployment. Validate all tabs, scripts, IDs and the actual Pacific `#last-updated` timestamp.
- After publishing, sync the preview to the final committed HTML so the next study session begins from the same version. GitHub is the durable public source of truth; the private preview is the live working reference.

## Preserve the journal

- Append new study material; preserve existing lessons, tabs, styling, and prior entries unless the user explicitly requests changes.
- Check this file before making any repository edits.


## Maintain the study hub structure

- The Overview (`#journal`) is a concise roadmap and navigation hub, not a chronological dump. Keep the grouped navigation, searchable lesson index current as material grows. Do not add dashboard heroes, progress bars, decorative cards, detailed study directions or suggested session schedules to the website. It is reference material, not a coach.
- Put reusable explanations in their existing subject tab first. Create a new tab only for a genuinely distinct, useful learning area; update its navigation group, Overview links, search index and URL routing together. Keep tab labels and counts accurate.
- Put dated practice, class transcripts' useful corrections and session-specific examples directly in the relevant subject lesson as a concise example or clearly labeled exercise. Do not recreate a standalone Speaking Practice tab. Keep full historical transcripts and long corrected monologues in STUDY_ARCHIVE.md; use only their reusable learning points in existing topic tabs or genuinely distinct new topics. Do not create a Study History tab. Preserve original historical context in STUDY_ARCHIVE.md when needed. Keep original exercises and unique learning content; consolidate repeated rules and name related topics in plain text instead of copying whole lessons.
- Keep Opportunities, Needs Reinforcement and Recurring Errors in the separate, muted Assistant notes group at the bottom of navigation, below all learning tabs, in smaller type. They are assistant-maintained bookkeeping, not learning tabs or tasks for Aftab. Name the corresponding lessons in plain text and move reusable examples into subject tabs; do not duplicate the learning material here. Track observed recall separately from coverage; never infer a TEF score or mastery percentage just from the amount of content.
- Preserve existing hash URLs (including deep lesson URLs), existing listening checklists. Check that existing tabs, links, filters, search, and any new route work before publishing. Do not display in-page links, section jump menus, tables of contents, or link strips within any tab. Show the lesson directly; use plain text for necessary cross-topic references. Keep the main tab navigation, Overview search results and existing deep hash URL routing functional. Use normal lesson sections rather than expandable reference panels. Preserve answer-reveal controls for genuine exercises. Make the site feel like a polished, inviting personal study book: warm cafe-like paper and wood-toned neutrals, clean lesson cards, readable headings, restrained ink-blue accent (not a green theme), clear typography and generous spacing. Use color meaningfully, including grammar distinctions in diagrams and examples. Avoid both dull monochrome and loud dashboard styling.
- Prefer small, clearly named, single-topic tabs (e.g. Questions, Imparfait, Conjugation, Negation) over broad catch-all grammar pages. Group tabs by subject to keep navigation clear. For large conjugation tables, provide a simple tense selector with an all-tenses option. Preserve older deep-link IDs when moving material.
- **Assistant-maintained progress:** Read `STUDY_PROGRESS.md` at the start of each substantive study session and update it after practice with dated observations, mistakes, independent successes, and the next revision priorities. Never ask Aftab to rate topics or maintain progress dropdowns, status forms, checklists, or other bookkeeping on the website. Keep the Overview focused on finding learning material. Use study evidence to plan the next session, not fabricated mastery scores.

## Permanent writing and design preferences

- Never use em dashes in any new or edited website text, notes, repository documentation, or messages to Aftab. Use a hyphen, comma, colon, or separate sentence instead. Before committing, check the edited content for em dashes and their HTML entity equivalents.
- No decorative emojis, loud multicolored callout cards, thick colored borders, gradient heroes, ornamental badges, oversized emphasis, or gratuitous section numbering. Use subtle tinted examples, polished tables, clear heading hierarchy, warm neutral cards, and understated dividers. Use compact structured grids for actual learning content when they help recall, such as French numbers. Preserve useful grammar diagrams, example labels, and genuine exercise answer reveals.
- Keep all topic tabs free of in-page links and jump menus. Keep search result links concise and descriptive; avoid instruction-like filler.
- Keep assistant notes visually secondary below the learning navigation, in reduced type and a neutral color. Exclude bookkeeping from lesson search; maintain it yourself, never require Aftab to update it.

## Lesson quality

- Use the Passé Composé lesson as the reference for visual grammar: break sentences into labeled components, put related forms side by side, and use a timeline where the time relationship matters. Prefer one concise, well-structured explanation over a series of dated text blocks. Do not use visuals merely as decoration.
- On revision, move material to its actual topic instead of repeating it across tabs. In particular, keep auxiliary choice and reflexive passé composé agreement in Passé Composé, duration expressions in Time & Duration, and Imparfait focused on its formation and use. Keep unique examples and old deep links, and use English translations when the learner benefits from them.

- Keep Connecteurs and Avoir expressions as dedicated reference tabs. Keep possessive adjectives and related pronoun distinctions in Les Pronoms, not a separate Possessives tab. Use Technicalities for the grammar glossary.

## Permanent session handoff and retention-first workflow

- **Every new chat or resumed study session must begin by reading `SESSION_HANDOFF.md` and the latest `STUDY_PROGRESS.md`, alongside this file.** The handoff defines how to teach, rotate existing reference tabs, preserve the journal, and measure progress toward dated milestones. `HOLIDAY_STUDY_PLAN_2026.md` is a dated source plan, not proof that its lessons were completed.
- **Optimize for retention, not accumulating content.** The journal is a compact, polished personal study reference that can be reread frequently. Do not turn it into a never-ending log of study sessions or transcriptions, and do not add repetitive sections, examples or near-identical rules. Improve the existing explanation in place, retain unique learning points and stable IDs, and put history only in assistant-maintained markdown files. Choose new tabs only for substantial distinct learning areas.
- **Every substantive session should contain spaced retrieval from existing tabs**, typically 2-4 short cold prompts spanning 2-3 topics before new material. Add occasional surprise cross-topic checks while teaching. Mix speaking, translation and ChatGPT Voice listening. Daily automaticity for weekdays and numbers 21-40 stays brief. At least a full day must pass before labeling a repeat attempt a spaced revision.
- **Keep a rolling 3-4 week active-recall rotation across all existing reference areas.** High-error topics recur sooner; stable topics recur less often. Track the last real independent attempt, hint dependence, cross-context production, and next due date in `STUDY_PROGRESS.md`, not in the website. Never confuse reading a lesson with retained knowledge.
- **Make the finish line tangible:** The initial A2.2 consolidation checkpoint is January 2, 2027; target delayed follow-ups January 16, a first full rolling retrieval pass by January 31, and a further integration check by February 28. Dates are adjustable checkpoints, not guaranteed mastery or TEF outcomes. Record which areas were actually tested; postpone unfinished work instead of checking it off by date.
- **Do not make Aftab manage the schedule.** The assistant selects the next due items from `STUDY_PROGRESS.md`, asks questions one at a time, updates the backlog and milestones after actual practice, and keeps the journal's tabs clean. Edit the website only for an enduring improvement, not merely because a practice session happened. When editing it, comply with the mandatory timestamp rule.
