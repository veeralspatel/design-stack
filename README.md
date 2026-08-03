# design-stack

A free Claude Code skill that chains your design/UI skills together — so you say one thing and Claude picks the right tool for the job, instead of you naming each skill individually every time.

Out of the box it wires up:

- **[UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** — broad UI/UX intelligence: styles, palettes, font pairings, product-type templates
- **[Frontend Design](https://github.com/anthropics/claude-plugins-official)** — aesthetic direction, pushes back on templated defaults
- **[Impeccable](https://github.com/pbakaus/impeccable)** — UX critique, audit, polish
- **[Awesome Design](https://github.com/veeralspatel/awesome-design-skill)** — real design tokens for 74 well-known brands, for brand-matching requests

and it'll offer to fold in any other design-related skill you've already got installed, if you want it in the chain too.

## What it actually does

Design Stack isn't a fifth design skill — it's a router. On setup, it asks one plain question: should it just pull up everything together whenever you need design work (**Simple**), or should it automatically pick the right skill for what you're actually asking — a different one for auditing an existing page than for building something new, or matching a specific brand (**Smart**)? Either way, from then on you just talk normally — "audit this page," "build me a dashboard," "make this look like Stripe" — and Design Stack handles the rest.

## Install

```
/plugin marketplace add veeralspatel/design-stack
/plugin install design-stack
```

Then just ask Claude to design, build, redesign, audit, or polish something — Design Stack will offer to set itself up the first time it's needed (checking what's already installed, installing anything missing, and asking how you want it to route). You can also trigger setup explicitly by saying "set up design stack," and redo it anytime with "reconfigure design stack."

Note: setup installs the four skills above if you don't already have them, using the same `/plugin marketplace add` and `/plugin install` commands you'd type yourself — nothing hidden. Newly installed skills only become invokable in a fresh Claude Code session, so if something in the chain doesn't respond right after setup, start a new session.

## Disclaimer & acceptable use

- Design Stack doesn't bundle or redistribute the four skills above — it automates installing them from their own original public repos, the same commands a user could run manually. Each one is maintained by its own author and governed by its own license.
- No guarantee that Smart mode always picks the "correct" skill for a given request — it's a routing heuristic based on each skill's stated purpose, not a certified classifier. If it picks wrong, just ask for what you actually want directly.
- No telemetry. Nothing is collected or sent to the author; everything — the setup checks, the installs, the routing — runs locally inside your own Claude Code.
- Built for personal use organizing your own design tooling, not as a guarantee of output quality from any chained skill.

## License

MIT — see [LICENSE](./LICENSE). Covers this repo's own files (the routing logic and plugin manifests) only — each chained skill is governed by its own license.

---

Made by [@veeralspatel](https://instagram.com/veeralspatel).
