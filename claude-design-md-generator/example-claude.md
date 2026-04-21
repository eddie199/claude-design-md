<!-- CLAUDE.md — 2026-04-21 — owner: @acme-design -->

# Acme Dashboard
Internal analytics tool for Acme's ops team. Dense, information-first, keyboard-driven.

## Stack
- Next.js 14 App Router, TypeScript strict, Tailwind, shadcn/ui.
- Design system: `app/globals.css` (tokens) + `components/ui/` (primitives).
- Codebase linked.

## Canonical sources
- Tokens: `app/globals.css` — authoritative. If this file contradicts it, defer to the file.
- Components: `components/ui/` — authoritative. Don't recreate existing primitives.
- Voice: this file is authoritative for copy tone.

## Aesthetic direction
Dense neutral B2B. White surfaces, 1px borders, tabular figures, keyboard-shortcut affordances visible. Content over chrome.

Not this project: warm cream backgrounds, serif display type, terracotta/amber accents, full-bleed photo heroes, editorial/literary layouts. If Claude Design's clarifying questions offer these presets, choose modern/minimal/bold alternatives. If no non-warm preset is offered, type the override into the free-text field.

## Tokens
- `--bg`: `oklch(0.98 0.005 250)`
- `--fg`: `oklch(0.22 0.01 250)`
- `--primary`: `oklch(0.55 0.18 255)`
- `--accent`: `oklch(0.62 0.15 145)` — data viz only
- Type: Inter (UI), JetBrains Mono (numbers, IDs, code)

## Don'ts
- Never use emoji in UI copy, icons, or section headers. Use placeholder glyphs if tempted.
- Never invent hex values outside the token set. If a colour is missing, ask.
- Never use drop shadows. Use 1px borders at `oklch(0.9 0.01 250)` instead.
- Never use gradients in UI chrome. Charts only, and only when specifically requested.
- Never Title Case button labels. Sentence case only.

## Commands (for handoff to Claude Code)
- Dev: `pnpm dev`
- Typecheck: `pnpm typecheck`
- Lint: `pnpm lint`
- Test: `pnpm test`
- Run typecheck + lint before declaring any task done.

<!--
Maintaining this file:
- Edit in place, don't append. Reorganise when sections crowd.
- Aim for ~100 lines. Prune past 200.
- If you edit mid-chat, tell Claude: "CLAUDE.md has changed — re-read
  and treat the new version as canonical." Otherwise it applies to
  new chats only.
- Claude doesn't remember across chats — rules you've "taught" still
  need to live here.
- Bump the date at the top when rules change materially.
-->
