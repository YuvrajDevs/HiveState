# HiveState design system

HiveState is a workbench for people who build and run multi-agent AI workflows. Its job is to make three
things obvious at a glance: what is running, what needs a person, and what it cost. The interface is calm
so that those three things can be loud.

Tokens live in `app/globals.css` (`@theme`). Status wording lives in `lib/status.ts`, workflow identity
colours in `lib/tags.ts`, data shapes in `types/domain.ts`. This document explains how to use them.

---

## Principles

1. **Monochrome by default.** White working surfaces, black for the sidebar and the canvas, hairline borders.
   Colour is spent only on small state dots.
2. **What needs you comes first.** Runs waiting for review or paused on an error are pinned to the top of the
   dashboard with the action beside them.
3. **Cost is always in view.** Today's spend against the daily budget, and cost per run and per step.
4. **Plain words.** Sentence case. A run, a step, a workflow: never decorative status strings.
5. **One status vocabulary.** Every screen gets its words and tone from `runLabel` / `logLabel`.

---

## Themes

Utilities read tokens through `var()`, so one class switches a region to the black theme:

| Theme | Where | Background / text |
|---|---|---|
| default (white) | Working pages: dashboard, runs, traces, settings | `#ffffff` / `#0a0a0a` (19.8:1) |
| `.theme-ink` (black) | Sidebar, workflow canvas | `#0a0a0a` / `#f5f5f5` (18.2:1) |

Never write `text-white`, `bg-black` or a hex value in a component: use `foreground`, `surface`, `on-accent`
and the rest, so a component reads correctly in both themes.

---

## Colour

| Token | Role |
|---|---|
| `background` · `surface` · `surface-2` · `canvas` | Page, panels, cards inside panels, inset wells |
| `border` · `border-strong` | Hairlines; strong for hover |
| `foreground` · `muted` · `subtle` | Text (white theme: 19.8:1, 6.7:1, 5.7:1); state text stays above 4.5:1 on white and grey cards |
| `accent` · `on-accent` | The primary action: black on white, white on black |
| `success` · `warning` · `danger` | State only, as small dots and short words |
| `overlay` | Modal backdrops |

---

## Typography

Geist Mono for headings, labels, figures, ids and payloads; Geist for reading text.

| Class | Size | Use |
|---|---|---|
| `.tag` | 10 mono, uppercase | Location-style chips |
| `text-micro` | 11 | Labels on dense cards |
| `text-xs` – `text-sm` | 12.5 – 14 | Meta to body |
| `text-lg` – `text-3xl` | 18 – 30 | Card titles to page titles (mono) |

---

## Shape and space

- Square corners (2–4px). Pills and dots stay round.
- Panels (`.modern-card`) carry a hairline border and a crosshair at each corner.
- The canvas is a dot-matrix field on black.
- 4px base; cards `p-5`, gaps `gap-4` to `gap-6`.

---

## Components and patterns

| Pattern | Notes |
|---|---|
| Needs-you banner | Runs paused for review or on an error, each with its action (Review, Open). |
| Status chip | `runLabel(status)` / `logLabel(status)` for text and tone; never a hand-written ternary. |
| Workflow card | Pastel dot, agent count, success rate, last run, Edit and Run. |
| Canvas node | Agent or human-review step; shows model, prompt, and the live state of the current run. |
| Payload inspector | Prompt, input and output in their code colours, with tokens, cost and time per step. |
| Empty state | Says what will appear and how to make it appear. |

---

## Accessibility

- Text contrast meets WCAG AA on every surface (values above).
- Status is never colour alone: every chip and dot carries a word.
- Toolbars scroll sideways on a phone instead of clipping; wide tables scroll inside their card.
