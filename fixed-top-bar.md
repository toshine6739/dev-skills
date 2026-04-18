# Fixed Top Bar with Content Offset

**Category:** UI Patterns

## Problem
A mobile web app needs a persistent header (user info, navigation, settings) that stays visible while the user scrolls. Content behind the fixed bar is obscured unless the page body is offset downward.

## Solution
Apply `fixed top-0 left-0 right-0` to the header bar and add a `pt-[height]` top padding to the scrollable content container. Calculate the padding from the bar's actual height (typically 56–64px; `pt-16` = 64px or `pt-14` = 56px in Tailwind).

## Implementation Pattern

```tsx
<main className="min-h-screen flex flex-col items-center px-6 pb-32">

  {/* Fixed top bar */}
  {session && (
    <div className="fixed top-0 left-0 right-0 z-40
                    flex items-center justify-between
                    px-4 py-3
                    bg-slate-900 border-b border-slate-800">
      {/* Left: user avatar + name */}
      <div className="flex items-center gap-3">
        <img src={session.user.image} className="w-9 h-9 rounded-full" />
        <div>
          <p className="text-sm font-medium text-slate-200">{session.user.name}</p>
          <p className="text-xs text-slate-500">{session.user.email}</p>
        </div>
      </div>

      {/* Right: actions */}
      <div className="flex items-center gap-4">
        <button onClick={() => router.push("/settings")} aria-label="Settings"
          className="text-slate-400 hover:text-slate-100 text-2xl transition-colors">
          ⚙
        </button>
        <button onClick={() => signOut()}
          className="text-xs text-slate-500 hover:text-slate-300 transition-colors">
          Sign out
        </button>
      </div>
    </div>
  )}

  {/* Content — offset to clear the fixed bar */}
  <div className={`w-full max-w-sm flex flex-col gap-8
                   ${session ? "pt-24" : "justify-center min-h-screen"}`}>
    {/* page content */}
  </div>

</main>
```

## Key Rules
- Use `z-40` on the bar — above page content but below modals/drawers (`z-50`).
- The top padding (`pt-24` = 96px) must be ≥ bar height. Measure: `py-3` (24px) + `w-9` avatar (36px) = ~60px actual; `pt-16` (64px) is usually enough, `pt-24` adds breathing room.
- When signed out, the bar is hidden and `justify-center min-h-screen` centers the login UI instead.
- Add `border-b border-slate-800` to visually separate the bar from the content below.
- On mobile, avoid placing tap targets at the very top edge — iOS home indicator and notch require at least 8–12px of safe area (`pt-safe` or `env(safe-area-inset-top)`).

## Applicable When
- Any page with a persistent user context bar, app navigation, or header actions.
- Conditionally shown based on auth state (hidden when signed out).

## Relay Translator Reference
- `src/app/page.tsx` — fixed top bar with avatar, settings button, sign out
