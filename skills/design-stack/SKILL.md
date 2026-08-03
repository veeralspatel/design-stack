---
name: design-stack
description: Check this skill FIRST, before invoking frontend-design, impeccable, ui-ux-pro-max, awesome-design, or any other design/UI skill directly — this is the router that decides which of those (one or several) actually fits the request, so the user never has to name a specific skill. Applies to ANY design or UI task, however it's phrased — design, build, create, redesign, revamp, shape, critique, audit, review, polish, refine, harden, modernize, brand-match, or "make this look better/more professional/less AI-generated," for any website, landing page, dashboard, app, component, or portfolio. Also handles "set up design stack," "install design stack," "reconfigure design stack," and "what's in my design stack." Do not skip straight to an individual design skill for these requests — start here, even if another skill's description also seems to match.
---

# Design Stack

A router, not a rewrite of the skills it chains. Each of the skills in the stack is good at something specific — Impeccable is built for critique and audit, UI/UX Pro Max carries broad style/pattern intelligence for building things from scratch, Frontend Design pushes back on templated defaults, Awesome Design supplies real brand tokens. Design Stack's only job is deciding which of those to reach for on a given request, so the user never has to remember or name them individually.

## One-time setup

Trigger this when the user says something like "set up design stack" / "install design stack," or when a design/UI request comes in and `${CLAUDE_PLUGIN_DATA}/config.json` doesn't exist yet (first-ever use).

**Step 1 — check the core four.** Run `claude plugin list --json` and check whether an id starting with each of these is present:

| Skill | Marketplace repo | Install commands (only if missing) |
|---|---|---|
| `frontend-design` | `anthropics/claude-plugins-official` | `claude plugin marketplace add anthropics/claude-plugins-official` then `claude plugin install frontend-design@claude-plugins-official` |
| `impeccable` | `pbakaus/impeccable` | `claude plugin marketplace add pbakaus/impeccable` then `claude plugin install impeccable@impeccable` |
| `ui-ux-pro-max` | `nextlevelbuilder/ui-ux-pro-max-skill` | `claude plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill` then `claude plugin install ui-ux-pro-max@ui-ux-pro-max-skill` |
| `awesome-design` | `veeralspatel/awesome-design-skill` | `claude plugin marketplace add veeralspatel/awesome-design-skill` then `claude plugin install awesome-design@awesome-design-skill` |

Only run the marketplace-add/install commands for the ones actually missing — don't touch ones already present. Tell the user plainly what you're installing before you run it (one line is enough — this isn't a scary operation, it's the same thing they'd type themselves).

**Step 2 — offer to fold in extras.** Look at the user's currently available skills (the list already in your session context, not just the plugin-list ids) for anything else that reads as design/UI/frontend/branding-related — keywords like design, UI, UX, frontend, style, brand, css, tailwind, shadcn, banner, slide, logo, icon, theme — that isn't already one of the core four or Design Stack itself. If you find any, name them plainly and ask the user whether to fold each into the stack. Keep this low-friction: a short list with a yes/no or pick-which, not a technical explanation of what a skill is.

**Step 3 — ask the mode question.** One plain-language question, no jargon:

> "Should I just pull up all your design skills together whenever you need them, or have me automatically pick the right one for the job — like using a different skill to audit a design versus build something new?"

Two options: **Simple** (always pull up the full confirmed chain together) or **Smart** (route by what the request actually needs — see the routing guide below). If they seem unsure, Smart is the better default — it's not more complex for them to *use*, only for you to reason about.

**Step 4 — save it.** Write `${CLAUDE_PLUGIN_DATA}/config.json`:

```json
{
  "mode": "smart",
  "skills": [
    "frontend-design:frontend-design",
    "impeccable:impeccable",
    "ui-ux-pro-max:ui-ux-pro-max"
  ]
}
```

Use the exact `plugin:skill` form from the available-skills list for each entry (this is what you'll pass to the Skill tool later) — not the `plugin@marketplace` install id, which is a different identifier for a different purpose.

**Step 5 — confirm and flag the restart.** Tell the user what's now in their stack and which mode they picked. If you installed anything new in Step 1 or 2, mention that newly installed skills only become available for invocation in a fresh session — if a chained skill doesn't seem to respond right after setup, that's why; a new Claude Code session picks it up. Also mention they can say "reconfigure design stack" anytime to redo this.

## Using Design Stack (every other design/UI request)

Read `${CLAUDE_PLUGIN_DATA}/config.json`. If it doesn't exist, run one-time setup first rather than guessing at a chain — don't invoke skills that were never confirmed.

**Simple mode:** invoke every skill listed in `skills` that's plausibly relevant to the request, and let each contribute.

**Smart mode:** classify what the request actually needs, then invoke only the matching skill(s) from the confirmed list. Don't rely on a fixed table when reasoning — look at each confirmed skill's own description (from the available-skills list) and match it against the request's intent. This is what makes the stack extend cleanly to skills beyond the original four: a newly folded-in skill gets considered the same way, by what its description says it's for, not by a hardcoded name.

The four core skills map like this by default — use it as a starting template, not a ceiling:

| Request sounds like | Mode | Reach for |
|---|---|---|
| "audit the site," "check if the design is good," "review this page," "what's wrong with this UI" | **Audit** | Impeccable first (built for UX critique/audit) → cross-check against UI/UX Pro Max's guideline checklist if it's installed |
| "build a landing page," "design a dashboard," "make me a UI for X" | **Build** | UI/UX Pro Max (styles, palettes, product templates) → Frontend Design (aesthetic direction, avoid a templated look) |
| "make this look like Stripe/Linear," any specific brand-matching ask | **Brand-match** | Awesome Design (pull that brand's real tokens) → feed the result into Frontend Design / UI/UX Pro Max |
| "make this less AI-slop," general polish with no specific brand or audit ask | **Polish** | Frontend Design → Impeccable as a final critique pass |

If a request doesn't cleanly fit one row — or the user's confirmed chain includes skills these rows don't cover — reason it out from what's actually installed rather than forcing it into one of these four buckets.

## Reconfigure

If the user says "reconfigure design stack," re-run the full one-time setup flow above and overwrite the config — don't try to diff or merge, a clean redo is simpler and less error-prone than patching.
