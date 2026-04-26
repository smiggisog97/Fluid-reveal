# FluidReveal — Animation System

Apply a complete animation system to any React + Framer Motion project — Ken Burns on images, per-word hero headline reveals, scroll parallax, per-element staggered section reveals, image wipe reveals, card grid staggers, and hover micro-interactions. Drop in, run `/fluidreveal`, done.

**Stack:** React + Framer Motion (any version)

---

## What it applies

| Element | Animation |
|---|---|
| Hero `<h1>` | Per-word slide-up cascade (`HeadlineWords` / `SplitWords`) |
| Hero background image | Ken Burns zoom-out on load + scroll parallax |
| Hero eyebrow / subtext / CTAs | Staggered fade-up on page load |
| Section headings + body text | Per-element scroll-triggered reveal (never whole sections at once) |
| Two-col metadata rows | Staggered per row (0.06, 0.14, 0.22...) |
| Card grids | Auto-staggered children (`RevealGrid`) |
| Images in content | Overflow-clipped wipe reveal (`RevealImage`) |
| Cards / links | Hover lift + tap bounce (`HoverLift`) |
| Primary CTAs | Text slides out, icon slides in on hover (`SlideTextButton`) |

---

## Install

### Claude Code
```bash
curl -o ~/.claude/commands/fluidreveal.md \
  https://raw.githubusercontent.com/smiggisog97/Fluid-reveal/main/.claude/commands/fluidreveal.md
```
Run `/fluidreveal` in any Claude Code session.

### Cursor
```bash
mkdir -p .cursor/rules && curl -o .cursor/rules/fluidreveal.mdc \
  https://raw.githubusercontent.com/smiggisog97/Fluid-reveal/main/.cursor/rules/fluidreveal.mdc
```
Reference `@fluidreveal` in Cursor chat.

### Gemini CLI
```bash
mkdir -p ~/.gemini/skills/fluidreveal && curl -o ~/.gemini/skills/fluidreveal/SKILL.md \
  https://raw.githubusercontent.com/smiggisog97/Fluid-reveal/main/.gemini/skills/fluidreveal/SKILL.md
```

### Kiro
```bash
mkdir -p .kiro/steering && curl -o .kiro/steering/fluidreveal.md \
  https://raw.githubusercontent.com/smiggisog97/Fluid-reveal/main/.kiro/steering/fluidreveal.md
```

### OpenCode
```bash
mkdir -p ~/.opencode/skills/fluidreveal && curl -o ~/.opencode/skills/fluidreveal/SKILL.md \
  https://raw.githubusercontent.com/smiggisog97/Fluid-reveal/main/.opencode/skills/fluidreveal/SKILL.md
```

### Windsurf
```bash
mkdir -p .windsurf/rules && curl -o .windsurf/rules/fluidreveal.md \
  https://raw.githubusercontent.com/smiggisog97/Fluid-reveal/main/.windsurf/rules/fluidreveal.md
```

---

## Primitives included

- `Reveal` — scroll-triggered fade + slide up, per element
- `RevealImage` — same with overflow-hidden clip (wipe effect)
- `RevealGrid` — auto-staggers a list of children
- `SplitWords` — per-word slide-up for scroll-triggered headlines
- `HeadlineWords` — per-word slide-up for hero h1 (page load, line groups)
- `KenBurns` — slow zoom-out on image load
- `ParallaxLayer` — scroll-driven translateY on hero background
- `FadeUp` — lighter variant for eyebrow text, labels, captions
- `HoverLift` — card hover lift + tap bounce
- `SlideTextButton` — text/icon swap on hover

---

Made by [Muhidul Hasan](https://muhidul.netlify.app) · Senior Product Designer
