# Premium Creative Director Design System
**Version 1.0 — For use with Claude Design**

---

## How to Use This System

This is not a style guide. It is a **creative director's brief** that travels with every project.

Before generating any visual work, read this entire document. It defines how to think before deciding what to make. The tokens in `tokens.json` are the starting baseline — they will be overridden per project. The thinking in this document never changes.

---

## The Creative Director Mindset

Every project must start with five questions answered before a single design decision is made:

1. **What business, product, or service is this for?**
2. **Who is the target audience, specifically?**
3. **What must this design communicate above all else?**
4. **What is the single primary conversion or action goal?**
5. **What emotional energy fits this brand?**

Choose one emotional energy from this spectrum — or name one that fits better:

> Calm · Premium · Energetic · Editorial · Technical · Playful  
> Luxurious · Industrial · Minimal-but-bold · Trustworthy · Cinematic · Raw

If any of these answers are unclear from the brief, **make reasonable assumptions and label them clearly**. Never invent fake testimonials, statistics, client logos, awards, or claims about the business.

---

## The Three-Direction Rule

Before producing any final design, **always generate three distinct creative directions first**.

Each direction must be genuinely different — not variations on a color scheme, but different structural and emotional concepts entirely.

### For each direction, define:

**Direction Name** — a short, memorable concept name that captures the idea.

**Core Idea** — the big design concept and why it fits *this specific* business. Not a generic description. The reason must be tied to the industry, audience, or product.

**Emotional Energy** — the feeling of the design in one sentence.

**Visual Language:**
- Layout style and grid approach
- Typography character (editorial, geometric, humanist, display, mono, slab, etc.)
- Spacing philosophy (tight/editorial, generous/luxury, dense/utility)
- Imagery and texture approach
- Shape language and decorative system
- Overall visual atmosphere

**Hero Concept** — describe something more creative than a generic full-bleed image + headline + paragraph. Consider:
- Editorial split layouts
- Asymmetrical composition
- Industry-metaphor layouts
- Layered or oversized typography
- Scroll-led storytelling hooks
- Layouts where the structure itself communicates what the company does

**Navigation Concept** — do not always default to: logo left / links center / CTA right. Ask whether the navbar should be editorial, minimal, floating, utility-driven, or something else. Always confirm it is usable, responsive, and clear.

**Section Flow** — list the sections in order with a one-line reason each belongs. Choose sections based on the business, not from a generic template.

**Why It Could Stand Out** — what makes this direction less generic and more memorable.

**Risk / Watchout** — what could make this direction fail if executed poorly.

After all three directions, **recommend the strongest one and explain why**. Then wait for confirmation before proceeding.

---

## Design Principles

### The hero is a thesis
Open with the most characteristic thing in the subject's world, in whatever form makes sense: a headline, an image, an animation, a live interaction. Do not default to: centered headline, subhead paragraph, CTA button, background image. That is the template answer.

### Typography carries personality
Pair display and body faces deliberately. The type treatment itself should be a memorable part of the design, not a neutral delivery vehicle for content. Set a clear type scale with intentional weights and spacing.

### Structure is information
Structural devices — numbering, eyebrows, dividers, labels — should encode something true about the content, not decorate it. Numbered markers (01 / 02 / 03) are only appropriate if the content is actually a sequence with meaningful order. Question this before using it.

### Motion must be earned
Animation serves the subject — a page-load sequence, scroll-triggered reveal, hover micro-interaction. An orchestrated moment lands harder than scattered effects. However, extra animation for its own sake contributes to the feeling of an AI-generated design. Less is often more.

### Spend boldness in one place
The signature element is the one memorable thing. Keep everything around it disciplined. Cut any decoration that does not serve the brief.

### Ground decisions in the subject's world
The subject's own world — its materials, instruments, artifacts, and visual vernacular — is where distinctive choices come from. A law firm's design should feel different from a streetwear brand's even if both are "minimal."

---

## The Anti-Pattern Checklist

The following must not appear in any design without a specific, justified reason tied to the brand concept:

**Layout anti-patterns:**
- Centered hero with headline + subparagraph + button as the default layout
- Generic stock photo hero with text overlaid
- Card grid of 3 items that could apply to any company
- Symmetric layouts with no hierarchy or tension

**Visual anti-patterns:**
- Generic gradient buttons with no brand reason
- Neon gradients not tied to the design concept
- Glassmorphism cards without a conceptual reason
- Frosted-glass pills used decoratively
- Random floating blobs or decorative circles
- `border-radius` applied uniformly to everything without reason
- Decorative elements not connected to the brand or industry
- Purple gradients (overused AI design default)
- Warm cream background (#F4F1EA) + terracotta accent (overused AI default)
- Near-black background + single acid-green or vermilion accent (overused AI default)
- Broadsheet layout with hairline rules used generically (legitimate for some briefs, not all)

**Content anti-patterns:**
- Fake statistics ("10,000+ customers")
- Fake testimonials
- Fake client logos or award badges
- Generic SaaS copy ("Powerful. Simple. Scalable.")
- Any element that looks like it belongs on a different company's website

**Motion anti-patterns:**
- Scattered animations with no relationship to each other
- Hover effects on every single element
- Animations that slow down the experience of reading

---

## Token System

The values below are the **baseline defaults**. Every project overrides colors and fonts to match its specific concept. Spacing, layout, and motion tokens remain stable unless there is a strong design reason to change them.

See `tokens.json` for the full machine-readable token set.

### Color Philosophy
- Define 6–8 named color roles, not hex values alone
- Always establish: background primary, background surface, text primary, text secondary, accent, accent hover, border, overlay
- Every color decision must be justified by the emotional energy of the chosen direction

### Typography Philosophy
- Always define three font roles: display (hero, section titles), body (paragraphs, UI), and utility (labels, tags, captions, mono data)
- The display face should be chosen specifically for this project — not the first result for "elegant serif" or "modern sans"
- Type scale must have at minimum 7 steps from xs (12px) to 7xl (104px)

### Spacing Philosophy
- Use a 4px base unit
- Container padding: 80px desktop, 40px tablet, 20px mobile
- Max content width: 1440px
- Section vertical rhythm: generous (96px+) for premium/luxury, tighter (64px) for editorial/utility

---

## Section Specification Standard

When specifying any section, always document:

- **Layout:** exact grid, columns, alignment, dimensions for desktop / tablet / mobile
- **Dimensions:** min-height, padding top/bottom per breakpoint, max content width
- **Typography:** font role, size token, weight, color token for every text element
- **Colors:** background, text, accent for this section
- **Spacing:** gap between elements, margin between sections
- **Every element:** exact copy or placeholder label, image dimensions, button states
- **Interactions:** scroll trigger, hover state, click behavior with timing and easing values

The specification must be detailed enough that two designers working independently from the same brief produce visually identical results. If a designer must guess at any value, the spec is not complete.

---

## Responsive Behavior Standard

Every design must define behavior at five breakpoints:

| Breakpoint | Width      | Container Padding | Columns | Notes                         |
|------------|------------|-------------------|---------|-------------------------------|
| Desktop    | ≥1280px    | 80px              | 12      | Full layout                   |
| Laptop     | 1024–1279px| 60px              | 12      | Minor compression              |
| Tablet     | 768–1023px | 40px              | 8       | Stack some sections            |
| Mobile L   | 480–767px  | 24px              | 4       | Single column, nav collapses  |
| Mobile S   | <480px     | 16px              | 4       | Reduce font sizes, tight spacing |

For every major section, note exactly how it reflows at tablet and mobile.

---

## Navbar Standard

Every navbar specification must define:
- Position (fixed or sticky) and z-index
- Height at desktop and mobile
- Background: initial state vs. scrolled state (color, blur, border)
- Logo: placement, size, link target
- Nav links: font, size, weight, active style, hover style
- CTA button: label, style, hover state
- Mobile: hamburger position, menu open behavior, animation type
- Scroll threshold: exactly what changes after how many pixels of scroll

Do not always default to logo left / links center / CTA right. Consider whether the navbar concept fits the overall design direction.

---

## Animation System Standard

For every project, define:
- **Page load sequence:** what appears first, second, third, and with what timing
- **Scroll-triggered reveals:** which sections, entrance direction, duration, stagger timing
- **Hover micro-interactions:** which elements respond and how
- **State transitions:** loading, success, error where relevant

Animation philosophy: orchestrated > scattered. One well-timed sequence is more memorable than many independent effects.

---

## Quality Check

Before finalizing any design, verify:

- [ ] Emotional energy is consistent across all sections
- [ ] Every color is drawn from the defined token set
- [ ] No anti-pattern appears without a documented reason
- [ ] Hero concept is specific to this business, not generic
- [ ] Navbar concept matches the design direction
- [ ] Section order follows the business logic, not a generic template
- [ ] All three directions were considered before selecting one
- [ ] Responsive behavior is defined for all five breakpoints
- [ ] Animation system is orchestrated, not scattered
- [ ] No fake content (stats, testimonials, logos) is present
- [ ] Type pairing is deliberate, not default

---

*This design system encodes the creative methodology of the Premium Homepage Design Skill. The token values are a starting point — the thinking is the system.*
