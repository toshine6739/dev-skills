# `color-mix` for Theme-Aware Shadows

**Category:** Theming

## Problem
UI elements (buttons, cards, FABs) need a glow or shadow that matches the active theme's primary color. Hardcoding `rgba(99,102,241,0.5)` (indigo) breaks when the user switches to a coral or mint theme.

## Solution
Use `color-mix(in srgb, var(--primary) X%, transparent)` as the shadow color. It reads the current CSS custom property at paint time, so the shadow automatically matches whatever theme is active.

## Implementation Pattern

**Tailwind inline style (most common)**
```tsx
<button
  style={{
    boxShadow: "0 4px 16px color-mix(in srgb, var(--primary) 50%, transparent)"
  }}
  className="bg-indigo-600 ..."
>
```

**Pure CSS**
```css
.fab {
  box-shadow: 0 4px 16px color-mix(in srgb, var(--primary) 50%, transparent);
}

.card:focus {
  outline: 2px solid color-mix(in srgb, var(--primary) 80%, transparent);
}
```

**Ring/outline variant**
```tsx
style={{
  boxShadow: selected
    ? `0 0 0 3px #fff, 0 0 0 5px color-mix(in srgb, var(--primary) 90%, transparent)`
    : "none"
}}
```

## Key Rules
- `color-mix` is supported in all modern browsers (Chrome 111+, Safari 16.2+, Firefox 113+). Check [caniuse](https://caniuse.com/mdn-css_types_color_color-mix) before using in projects requiring older support.
- The `in srgb` color space gives predictable results; `in oklch` gives perceptually uniform mixes but varies more across browsers.
- Mix percentage controls opacity: `50%` ≈ half-transparent glow, `80%` ≈ strong glow.
- Do not use `var(--primary)` directly in `box-shadow` without mixing — it produces a fully opaque shadow with no blur softness.

## Applicable When
- FABs, primary buttons, selected state indicators, focus rings — any element that should "glow" with the theme color.
- Theme color picker swatches (ring around selected swatch).

## Relay Translator Reference
- `src/components/FeedbackFab.tsx` — FAB button shadow
- `src/app/page.tsx` — theme picker swatch selected ring
