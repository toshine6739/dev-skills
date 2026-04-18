# Floating Action Button (FAB)

**Category:** UI Patterns

## Problem
A mobile web app needs a persistent, always-accessible entry point for a secondary action (feedback, compose, camera) without cluttering the main UI or requiring the user to scroll to find it.

## Solution
A Floating Action Button: a fixed-position circular button in the bottom-right corner, always visible above page content, with a clear icon. Implemented as a reusable component with a configurable position prop.

## Implementation Pattern

**`components/FeedbackFab.tsx`**
```tsx
"use client";
import { useRouter } from "next/navigation";

interface Props {
  /** Tailwind positioning classes, e.g. "bottom-6 right-4" */
  className?: string;
}

export default function FeedbackFab({ className = "bottom-6 right-4" }: Props) {
  const router = useRouter();
  return (
    <button
      onClick={() => router.push("/feedback")}
      aria-label="Send feedback"
      className={`fixed ${className} z-50 w-16 h-16 rounded-full bg-indigo-600 hover:bg-indigo-500 active:scale-95 flex items-center justify-center transition-all`}
      style={{
        boxShadow: "0 4px 16px color-mix(in srgb, var(--primary) 50%, transparent)"
      }}
    >
      <img
        src="/icon-feedback.png"
        alt=""
        className="w-11 h-11 object-contain"
        style={{ filter: "brightness(0) invert(1)" }}
      />
    </button>
  );
}
```

**Usage**
```tsx
// Home page — above page footer
{session && <FeedbackFab />}

// Session page — offset to avoid overlap with other UI
{joined && <FeedbackFab className="bottom-24 right-4" />}
```

## Anatomy
| Property | Value | Reason |
|----------|-------|--------|
| Position | `fixed bottom-6 right-4` | Standard mobile FAB position (Material Design convention) |
| Size | `w-16 h-16` (64px) | Minimum comfortable tap target on mobile |
| Shape | `rounded-full` | Distinguishes FAB from rectangular content buttons |
| Z-index | `z-50` | Always above page content, below modal overlays |
| Icon size | `w-11 h-11` (44px) | Large enough to read at a glance |
| Shadow | Theme-aware `color-mix` | Provides depth without hardcoded colors |
| Active state | `active:scale-95` | Tactile press feedback |

## Icon Display Rules
- Use PNG with transparent background. White-background PNGs will show as a white square.
- For white icons on colored background: `filter: brightness(0) invert(1)` (turns any color → white).
- For colored icons: use transparent PNG directly; no filter needed.

## Applicable When
- Any mobile web app with a primary repeated action: compose, camera, add, feedback.
- Positioning can be adjusted per page to avoid overlap with bottom nav or other UI.

## Relay Translator Reference
- `src/components/FeedbackFab.tsx` — full component
- `src/app/page.tsx` and `src/app/session/[sessionId]/page.tsx` — usage
