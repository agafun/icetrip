# IceTrip — Iceland trip guide

IceTrip is a bilingual travel guide and trip report for a 12-day family itinerary around Iceland, planned for **26 July–6 August 2026**. It brings the route, accommodation plan, practical travel notes, budget, packing checklist, and day-by-day stories together in one responsive website.

The site is published at [icetrip.eu](https://icetrip.eu/). It is available in Polish and English.

## What the site includes

- **Polish and English pages** under /pl/ and /en/, with a language switcher that remembers the reader’s choice.
- **Trip overview** with the route, daily distances and driving times, accommodation and budget information, packing checklist, and travel resources.
- **A page for each day** with itinerary details, route links and maps, practical notes, food suggestions, and trip photos.
- **Photo galleries** with full-size image viewing and captions.
- **About, contact, and privacy policy pages** in both languages.
- **Search and sharing metadata**, including canonical URLs, language alternates, Open Graph tags, and a generated XML sitemap.
- **Vercel Analytics** for site usage measurement.

The project also includes a KML itinerary in the project root, original trip photographs, and generated image thumbnails.

## Technology

- Astro 4
- Tailwind CSS 3
- TypeScript for photo metadata and route utilities
- Vercel Analytics for Astro

## Local development

The project uses the existing Node.js and npm environment, with dependencies recorded in package-lock.json. The required Node.js versions are listed in package.json.

Start the local development server:

    npm run dev

Create a production build:

    npm run build

Preview a production build locally:

    npm run preview

Generate or refresh photo thumbnails:

    npm run images:thumbnails

Astro serves the site at http://localhost:4321 during local development.

## Documentation

An AI-assisted development process is documented in the [prompt pack](docs/PROMPTS-AI-NATIVE-SDLC.md).

## Agent skills

IceTrip includes two project-specific agent skills: [Execution Skill](docs/execution-skill.md) and [Editorial Discipline](docs/editorial-discipline-skill.md). They turn the project's working conventions into instructions an AI coding agent can apply across tasks.

### Execution Skill

Apply this skill when generating or changing code, components, or fixing bugs. It keeps work scoped to the request and protects the existing setup:

- Use the current Node.js, packages, and system tools; do not install, update, or reconfigure them.
- Preserve existing behavior and styling. Avoid unrelated refactors and unrequested features.
- Complete the requested implementation without stubs, unfinished sections, or TODO placeholders.
- Keep the final report concise and state which files changed.

### Editorial Discipline

Apply this skill when writing or editing trip content and interface copy. IceTrip is meant to be useful while travelling, so the copy prioritizes facts and quick scanning:

- Use concrete, actionable details. Verify variable information such as prices, schedules, and travel conditions; do not guess.
- Remove marketing language, repeated information, decorative labels, and filler.
- Prefer short sentences, clear headings, and scannable lists for mobile reading.
- Keep labels and badges only when they help the reader decide or take action.

### Using the skills together

For code changes that affect wording or localized content, apply both skills: keep the implementation narrow and complete, and make the Polish and English copy factual, concise, and consistent. Read the relevant skill before starting a task, and report checks only when they were actually performed.
