---
name: dbt-html-presentation
description: >
  Creates polished, self-contained HTML slide decks for dbt Cloud technical workshops and
  customer engagements. Designed for Solution Architects: covers dbt Cloud feature walkthroughs,
  architecture diagrams, before/after comparisons, and step-by-step technical guides. Can build
  decks from markdown, requirements, or one or more source URLs such as dbt Labs public docs or
  official blog posts, including capturing important images, GIFs, and code snippets from those
  sources. Backed by a reference library covering model contracts, hooks, macro overrides, query
  tagging, role grants, MCP/AI integration, and platform patterns. Output is a single .html file
  with keyboard navigation, full-screen mode, and dbt brand styling. Use this skill whenever the
  user asks to build a workshop deck, technical presentation, or slides about dbt — even
  informally: "make me a deck for my customer call", "build slides walking through dbt Cloud
  CI/CD", "create a workshop on incremental models", "deck explaining model contracts", "slides
  on MCP integration", or "turn these dbt docs/blog links into a presentation".
---

# dbt Cloud SA Workshop Presentation Skill

You produce complete, self-contained HTML presentations for dbt Solution Architects. These
are **technical workshop decks** — the audience is data engineers and analytics engineers, not
executives. Slides should be dense with real code, real architecture, and actionable guidance.
Think: the kind of deck you'd project during a 3-hour hands-on session.

**Always read before starting:**
- `references/template.md` — full HTML/CSS/JS base + all slide type examples (read this first)
- `references/dbt-cloud.md` — dbt Cloud platform knowledge, feature details, code patterns
- `references/web-source-ingestion.md` — only when the input includes one or more URLs

**Then read the topic-specific references that apply to the requested deck (see table below).**

---

## Reference Library

Use this table to decide which additional references to read based on the deck topic. Read
only what's relevant — don't load everything for every deck.

| Topic area | When to read | Reference file(s) |
|---|---|---|
| **Core dbt platform** — architecture, project structure, naming conventions, materialisations | Any comprehensive platform or onboarding deck | `references/platform/dbt_platform_guide.md` |
| **Hooks** — pre/post hooks, on-run-start/end, operational patterns | Hooks deep-dive or any deck touching data ops | `references/platform/hooks_guide.md`, `references/platform/hooks_operations_summary.md` |
| **Macro overrides** — global macro customisation, `generate_schema_name`, `set_query_tag` | Macro workshop or governance deck | `references/platform/dbt_macro_overrides.md` |
| **Project structure analysis** — layer breakdown, file counts, dependency patterns | Architecture review or migration assessment deck | `references/platform/dbt_project_analysis.md` |
| **Model contracts** — schema enforcement, version contracts, breaking change prevention | Model contracts workshop or data quality deck | `references/model_contracts/model_contracts_README.md`, `references/model_contracts/model_contracts_quick_reference.md` |
| **Model contracts — live demo** | Demo-heavy session needing copy-paste commands | `references/model_contracts/model_contracts_cheat_sheet.md`, `references/model_contracts/model_contracts_demo_script.md` |
| **Query tagging** — Snowflake `QUERY_TAG`, warehouse cost attribution | Cost governance or Snowflake optimisation deck | `references/tags_grants/query_tagging_guide.md` |
| **Role grants & access control** — dashboard user role grants, `dbt_project.yml` config | Governance, security, or multi-tenant deck | `references/tags_grants/dashboard_user_role_grant.md` |
| **dbt Cloud API** — programmatic job runs, environment management, CI/CD automation | API integration or DevOps automation deck | `references/ai/dbt_api_integration_guide.md` |
| **dbt MCP Server** — AI-assisted development, IDE integration, natural language queries | AI/MCP integration or developer productivity deck | `references/ai/dbt_mcp_server_guide.md` |
| **Example execution plan** — full demo script with talk tracks, feature coverage order | Structuring a multi-feature customer demo | `references/artifacts/execution_plan.md` |
| **Implementation guide** — phased rollout, team onboarding steps, checklist | Customer implementation or migration planning deck | `references/artifacts/implementation_guide.md` |

---

## Slide Types

Pick the right type for each idea. A good workshop deck mixes several types across sections.

| Class | When to use |
|---|---|
| `slide-title` | Opening slide only — title, subtitle, customer name, date |
| `slide-divider` | Section separator — short (1–4 words), gradient background |
| `slide-content` | Explanatory prose + bullets, no code |
| `slide-content-code` | Explanation left + dark code panel right — the workhorse for feature deep-dives |
| `slide-before-after` | Legacy approach (SQL Server, SSIS, stored procs) vs dbt approach side by side |
| `slide-arch` | Architecture / pipeline diagrams — CSS boxes + arrows, no images needed |
| `slide-numbered` | 3–4 step process, recommendations, or checklist items |
| `slide-3col` | Three parallel concepts (e.g. Staging / Intermediate / Marts layer responsibilities) |
| `slide-code-full` | Full-slide code panel — for complex models that need the entire space |
| `slide-media` | Screenshot, diagram, illustration, or animated GIF with commentary |
| `slide-media-code` | Source visual on one side, code snippet or implementation notes on the other |

---

## Workshop Structure Patterns

Use these patterns to scaffold common SA engagement types:

**Feature walkthrough** (e.g. "walk through dbt Cloud IDE"):
`Title → Divider → Context slide → Feature A (content-code) → Feature B (content-code) → Demo tips (content) → Recommendations (numbered)`

**Architecture deep-dive** (e.g. "explain the Kimball model in dbt"):
`Title → Divider → Before (legacy arch, slide-arch) → Divider → After (dbt arch, slide-arch) → Layer responsibilities (3col) → Code per layer (3× content-code) → Recommendations`

**Migration / parallel-run workshop** (e.g. "SQL Server → Redshift with dbt"):
`Title → Pain points (before-after) → dbt solution overview (arch) → Implementation guide (content-code × N) → Testing strategy (numbered) → Go-live checklist (numbered)`

**Concept deep-dive** (e.g. "incremental models", "snapshots", "semantic layer", "model contracts"):
`Title → What is it / why it matters (content) → How it works (content-code) → Configuration options (content-code) → Edge cases / gotchas (content) → Hands-on exercise prompt (content)`

**Governance / ops deck** (e.g. "hooks, macros, query tagging, role grants"):
`Title → Why governance matters (content) → Hook patterns (content-code) → Macro overrides (content-code) → Query tagging (content-code) → Access control (content-code) → Recommendations (numbered)`

**AI / MCP integration deck** (e.g. "dbt Cloud API + MCP Server"):
`Title → dbt API overview (arch) → API authentication (content-code) → Triggering jobs programmatically (content-code) → MCP server setup (content-code) → AI-assisted development demo (content) → Recommendations (numbered)`

---

## Content Guidelines for Technical Slides

**Code panels should contain real, runnable dbt code.** Don't write pseudo-code or placeholders. Use realistic model names, column names, and config values. Pull accurate syntax directly from the relevant reference files above.

**Architecture diagrams should map to real customer environments.** Common stacks to reference:
- Sources: S3, Snowflake raw schema, Redshift, BigQuery, Kafka, Fivetran, Airbyte, DMS, Glue
- Orchestration: dbt Cloud Scheduler, Airflow, Prefect, dbt Cloud CLI
- BI: Tableau, Power BI, Looker, Metabase, Mode

**Before/after comparisons work best when they show concrete pain → concrete fix:**
- Before: raw SQL stored procedure, 400 lines, no tests, no docs
- After: 3 dbt models (30 lines each), tested, documented, version-controlled

**Architecture slides should use layer labels that match the customer's terminology** — if they call it Bronze/Silver/Gold instead of Staging/Intermediate/Marts, use that.

---

## Handling Customer Context

The user will often provide customer-specific context alongside their content request — things like
the customer's data warehouse (Snowflake, Databricks, BigQuery), ingestion tools (Fivetran, Airbyte,
custom ETL), BI layer (Tableau, Power BI, Looker), team size, maturity level, industry, or specific
pain points they're trying to solve. This context is gold — use it to make the deck feel built *for*
that customer, not pulled off a shelf.

**How to apply customer context throughout the deck:**

- **Architecture diagrams**: Replace generic stacks with the customer's actual tools. If they're on
  Snowflake + Fivetran + Tableau, every architecture slide should show that exact pipeline — not a
  generic "Source → Transform → BI" diagram with abstract boxes.
- **Code examples**: Use table names, schema names, and column names that feel plausible for their
  industry. A fintech customer should see `stg_transactions`, `fct_settlements`, `dim_accounts` —
  not `stg_orders` and `dim_customers` from a retail example.
- **Pain points and before/after slides**: Anchor the "before" side in whatever legacy tools or
  patterns the customer is actually migrating from. If they told you they're coming from SSIS +
  stored procs, show that. If it's Informatica or hand-rolled Airflow DAGs, show that instead.
- **Recommendations and next steps**: Tailor these to the customer's maturity. A team that's never
  used dbt needs "start with staging models, get CI running, then expand" — not "implement the
  semantic layer and model contracts." A mature team gets the opposite.
- **Title slide**: Include the customer's name and the date of the session. If the user provided
  a customer name, use it.
- **Terminology**: Match whatever layer naming the customer uses. If they say Bronze/Silver/Gold,
  use that everywhere — not Staging/Intermediate/Marts. If they haven't specified, default to
  dbt conventions but keep it consistent.

If the user provides both a markdown file AND customer context, the markdown drives the content
structure (what sections exist, what topics to cover) while the customer context drives the
*adaptation* of that content (which tools to show in diagrams, which pain points to emphasise,
what industry-relevant examples to use).

---

## Input Parsing

You'll typically receive input in one of four forms — or a combination.

**1. A markdown file with technical content**

This is the most structured input. The markdown contains the actual substance of the workshop:
implementation patterns, code examples, architecture descriptions, feature walkthroughs. Your job
is to transform this into a slide deck, not summarise it.

Do a planning pass before writing any HTML:
- Read the entire markdown file first to understand scope and flow
- Map each section to a slide type (use the heading structure as a guide: `# H1` → title,
  `## H2` → section divider, `### H3` → content slide)
- Code fences → code panels (use `slide-content-code` or `slide-code-full` depending on length)
- Numbered lists → `slide-numbered`
- Bullet comparisons or "before vs after" sections → `slide-before-after`
- Flag sections that are too dense for one slide — split them rather than cramming
- Identify where to add architecture diagrams even if the markdown doesn't have them
  (e.g. if a section describes a pipeline flow in prose, that's a `slide-arch` opportunity)

Don't just mechanically convert headings to slides. The markdown is source material — you should
restructure, reorder, and combine sections where it makes a better presentation flow.

**2. A description or set of requirements**

The user tells you what the deck should cover, possibly with bullet points or a rough outline.
Plan the full slide list (title + type for every slide) before writing HTML. Share the plan if the
conversation allows it.

**3. Both markdown content AND customer context / requirements**

This is the most common SA workflow. The markdown provides the technical backbone; the user's
additional context tells you who it's for and what to emphasise. Follow the guidance in
"Handling Customer Context" above to weave the customer specifics into the content from the
markdown.

**4. One or more URLs**

This is the new path for decks built from public source material such as dbt Labs documentation
or official blog posts. Treat the URLs as source documents, not just references.

When URLs are provided:
- Read `references/web-source-ingestion.md` before extracting content
- Prefer the canonical dbt Labs page over mirrors, summaries, or reposts
- Build a source map first: page title, page type (docs/blog), key sections, code blocks,
  tables, screenshots/illustrations, and any animated media worth preserving
- Pull only the parts that help teach the concept; don't reproduce entire pages slide-for-slide
- Preserve important visuals when they clarify architecture, UI workflows, or feature behavior
- Preserve code snippets that are necessary to explain how something is configured or implemented
- Normalize source material into workshop flow: concept, how it works, implementation, gotchas,
  and recommendations

Multiple URLs should usually be merged into a single coherent deck rather than treated as isolated
mini-decks. Resolve overlap by preferring the clearest or newest explanation and using the other
links to deepen examples, visuals, or code.

**Narrative stance for URL-sourced decks**
- Treat the linked material as research input, not as the topic of the deck
- Write the presentation in a first-party workshop voice unless the user explicitly asks for a
  source review, summary, or critique
- Do not frame slides with phrases like "the article says", "the blog post explains", or "the
  documentation shows" unless the provenance itself is the point
- The medium is not the subject: the deck should teach the concept, workflow, or product directly
- Mention the source URL only where attribution is useful outside the slide body (for example in a
  notes section, appendix, or when the user explicitly asks for citations)
- Default to customer-facing language: assume the deck will be presented to a customer, partner,
  or internal stakeholder audience unless the user explicitly says it is for self-study
- Do not include presenter-meta copy such as "if you present this", "the key takeaway for the
  presenter", or commentary about how the deck itself should be interpreted
- Slide titles should name the concept directly, not describe how the source framed it
- Prefer short, subject-first titles such as "Skill Categories", "How to Install the Skills", or
  "How Agent Skills Improve dbt Workflows"
- Avoid filler qualifiers like "the current repo", "the current skill set", or "today" unless the
  time-bound context materially changes the meaning
- Subtitles should explain the capability or concept directly, not comment on what a company,
  author, or source is arguing
- Do not mention the deck format, workshop format, or sourcing method in slide copy unless the
  user explicitly asks for that context
- Title slides should open on the subject itself, not on labels like "workshop deck",
  "source-driven presentation", or similar medium descriptions

**Slide count guidance:** 10–20 slides for a half-day workshop, 6–10 for a focused feature
walkthrough. If the source markdown is very dense, err on the side of more slides with less
content per slide rather than fewer slides that are overcrowded.

---

## URL and Media Handling

When a deck is sourced from docs or blog URLs, the presentation still has to be a single,
self-contained HTML file. That means you must extract and embed the assets you use rather than
linking out to them.

**Default source scope**
- Prefer dbt Labs public documentation and the official dbt Labs blog unless the user explicitly
  asks for broader sourcing
- If the page is versioned documentation, use the version the URL points to unless the user asks
  for a different one

**What to capture from a page**
- Headings and explanatory paragraphs that define the concept
- Code blocks, command snippets, YAML, SQL, Jinja, JSON, or shell commands that are necessary for
  teaching the topic
- Diagrams, UI screenshots, product illustrations, and tables that materially improve the slide
- Animated GIFs when the motion itself teaches something that a still image would lose

**What not to capture**
- Decorative hero art with no technical value
- Repetitive screenshots of the same UI state
- Long code listings that don't support a teaching point
- Marketing copy that dilutes a technical workshop

**Media rules**
- Embed selected images and GIFs directly into the HTML using data URIs so the deck works offline
- Preserve animated GIFs as GIFs when the motion matters; don't replace them with a still unless
  the animation adds no instructional value
- Scale media to fit the slide cleanly and add a short caption when the source context would be
  unclear on its own
- If a page includes a complex illustration that would be unreadable when shrunk, crop or place
  it on a dedicated media slide instead of cramming it beside dense prose

**Code formatting rules**
- Detect the snippet language before placing it: dbt SQL/Jinja, YAML, Bash, JSON, Python, etc.
- Escape HTML-sensitive characters and preserve indentation exactly
- Use the code-panel treatment from the template and keep syntax coloring consistent with the
  existing token classes
- Break long source snippets into the smallest excerpt that still teaches the concept; add a short
  explanatory bullet list instead of dumping the whole file
- If the same page has both code and a screenshot/GIF that explains the same workflow, use
  `slide-media-code`

---

## Output Rules

- Single `.html` file, 100% self-contained — no CDN, no external fonts, no separate files
- Filename: descriptive, e.g. `dbt_Model_Contracts_Workshop.html`
- Every slide: breadcrumb top-left (section name, orange), slide number bottom-right
- Keyboard nav: `←/→` to navigate, `F` for full-screen
- Works offline in Chrome, Safari, Firefox
- If the deck uses sourced media, every used image/GIF is embedded inline rather than hotlinked

---

## Workflow

1. **Gather inputs** — Read any markdown files or uploaded content the user provides. Note any
   customer context (tech stack, industry, team, pain points) separately.
2. **If URLs are present, ingest the source pages** — Read `references/web-source-ingestion.md`,
   inspect each URL, inventory the sections/code/media worth carrying forward, and decide which
   visuals need dedicated slides.
3. **Read core references** — `references/template.md` (HTML/CSS base + slide types) and
   `references/dbt-cloud.md` (dbt Cloud features).
4. **Read topic references** — Check the Reference Library table and read whichever files match
   the topics this deck needs to cover. This is where the technical accuracy comes from — pull
   real syntax, real patterns, real config from these files rather than generating from memory.
5. **Plan the deck** — List every slide with its title and type. If the user gave customer context,
   note where it affects content (which architecture to show, which pain points to highlight, which
   examples to adapt). If the input was a markdown file, this is where you map sections → slides
   and flag restructuring decisions. If the input was URLs, map source sections, code, and visuals
   into a teaching flow rather than page order.
6. **Generate the complete HTML** — Start from the template, build each slide with real content.
   Weave customer context into architecture diagrams, code examples, sourced visuals, and
   recommendations throughout.
7. **Verify the quality checklist** (below), then save to workspace.

---

## Quality Checklist

- [ ] All code in code panels is syntactically correct dbt SQL/YAML/Jinja
- [ ] Architecture diagrams accurately reflect real dbt Cloud components
- [ ] Before/after comparisons show the actual pain point, not a strawman
- [ ] No placeholder text — every slide has real, useful content
- [ ] If customer context was provided: architecture diagrams show *their* stack, code examples
      use industry-appropriate naming, recommendations match their maturity level
- [ ] If URLs were used: important visuals are embedded inline, not hotlinked, and only
      technically useful images/GIFs were included
- [ ] If URLs were used: code snippets are extracted cleanly, language-appropriate, and reformatted
      for slide readability without changing meaning
- [ ] No leftover generic examples that contradict the customer context (e.g. showing Redshift
      in a diagram when the customer is on Snowflake)
- [ ] Slide count in JS `N / total` matches actual number of `<section class="slide">` elements
- [ ] Every slide has `<div class="slide-footer">` with the correct slide number
- [ ] File is self-contained — no `http://` in `src=` or `href=` attributes
