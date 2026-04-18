# CSS Custom Property Theming

**Category:** Theming

## Problem
An app needs multiple visual themes (color schemes) that can be switched at runtime. Tailwind utility classes hardcode colors; a theme system needs one source of truth per color role.

## Solution
Define CSS custom properties (`--primary`, `--surface`, etc.) on `:root` for the default theme. Override them per theme with `[data-theme="x"]` selectors. Set `data-theme` on `<html>` at runtime. A `ThemeProvider` component reads the stored preference and applies it before first paint.

## Implementation Pattern

**`globals.css`**
```css
:root {
  --primary: #6366f1;       /* indigo — default theme */
  --surface: #0f172a;
  --text-primary: #f1f5f9;
}

[data-theme="warm-coral"] {
  --primary: #f97316;
  --surface: #1c0a00;
  --text-primary: #fef3c7;
}

[data-theme="mint-sky"] {
  --primary: #06b6d4;
  --surface: #021d26;
  --text-primary: #e0f7fa;
}
```

**`components/ThemeProvider.tsx`**
```tsx
"use client";
import { useEffect } from "react";
import { useSession } from "next-auth/react";

export default function ThemeProvider() {
  const { data: session } = useSession();

  useEffect(() => {
    if (!session?.user) return;
    fetch("/api/user/preferences")
      .then((r) => r.json())
      .then(({ preferredTheme }) => {
        if (preferredTheme) {
          document.documentElement.setAttribute("data-theme", preferredTheme);
        }
      });
  }, [session]);

  return null; // renders nothing
}
```

**`lib/themes.ts`** — single source of truth for available themes:
```ts
export const THEMES = [
  { id: "default",       name: "Indigo",  colors: { primary: "#6366f1" } },
  { id: "warm-coral",    name: "Coral",   colors: { primary: "#f97316" } },
  { id: "mint-sky",      name: "Mint",    colors: { primary: "#06b6d4" } },
  { id: "lavender-peach",name: "Lavender",colors: { primary: "#a855f7" } },
] as const;

export type ThemeId = typeof THEMES[number]["id"];
```

**Using a theme color in components:**
```tsx
// In inline style — reads current theme automatically
style={{ backgroundColor: "var(--primary)" }}
style={{ boxShadow: "0 4px 16px color-mix(in srgb, var(--primary) 40%, transparent)" }}

// In Tailwind — via CSS variable bridge in tailwind.config
// theme.extend.colors: { primary: "var(--primary)" }
// then: className="bg-primary"
```

## Key Rules
- `document.documentElement.setAttribute("data-theme", id)` — always set on `<html>`, never on a child element.
- Apply the saved theme in `ThemeProvider` on mount to avoid a flash of the default theme.
- When saving a new theme, update `data-theme` immediately in the UI before the API call returns.
- Keep `THEMES` array as the single registry — picker UI, CSS, and DB all reference it.

## Applicable When
- Any app with user-selectable color themes.
- Dark/light mode toggle is a simpler variant of the same pattern.

## Relay Translator Reference
- `src/lib/themes.ts`, `src/components/ThemeProvider.tsx`, `src/app/globals.css`
- `src/app/settings/page.tsx` — theme picker + immediate `data-theme` update on save
