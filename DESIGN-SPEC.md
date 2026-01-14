# Design Spec — Cortex + Prefrontal

**Principle:** Two apps, one system. Cortex is calm. Prefrontal is focused. Both feel like they belong together.

---

## Contexts

| App | Device | Distance | Mode |
|-----|--------|----------|------|
| Cortex | 32" monitor, iPad, Apple TV | 6-10 feet (sofa) | Glanceable, ambient |
| Prefrontal | MacBook, iPhone | 1-2 feet (desk/hand) | Focused, interactive |

---

## Color Tokens

| Token | Cortex | Prefrontal | Usage |
|-------|--------|------------|-------|
| `--bg` | `#000000` | `#111111` | Page background |
| `--bg-surface` | `#0a0a0a` | `#1a1a1a` | Cards, elevated surfaces |
| `--text` | `#ffffff` | `#f5f5f5` | Primary text |
| `--text-muted` | `#6b7280` | `#9ca3af` | Secondary text, labels |
| `--accent` | `#3b82f6` | `#60a5fa` | Interactive elements, links |
| `--success` | `#22c55e` | `#22c55e` | Completions, confirmations |
| `--danger` | `#ef4444` | `#ef4444` | Destructive actions |

**Why different?** Cortex needs maximum contrast for distance. Prefrontal can be softer since you're close.

---

## Typography

### Cortex (Distance Viewing)

| Element | Size | Weight | Notes |
|---------|------|--------|-------|
| Time | `12vw` | 300 | Hero element, viewport-scaled |
| Date | `2vw` | 400 | Secondary, still readable from sofa |
| Capacity | `1.5vw` | 400 | Subtle but visible |
| Calendar event | `1.8vw` | 400 | Time + title on one line |
| Task | `1.5vw` | 400 | Max 7 visible |

### Prefrontal (Close Viewing)

| Element | Size | Weight | Notes |
|---------|------|--------|-------|
| Page title | `24px` | 300 | "Prefrontal" |
| Section header | `12px` | 500 | Uppercase, tracking-wider |
| Task text | `18px` | 400 | Comfortable reading |
| Secondary text | `14px` | 400 | Dates, hints, reasons |
| Button text | `16px` | 500 | Clear CTAs |

**Font stack:** `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`

---

## Spacing

Base unit: `4px`

| Name | Value | Usage |
|------|-------|-------|
| `xs` | `4px` | Tight gaps |
| `sm` | `8px` | Icon margins, inline spacing |
| `md` | `16px` | Standard padding |
| `lg` | `24px` | Section gaps |
| `xl` | `32px` | Major sections |
| `2xl` | `48px` | Page margins |

### Prefrontal-specific
- Container max-width: `640px` (2xl) for focused reading
- Touch targets: minimum `44px` height
- List item padding: `16px` vertical

---

## Components

### Buttons

**Primary (Prefrontal only)**
- Background: `--accent`
- Text: white
- Padding: `12px 16px`
- Border radius: `8px`
- Full width on mobile

**Ghost/Text**
- Background: transparent
- Text: `--accent`
- Hover: `--accent` at 10% opacity background

### Checkboxes (Prefrontal)
- Size: `20px × 20px` (larger than default)
- Border: `2px solid var(--text-muted)`
- Checked: `--accent` fill
- Border radius: `4px`

### Task Items

**Cortex**
- Single line, truncate if needed
- Anchor indicator: `📌` prefix
- No interaction affordances visible

**Prefrontal**
- Multi-line allowed
- Secondary text below (reason, date)
- Clear tap/click targets
- Hover states on interactive elements

### Cards/Surfaces (Prefrontal)
- Background: `--bg-surface`
- Border radius: `8px`
- Padding: `16px`
- No borders, use elevation via background

---

## Interaction States

| State | Cortex | Prefrontal |
|-------|--------|------------|
| Hover | None (no mouse expected) | Subtle highlight |
| Active/Pressed | Tap feedback only | Background darken |
| Focus | Not applicable | Blue ring for a11y |
| Disabled | N/A | 50% opacity, no pointer |

---

## Motion

**Cortex:** No animation. Static, calm, predictable.

**Prefrontal:** Minimal transitions only.
- Tab switches: none (instant)
- Checkbox: instant state change
- Button hover: `150ms` ease
- Toast/alerts: `200ms` fade

---

## Responsive Behavior

### Cortex
- Scales with viewport (`vw` units)
- Same layout on all screen sizes
- No breakpoints needed

### Prefrontal
- Mobile-first
- Single column always
- Container centered with max-width
- Bottom-fixed button on mobile

---

## Dark Mode

Both apps are dark-only. No light mode planned.

**Rationale:** Cortex is an ambient display (light mode would be harsh). Prefrontal matches for system coherence.

---

## Accessibility

- Minimum contrast ratio: 4.5:1 for body text
- Touch targets: 44px minimum
- Focus indicators: visible on all interactive elements
- No color-only indicators (always pair with icon or text)

---

## Implementation Notes

### Tailwind Config (shared)

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        bg: {
          DEFAULT: 'var(--bg)',
          surface: 'var(--bg-surface)',
        },
        text: {
          DEFAULT: 'var(--text)',
          muted: 'var(--text-muted)',
        },
        accent: 'var(--accent)',
        success: 'var(--success)',
        danger: 'var(--danger)',
      },
    },
  },
}
```

### CSS Variables (per app)

```css
/* Cortex */
:root {
  --bg: #000000;
  --bg-surface: #0a0a0a;
  --text: #ffffff;
  --text-muted: #6b7280;
  --accent: #3b82f6;
  --success: #22c55e;
  --danger: #ef4444;
}

/* Prefrontal */
:root {
  --bg: #111111;
  --bg-surface: #1a1a1a;
  --text: #f5f5f5;
  --text-muted: #9ca3af;
  --accent: #60a5fa;
  --success: #22c55e;
  --danger: #ef4444;
}
```

---

*Last updated: 2026-01-13*
