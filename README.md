# A canonical CLAUDE.md for Claude Design

A reusable template for the CLAUDE.md file that Claude Design auto-loads at the root of every project. Scoped to **product UI design** — dashboards, apps, admin tools, SaaS interfaces, internal tools, any screen where a person interacts with a product.

Structured around how Claude Design actually parses and weighs these files, not how you might assume it does.

---

## Who this is for

Anyone designing UI screens in Claude Design who wants their output to follow project-specific rules consistently. That usually means:

- Product designers working across multiple chats on the same app
- Designers setting up Claude Design for a client or a new project
- Anyone using Claude Design for product work — dashboards, admin UIs, SaaS screens — and tired of re-explaining the project every session
- Teams running Claude Design against an existing design system or codebase who want it respected, not overridden

If you're building marketing sites, editorial brand sites, or long-form content surfaces, the template still works as a starting point — you'll just want to adjust the Don'ts and add a Voice section. The skill that ships with this pack flags this when it runs.

---

## What's in this repo

- **`claude-design-md-generator/`** — a Claude skill. Install it, invoke it in any Claude chat, answer 5 questions, and it produces a ready-to-drop-in `CLAUDE.md` file.
- **`rationale.md`** — section-by-section justification for why the template is shaped the way it is. References the research it's built on, flags contradictions with Claude Design's own self-description, documents known limits.
- **`claude-design-field-notes.md`** — practitioner observations on using Claude Design as a specialist. Mental model of the tool, how the bias operates, working patterns, and what's worth knowing beyond the marketing page. Written PD-to-PD.

---

## How to use it

1. Download the latest `.skill` file from [GitHub Releases](../../releases).
2. Install it in Claude ([skill install docs](https://support.claude.com) — search "install skill").
3. In any Claude chat, ask for help setting up a `CLAUDE.md` for your Claude Design project.
4. Answer the 5 questions.
5. Download the generated `CLAUDE.md` and drop it at the root of your Claude Design project.

Edits to the file apply to new chats only. For mid-chat updates, tell Claude: "CLAUDE.md has changed — re-read and treat the new version as canonical."

If you want to see what the skill produces before installing, the skill's internal template and worked example are browseable inside `claude-design-md-generator/` — GitHub renders them.

---

## How this was researched

### What was already out there

Before building anything, we surveyed the existing landscape of CLAUDE.md and design-context conventions. Two things became clear: the community had coalesced around the wrong format, and Anthropic hadn't documented the right one.

**The DESIGN.md lineage (Google Stitch).**

The dominant design-context convention in circulation right now is `DESIGN.md` — a 9-section structured markdown file originated by [Google Stitch](https://stitch.withgoogle.com), Google's AI design tool, as the primary context input for its projects. The format covers product overview, target users, visual style, typography, colour, components, layout, accessibility, and tone.

When Claude Design launched (17 April 2026), the design community copy-pasted the `DESIGN.md` convention wholesale. Several community repositories and landing pages now promote it as the canonical format for Claude Design. Adjacent `CLAUDE.md` research exists too, but targeted at Claude Code rather than Claude Design.

**The key finding from the survey:**

`DESIGN.md` is not documented, endorsed, or referenced by Anthropic anywhere. It's a convention Claude Design *happens to accept* as a generic markdown document input — not a spec, not a best practice, not a filename the model parses differently from any other `.md` you upload. The format is a Google Stitch pattern that became popular for Claude Design by cross-pollination, not by Anthropic design.

**What Claude Design actually auto-loads is `CLAUDE.md` at the project root.**

Confirmed by Claude Design itself in direct conversation during the interrogation: `CLAUDE.md` is injected into context at the start of every chat in a project, persistent across chats, parsed as freeform markdown, additive to chat instructions. This is the filename that gets special treatment. Nothing else does.

Despite this, no one has produced a tool-verified `CLAUDE.md` template specifically for Claude Design. Community work has stayed on `DESIGN.md`. This pack fills that gap — and does so for users specifically doing product UI work, not the broader "every possible design project" framing inherited from Stitch.

**Anthropic's own documentation** was limited and did not describe runtime behaviour:

- [`support.claude.com/articles/14604397`](https://support.claude.com/en/articles/14604397) — Claude Design onboarding inputs, ranked in priority order: codebase link (preferred) → slide decks / PDFs / DOCX → real finished examples → individual assets → web captures.
- Anthropic's published prompting guidance for Opus 4.7 — general principles, not Design-specific.
- Claude Design's in-product help content — task-level guidance, not rules-authoring guidance.

None of these describe `CLAUDE.md` parsing behaviour, section weighting, attention budget, conflict precedence, or handoff bundle contents. That gap is what the interrogation below was designed to close.

### The three research inputs

Most CLAUDE.md templates in circulation are written from guesswork about model behaviour. This one was built from three inputs:

**1. A structured interrogation of Claude Design itself.** 12 primary questions, 42 sub-questions in total, covering:

- Parsing and structure — how Claude Design reads the file, YAML frontmatter support, whether section order or heading names matter
- Attention budget — optimal length, diminishing returns, whether longer files get equal weight
- Section weighting — which sections (don'ts, tokens, conventions, voice) actually steer output versus which get ignored
- Conflict resolution and precedence — how chat instructions, CLAUDE.md, design systems, uploaded files, and internal contradictions are resolved
- Multi-project and multi-brand scoping — whether subfolder CLAUDE.md files are read, patterns across multiple brands, interaction with org design systems
- Handoff to Claude Code — what travels in the bundle, how to write CLAUDE.md so it serves both Design and Code
- Session lifecycle — mid-chat re-reading, propagation of edits to live chats, forced refresh patterns
- Iteration and maintenance — appending versus reorganising, versioning, when to remove rules Claude seems to have "learned"
- Reference file linking — auto-loading behaviour, how to make references reliably trigger a read
- Failure patterns — the most common mistakes in poorly-written CLAUDE.md files and what causes drift
- Canonical template recommendations — Claude Design's own answer on what the optimal shape would look like

**2. Empirical replication across four project categories** — B2B fintech, specialty coffee, journaling app, boutique hotel — to verify (and in places contradict) the interrogation answers. The replication surfaced a category-graduated bias in the clarifying-question preset menus that Claude Design itself denied in the interrogation. See `rationale.md` for the full finding.

**3. Cross-reference against Anthropic's public documentation** on Claude Design onboarding, inputs, and handoff.

The rationale document records every source, every contradiction between self-report and observed behaviour, and every unverified claim so later users can replicate or challenge the findings.

---

## Known limits

Five things this template cannot do and users should not expect it to:

1. **Can't override live chat instructions.** The current turn's user message always wins over CLAUDE.md for that turn.
2. **Can't refresh mid-chat.** Edits take effect in new chats. Mid-chat updates require an explicit re-read instruction.
3. **Can't handle multi-brand logic in one file.** Separate Claude Design projects are the right scoping mechanism.
4. **Can't import other files.** Referenced files are hints, not imports. Load-bearing values need to be inlined.
5. **Can't share rules across projects.** No org-level mechanism exists.

`rationale.md` covers each limit in detail.

---

## About the observed bias

Worth surfacing in the README because it has practical implications:

Claude Design's clarifying-question presets bias toward warm/editorial aesthetics (cream backgrounds, serif display type, terracotta accents, editorial layouts) for consumer-category projects. The more editorial the category, the narrower the preset menu gets, until non-warm alternatives are eliminated entirely.

B2B/enterprise prompts don't trigger this preset menu and produce neutral output.

For product UI work — especially consumer-facing product UI — this means the defaults can push your output in a direction you didn't intend before you realise it's happening. The template includes an override paragraph in the Aesthetic direction section that counters this. The skill includes it automatically.

---

## Versioning

This template describes Claude Design behaviour observed in April 2026, running Opus 4.7. Anthropic has not published a formal specification for CLAUDE.md parsing, and behaviour may evolve.

Treat this as a starting point, not a finished artifact. `rationale.md` flags what's verified, what's observed, and what needs empirical checking.

---

## Contributing

If you use this template and find it wrong — or find behaviour that contradicts the rationale — the right move is to run your own tests and update the template accordingly. Keep it date-stamped and note what you tested.

---

*Prepared against Claude Design behaviour observed April 2026.*
