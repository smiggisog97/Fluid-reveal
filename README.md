# FluidReveal — Animation System

FluidReveal is a production-grade animation system for React + Framer Motion, packaged as a reusable AI skill. Instead of writing animation code from scratch every time, you drop one file into your AI coding tool and run /fluidreveal — it 
  audits your project, maps every element to the right animation primitive, and applies the full system automatically.
                                                                                                                                                                                                                                                 
  The system is built around one core principle: every element animates individually. No whole sections fading in at once. Each heading, each paragraph, each metadata row, each card reveals on its own as it enters the viewport — staggered   
  with precise timing so the page feels alive without feeling chaotic.                                                                                                                                                                           
                                                                                                                                                                                                                                                 
  What it includes:                      
                                         
  HeadlineWords and SplitWords animate hero headlines one word at a time, each word clipping behind an overflow-hidden container and sliding upward in a cascade. The effect reads as editorial and intentional — not a generic fade.            
  
  KenBurns triggers a slow zoom-out on image load, starting at 118% scale and easing down to 100% over 5.5 seconds. It fires on image load, not on a timer, so it never misses on slow connections.                                              
           
  ParallaxLayer uses Framer Motion's useScroll and useTransform to drive the hero background at a different speed to the foreground as the user scrolls. MotionValues are warmed up on mount to eliminate the cold-start jank that causes the    
  first scroll to feel jerky.
                                                                                                                                                                                                                                                 
  Reveal is the workhorse — a scroll-triggered whileInView animation that fades each element up from 36px below. It fires once, cleans up willChange after completion, and uses a cubic bezier ([0.22, 1, 0.36, 1]) that decelerates sharply into
   rest so nothing overshoots.           
                                                                                                                                                                                                                                                 
  RevealImage is the same but with overflow-hidden built in, creating a wipe effect where the image rises up from behind its container edge rather than fading in freely.                                                                        
                                         
  RevealGrid wraps any list of children and staggers them automatically — no manual delay calculation needed. Pass stagger={0.08} and every card in the grid cascades.                                                                           
           
  FadeUp handles the hero entry sequence — eyebrow text, subtext, CTAs, stat bars — with a lighter distance and precise delays that sequence the full above-the-fold composition in under 2.5 seconds.                                           
           
  HoverLift adds a subtle lift and shadow on card hover with a tap bounce. SlideTextButton animates a text/icon swap on button hover — the label slides out downward as the hover content slides in from below.                                  
           
  Performance is non-negotiable. Every primitive uses backfaceVisibility: 'hidden' to promote to the GPU, willChange is set only during animation and cleaned up via onAnimationComplete, viewport: { once: true } ensures no re-triggering, and 
  the parallax container uses CSS contain: layout paint to prevent scroll from triggering layout recalculations in sibling elements.
                                                                                                                                                                                                                                                 
  Works with Claude Code, Cursor, Gemini CLI, Kiro, OpenCode, and Windsurf — each with the correct file format and invocation method for that tool. One curl command installs it. One slash command applies it.   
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
