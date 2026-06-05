---
name: build-historical-timeline-report
description: >-
  Create sourced biographical timeline reports for historical figures as polished local HTML artifacts. Use when the user asks for a person's life, biography, chronology, 生平, 年谱, 大事记, timeline, historical report, or an interactive HTML report with ages, context, places, maps, citations, and visual QA.
---

# Build Historical Timeline Report

## Goal

Build a reusable, source-backed HTML report that helps a reader understand a historical figure's life through time, age, context, events, places, and uncertainty. Prefer a usable artifact over an inline essay when the user asks for a report, timeline, HTML, map, or clear presentation.

## Workflow

1. Define scope.
   - Identify the person, language, expected depth, output format, and whether the user wants an artifact.
   - If the person has multiple names, eras, calendars, or disputed identity, state the working identity early.
   - Use exact dates when possible. Explain age calculation when birth month/day or calendar conversion matters.

2. Gather and rank sources.
   - Browse for current source pages unless the user provides sufficient materials.
   - Prefer primary texts, official museum/archive/encyclopedia entries, university pages, reputable reference works, and clearly attributed scholarly material.
   - For premodern figures, expect uncertainty. Separate firmly attested facts from later anecdotes, legends, and interpretive claims.
   - Save source URLs and short notes on what each source supports.

3. Extract a chronological dataset.
   - Build event rows with at least: year or date, age, location, phase, event title, concise explanation, context, and source IDs.
   - Include background events when they explain the person's choices, such as dynasty change, court faction, war, exile, reform, religious movement, patronage, or intellectual context.
   - Do not list every minor office or publication unless the report is explicitly a full scholarly chronology.

4. Map places.
   - Create a place table with historical name, modern equivalent, approximate coordinates or map position, years, and why the place matters.
   - For place-name ambiguity, explain the assumption in a note.
   - Prefer a real historical SVG map when available, especially from Wikimedia Commons or another source with clear licensing. If no suitable historical map exists, use a modern base map or a carefully labeled schematic.
   - Cite map authors, source page, license, and any modifications. Download local map assets when the final artifact should work offline.

5. Build the HTML report.
   - Use a first-screen report, not a landing page.
   - Include: title/summary, key facts, historical background, geographic section, timeline, reading guide, and source list.
   - Keep the visual style calm and knowledge-focused. Make dense information scannable with restrained cards, tables, timelines, and clear hierarchy.
   - Label generated or illustrative imagery as illustration, not portrait evidence.

6. Add interactivity when useful.
   - Timeline phase filters should hide/show events without losing context.
   - Map markers and timeline place buttons should be bidirectional: clicking either highlights the matching location and events.
   - Add map zoom controls for HTML reports with maps: zoom in, zoom out, reset, slider, wheel zoom, and drag pan when zoomed.
   - If the map uses an SVG `viewBox`, implement zoom by changing the `viewBox` so base map, route, and markers stay aligned.
   - When a timeline place is clicked while zoomed, keep zoom level but center the map on that place.

7. Verify before delivery.
   - Run static checks such as HTML parser and JavaScript syntax checks.
   - Start a local HTTP server if browser security prevents direct file testing.
   - Use Browser or Playwright for visual QA after frontend changes: verify the map loads, markers render, timeline clicks highlight map points, map clicks highlight events, zoom/reset/pan work, and mobile layout has no horizontal overflow.
   - Stop any local server before final response.

## HTML Artifact Requirements

- Keep assets next to the report, usually under `reports/assets/`.
- Use accessible controls: `button`, `input[type=range]`, `aria-label`, `aria-pressed`, and `aria-live` where appropriate.
- Avoid hiding key explanations inside tooltips only.
- Ensure mobile text and controls do not overflow their containers.
- Put map assumptions near the map, not only in a source appendix.
- Include a source list with IDs, links, and what each source was used to verify.

## Timeline Quality Rules

- Make ages explicit and understandable. For approximate ages, write `约 N 岁` or the equivalent in the report language.
- Divide life into meaningful phases rather than arbitrary equal chunks.
- Explain why events matter, not only what happened.
- Include political, social, intellectual, religious, or geographic background when it changes interpretation.
- Mark disputed, legendary, or approximate items clearly.
- Do not invent dates, offices, works, locations, or causal claims. If source evidence is thin, say so.

## Map Quality Rules

- Prefer historical map assets over hand-drawn shapes when the user cares about geography.
- If using Wikimedia Commons or similar, keep the source page URL and license in the report.
- Put points in the map's actual coordinate system when using a fixed SVG base map. Use known map labels as anchors when exact geospatial projection is unknown.
- Do not present approximate overlays as official historical borders.
- For routes, state whether lines show narrative sequence rather than actual travel.
- Provide fallback text if a place cannot be confidently located.

## Delivery

When finished, give the absolute path to the report and a concise verification summary. Mention any unresolved uncertainty, skipped checks, or source limitations.
