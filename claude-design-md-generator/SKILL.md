---
name: claude-design-md-generator
description: Generate a CLAUDE.md file for a Claude Design project focused on UI screen design. Use this skill whenever the user wants to set up a CLAUDE.md for Claude Design, scaffold project rules for UI work, make Claude Design consistent across chats, or start a new Claude Design project for dashboards, apps, admin tools, SaaS interfaces, or product screens. Also trigger on "how do I tell Claude Design what to build?", "what should my CLAUDE.md look like?", or any mention of configuring persistent instructions for Claude Design UI projects. The skill asks 5 questions, then outputs a ready-to-drop-in CLAUDE.md file.
---

# CLAUDE.md Generator

For users designing UI screens in Claude Design — dashboards, apps, admin tools, SaaS products, internal tools, any product surface.

Produces a CLAUDE.md file, ~60–100 lines, that Claude Design auto-loads at the root of every chat in the project. Ask 5 questions, compose, present.

This skill is scoped to UI screen design. If the user is building something else (marketing sites, editorial/lifestyle brand sites, long-form content surfaces), still produce a CLAUDE.md — but flag that the shape is optimised for product UI and some rules may need adjusting.

## The interview

Ask one question at a time, conversationally. Don't dump the full list. Adapt based on prior answers.

**Q1. Name and one-sentence description.** "What's the project called, and what is it in one sentence?"

**Q2. Codebase and design system state.** "Is there a linked codebase? A design system? Or is this design-only for now?" If linked, ask the stack in one line.

**Q3. Aesthetic in one concrete sentence.** "Describe the feel in one or two concrete sentences. Avoid adjectives like 'modern' or 'clean' — name measurable things (density, font treatment, surface style, palette direction)." If they only give adjectives, push back once: "Can you give me one concrete constraint? E.g., 'dense tables with tabular figures, 1px borders instead of fills' or 'lots of whitespace, one accent colour, 4pt grid'."

**Q4. Tokens.** Ask only if no linked design system. Request: background, foreground, one accent (with scope of use — e.g., "CTAs only"), headline font, body font. 5 values, not a full palette. For product UI, also ask if there's a mono font for numbers, IDs, and code.

**Q5. Top three don'ts.** "What are three things Claude Design should never do on this project?" If they don't know, suggest defaults and let them confirm or adjust. Product UI defaults:

- Never invent hex values outside the token set.
- Never use drop shadows (use 1px borders instead).
- Never Title Case button labels — sentence case only.
- Never use emoji in UI chrome.
- Never use more than 2 font weights on a single screen.

Stop after Q5. If something's missing at compose time, make a reasonable assumption and flag it when presenting.

## Composition rules

Read `assets/template.md` as the structural skeleton. Fill it using interview answers. Apply these rules:

**Override block (the warning about warm/cream/serif defaults).** Always include it for product UI projects. Claude Design's clarifying-question presets can bias toward editorial aesthetics (cream backgrounds, serif display, terracotta accents) especially for consumer-category UI. The override block keeps Claude Design on the neutral/modern/dense path product UI needs.

**Tokens section.** If a design system is linked: inline 5 values as a summary, point at the canonical file, mark the file as authoritative. If no linked system: inline the 5 values Q4 collected. CLAUDE.md is canonical in that case.

**Canonical sources section.** Include only if a codebase or design system is linked. Format each entry as: `PATH — authoritative. If this file contradicts it, defer to the file.`

**Don'ts.** Each must be imperative ("Never X"), scoped ("Never X in Y context"), and for value-negatives paired with a replacement ("Use X instead of Y"). Rewrite weak user inputs to meet this shape.

**Commands section.** Include if Q2 indicated a codebase is linked or handoff is likely. Standard four: dev, typecheck, lint, test. Plus: "Run typecheck + lint before declaring any task done."

**Maintenance footer.** Always include, verbatim from `assets/template.md`.

## QA before presenting

Scan the draft for the top failure modes. Fix any that appear:

1. **Vague adjectives** — "modern, clean, professional." Replace with measurable rules.
2. **Soft modal verbs** — "prefer, try, consider" for hard rules. Rewrite as "never, always, must."
3. **Unscoped rules** — "Use sentence case." Add where/when: "Sentence case for buttons and menu items; Title Case for page titles."
4. **Restating defaults** — "Ask clarifying questions," "ensure accessibility." Remove entirely.
5. **Mission statements, personas, rationale paragraphs** — remove.

For the fuller checklist, read `references/anti-patterns.md`.

## Present

Save the file so the user can download it. Keep the handoff short:

- "Drop this at the root of your Claude Design project as `CLAUDE.md`."
- Flag any omitted sections and why (one line each).
- Note: edits apply to new chats only. To update mid-chat, tell Claude "CLAUDE.md has changed — re-read and treat the new version as canonical."

Don't explain the rationale for every decision. If the user wants depth, point at the GitHub repo this skill ships with.

## Edge cases

**"Just give me a template."** Pick sensible defaults based on what they've said, generate, flag every assumption. They correct inline.

**"I already have a CLAUDE.md, help me fix it."** Ask them to paste it. Identify gaps, ask about those only. Edit in place, don't regenerate.

**"I'm setting up multiple brands."** Flag that CLAUDE.md doesn't handle multi-brand — separate Claude Design projects are the right scoping mechanism. Offer one per brand.

**Non-UI project (marketing site, editorial, content platform).** Still produce a CLAUDE.md using the same shape, but flag at the end: "This template is optimised for product UI. For marketing or editorial work, you may want to adjust the Don'ts and add a Voice section."

**Reference shape.** If you need to see a filled example, read `example-claude.md` — one UI-focused shape, adaptable across contexts.
