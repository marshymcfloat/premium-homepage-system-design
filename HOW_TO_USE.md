# How to Use This in Claude Design

## Import

1. Upload both files to Claude Design as your design system:
   - `DESIGN_SYSTEM.md` — the creative brief and thinking framework
   - `tokens.json` — the baseline token values

2. In Claude Design, go to **Design System → Import → Upload files**

## What Happens After Import

Claude Design will read `DESIGN_SYSTEM.md` before every project. This means it will:

- Ask itself the five context questions before starting any design
- Propose three distinct creative directions before producing output
- Apply the anti-pattern checklist automatically
- Use the token structure from `tokens.json` as a starting point
- Override colors and fonts per project, keep spacing and motion stable

## How to Prompt Claude Design With This System Active

**Start a new project:**
> "Design a homepage for [business]. The audience is [who]. The main goal is [conversion]."

Claude Design will respond with the three-direction framework before generating anything visual.

**Confirm a direction:**
> "Go with direction 2. Adjust the hero to use [specific idea]."

**Override a token:**
> "Use a deep forest green instead of the default accent."

**Lock to the design system:**
> "Keep everything else consistent with the premium design system."

## Overriding Tokens Per Project

Colors and fonts **must** be overridden for each project — the defaults in `tokens.json` are a structural reference, not a brand identity.

Spacing, layout grid, motion easing, and z-index values should stay stable unless there is a specific design reason to change them.

## What This System Does Not Do

- It does not generate images or illustrations
- It does not define a specific brand identity — that happens per project
- It does not replace the creative director's judgment — it structures it

---

*Built from the Premium Homepage Design Skill methodology.*
