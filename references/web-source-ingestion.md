# Web Source Ingestion

Read this reference only when the user wants a deck built from one or more URLs.

Use it for:
- dbt Labs public documentation pages
- dbt Labs official blog posts
- A mixed set of dbt Labs docs + blog URLs on the same topic

Keep the output workshop-focused. The goal is not to mirror the website. The goal is to turn the
useful technical substance into a presentation that teaches clearly.

## Presentation Voice

Treat the page as source material, not as the topic of the presentation.

- Present the ideas as direct teaching content, not commentary about what a blog post or doc page says
- Avoid slide copy such as "the article says", "this post shows", or "the documentation explains"
  unless the user specifically wants a source analysis
- Use source attribution sparingly and outside the main teaching copy when possible
- Keep the audience focused on the concept, workflow, or product behavior itself
- Assume the deck is customer-facing unless the user says otherwise
- Avoid presenter commentary, study-guide phrasing, or instructions about how someone should use the deck
- Prefer titles like "How Agent Skills Improve dbt Workflows" over titles that describe the source's tone or argument
- Prefer concise, subject-first titles over sentence-length headlines
- Avoid temporal framing like "the current repo" or "the current skill set" unless that timing is essential
- Describe capabilities directly instead of narrating what the source or company believes about them
- Do not add title-slide labels or subtitles about the deck format, workshop context, or sourcing method
- Open on the subject, not the medium

## Source Selection

- Prefer canonical dbt Labs sources over syndicated copies
- If multiple URLs cover the same concept, keep the clearest explanation as the primary source
  and use the rest for supporting examples, visuals, or edge cases
- Prefer current documentation over older blog posts when they conflict on syntax or behavior
- Use blog posts to add narrative, screenshots, rollout stories, or concrete implementation
  examples that the docs omit

## Extraction Pass

For each URL, capture a compact source map before writing slides:

1. Page title and page type (`docs` or `blog`)
2. Main sections/headings relevant to the requested topic
3. Code blocks worth preserving
4. Visual assets worth preserving
5. Important tables, callouts, warnings, or rollout caveats
6. The specific teaching point each extracted element supports

Do not treat every extracted element as slide-worthy. The source map is a staging area.

## Picking Visuals

Keep only visuals that improve understanding:
- Product UI screenshots that explain a workflow
- Architecture diagrams or conceptual illustrations
- Images that anchor a before/after story
- Animated GIFs that show a multi-step interaction or UI behavior that is hard to explain in prose

Skip:
- Decorative banner art
- Author headshots
- Repetitive screenshots of adjacent steps that can be summarized once
- Images that become unreadable at slide scale

## Handling Images and GIFs

- Download the selected asset and embed it into the final HTML as a data URI
- Keep animated GIFs in GIF format when the movement teaches something important
- If the source uses an HTML video or another animation format that is impractical for the deck,
  capture a representative still and say in the speaker-facing notes or slide copy what the motion
  demonstrates
- Add concise captions when the context would otherwise be ambiguous
- Use a dedicated media slide if the image needs width to stay legible

## Handling Code Snippets

Only keep code that teaches configuration, behavior, or implementation. Favor excerpts over full
files.

When extracting code:
- Preserve exact indentation and line breaks
- Keep adjacent lines that establish context for the shown concept
- Remove irrelevant boilerplate when it doesn't change the meaning
- Identify the language before styling it
- Reformat for the slide template's code panel without changing semantics

Common snippet types for dbt decks:
- SQL with Jinja
- YAML configuration
- Bash/CLI commands
- JSON payloads for API examples
- Python snippets for automation or API calls

## Turning Sources into Slides

Use source material to build workshop flow, not website order. A reliable sequence is:

`concept → why it matters → implementation/code → walkthrough visual → caveats → recommended next steps`

Useful mappings:
- Definition-heavy docs section → `slide-content`
- Config/code example from docs → `slide-content-code`
- Screenshot/GIF plus explanation → `slide-media`
- Screenshot/GIF plus matching code/config → `slide-media-code`
- Comparison between old and new workflow from a blog post → `slide-before-after`
- Product/system flow described in prose → `slide-arch`

## Quality Bar

Before finalizing a URL-sourced deck, verify:
- The deck teaches the concept more clearly than the original page order
- Media is relevant, legible, and embedded inline
- GIFs are preserved only when motion matters
- Code excerpts are readable on a slide and still technically faithful
- Documentation and blog content were reconciled when both were used
