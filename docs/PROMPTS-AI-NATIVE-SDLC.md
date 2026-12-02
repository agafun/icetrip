# IceTrip: project summary and prompt pack

[Claude — The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) describes six stages: Intent, Design, Build, Test, Deploy, and Maintain. This pack keeps that sequence while simplifying it for one person working on a private project: brief discovery, specification and plan, implementation, review, and maintenance.

## What the conversations covered

- **Travel guide:** a site about a 12-day trip around Iceland in 2026, in Polish and English. The source material covers the daily itinerary, stays, distances, driving times, attractions, food, budget, packing, and planning around the solar eclipse on August 12.
- **Layout and accessibility:** a responsive site with a header, PL/EN switcher, mobile day navigation, content, footer, contact page, and privacy policy. The initial specification called for WCAG 2.2 AA, visible focus, correct heading hierarchy, sufficient contrast, and keyboard support.
- **Content and media:** day-page templates, photo galleries, Google Maps routes and maps, a trip map/KML, and a logistics table. Later conversations also refined the mobile hero and logo.
- **Brand and metadata:** a logo and favicon in #0284C7, titles, descriptions, canonical URLs, hreflang, Open Graph, and social preview images.
- **Forms and analytics:** a Web3Forms contact form and Vercel Analytics. The Google Funding Choices/CMP conversation ended with troubleshooting, without identifying why the consent message did not appear.
- **SEO and publishing:** sitemap, robots.txt, canonical URLs, and Search Console were reviewed. A trailing-slash mismatch between sitemap URLs and canonical URLs was fixed; some Search Console steps required action by the site owner.
- **AdSense:** conversations covered the “Getting ready” status and a “Low value content” rejection. Recommendations included removing visible ad placeholders and sample publisher IDs, adding author and trip-date information, improving original advice and sources, explaining price methodology, and proofreading English copy. These were recommendations; do not assume they were all implemented or that Google will approve the site.
- **Latest copy changes:** the conversation covered Polish text, currency formatting, titles, and Open Graph. Its full history was unavailable, so this scope comes from the title and summary rather than a review of the complete conversation.

## Project rules to preserve

These rules come from `docs/execution-skill.md`, `docs/editorial-discipline-skill.md`, and the initial prompt:

- Use the existing environment and dependencies. Do not install, update, or reconfigure Node.js, packages, package managers, or system tools.
- Change only what the task requires. Preserve working features, structure, and styling; do not add unrequested features.
- Deliver complete solutions without stubs, visible placeholders, `TODO`s, or omitted sections.
- Travel copy should be concrete, verifiable, concise, and useful on the road. Avoid marketing language, repetition, and decorative labels. Do not guess prices, opening hours, routes, or other facts; mark historical or uncertain information.
- Check current, reliable sources for facts that can change. Distinguish facts verified in code or sources from recommendations and actions the owner still needs to take.
- When debugging, gather the evidence already available, state what is known, and take concrete diagnostic steps. Do not repeatedly ask for the same outputs.
- The final summary should briefly state the result, changed files, and checks actually performed. Do not claim a deployment or check that did not happen.

## Prompt pack

### 1. Intent — define a new task

```text
We are working on IceTrip, a private, bilingual (PL/EN) guide to a 12-day
trip around Iceland. First read the relevant project files and the
applicable rules in `docs/execution-skill.md` and
`docs/editorial-discipline-skill.md`. Determine what problem my request
should solve, who it affects, what visible outcome is expected, and which
constraints and existing features must be preserved.

Inspect the code and project materials before making assumptions. Separate
facts from unknowns, and ask only questions that cannot be resolved from the
repository or a reliable source. Prepare a short statement of intent,
acceptance criteria, and risks. Do not change code at this stage.
```

### 2. Design — specify the change

```text
Based on the accepted intent and existing code, prepare a concise
specification for the IceTrip change. Describe the behavior in Polish and
English, the effect on desktop and mobile (including a 320 px viewport),
keyboard and screen-reader accessibility, SEO/metadata, and effects on
existing routes and components where relevant.

Keep WCAG 2.2 AA as an interface requirement. For travel content, preserve
facts, dates, distances, and sources; do not add unverified information.
Identify conflicts and risks before implementation. Do not introduce
features or changes outside the requested scope.
```

### 3. Build plan — plan before changing files

```text
Plan the accepted specification in the current repository. List the specific
files, order of work, required PL/EN behavior, regression risks, and how the
acceptance criteria can be checked. Account for the current code and already
installed dependencies.

Do not install or update tools, Node.js, or packages. Do not change
unrelated files. Do not begin implementation; show the plan first and
identify decisions that need my approval.
```

### 4. Build — implement the accepted plan

```text
Implement the accepted plan in the IceTrip project. Change only the files
needed for the task, preserve the existing style and working features, and
leave the solution complete. Do not leave stubs, visible placeholders,
`TODO`s, or unfinished sections.

Do not install, update, or reconfigure Node.js, packages, package managers,
or system tools; use the existing environment. If the code reveals a
significant problem that requires changing the plan, explain the change and
update the plan. Do not deploy or publish content.
```

### 5. Travel content — edit copy and routes

```text
Update the specified IceTrip content using the supplied source material.
Prepare matching Polish and English versions while preserving meaning,
dates, stop order, lodging, distances, driving times, and route links. Do
not recalculate or change approved data without a reason and verification.

Write concise, concrete copy for use on a phone while travelling. Remove
repetition and promotional language. Preserve warnings, booking conditions,
and practical advice. Date changeable information or verify it against a
current source. Do not show text such as “AdSense placeholder” or sample
advertising IDs. Do not add facts that are absent from the source material
and reliable references.
```

### 6. Test — review the result

```text
Review the change against the accepted criteria and plan. Inspect the diff,
completeness of the PL/EN versions, and the task-relevant behavior,
accessibility, responsiveness, and metadata. If I asked you to run a test,
build, or browser check, use the existing scripts and environment without
installing dependencies. Otherwise, do not add or run tests.

State exactly what you checked, the result, and what remains unverified. Do
not claim a check succeeded if it could not be completed.
```

### 7. Deploy and maintain — close the loop

```text
Prepare the change for review: compare it with the intent, specification,
and plan; check whether project documentation or instructions need an
update. Give a concise summary, list changed files, report the checks
actually performed, and list any actions that still need to happen in an
external dashboard (for example Vercel, AdSense, or Google Search Console).

Do not deploy, push changes, create a commit, or change external settings
unless I specifically ask you to do so. If the problem is unresolved, record
the known facts, attempts already made, and the next concrete step so the
next conversation does not repeat the diagnosis from scratch.
```

## How to use this pack

For a small fix, prompts 1, 4, and 6 are usually enough; skip the plan when the change is obvious and narrow. For a larger feature, use 1–4, then 6 and 7. Use prompt 5 for guide copy, routes, prices, and localization. Owner approval of the specification or plan is a simple gate before code changes; automated pipelines, subagents, and extensive documentation are not required.
