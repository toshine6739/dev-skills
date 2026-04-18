# `hue-rotate` for Icon Recoloring

**Category:** Theming

## Problem
An app has multiple color themes and a PNG icon/logo designed in one base color. Maintaining separate icon files per theme is tedious and bloats assets.

## Solution
Apply CSS `hue-rotate()` filter per theme using `[data-theme]` selectors. Since hue rotation is relative, calibrate each theme's rotation from the icon's base hue to the target primary hue.

## Implementation Pattern

**`globals.css`**
```css
/* Base: icon is designed in indigo (~240°) */
.app-logo {
  filter: hue-rotate(0deg) drop-shadow(0 4px 12px rgba(0,0,0,0.35));
}

/* Warm coral — primary is ~25° (orange). Rotate from 240° to 25° = -215° ≈ +145° */
[data-theme="warm-coral"] .app-logo {
  filter: hue-rotate(149deg) saturate(1.15) drop-shadow(0 4px 12px rgba(0,0,0,0.35));
}

/* Mint sky — primary is ~190° (cyan). Rotate from 240° to 190° = -50° */
[data-theme="mint-sky"] .app-logo {
  filter: hue-rotate(-51deg) saturate(1.1) drop-shadow(0 4px 12px rgba(0,0,0,0.35));
}

/* Lavender — primary is ~270° (purple). Rotate from 240° to 270° = +30° */
[data-theme="lavender-peach"] .app-logo {
  filter: hue-rotate(24deg) drop-shadow(0 4px 12px rgba(0,0,0,0.35));
}
```

**Usage in JSX**
```tsx
<img src="/logo.png" alt="App Logo" className="app-logo w-28 h-28 object-contain" />
```

## Calibration Guide
1. Find the base hue of the icon's dominant color (use a color picker — indigo ≈ 240°).
2. Find the target theme's primary hue (e.g., coral/orange ≈ 25°).
3. `rotation = targetHue - baseHue` (can be negative — CSS handles it).
4. Fine-tune `saturate()` if the rotated result looks washed out.

## Key Rules
- Icon must have transparent background — hue-rotate affects all colored pixels.
- Works best with icons that are mostly one color; multi-color icons will rotate all colors together.
- `drop-shadow()` is theme-neutral — use `rgba` not `var(--primary)` to keep the shadow visible on light themes.
- For binary (black/white) icons, use `brightness(0) invert(1)` instead to make them white, then color-match with `sepia() saturate() hue-rotate()`.

## Applicable When
- Single-color SVGs or PNGs that need to match a dynamic theme color.
- App logos, mode icons, tab bar icons.

## Relay Translator Reference
- `src/app/globals.css` — `.app-logo` and per-theme overrides
- `src/app/page.tsx` — `<img className="app-logo" />`
