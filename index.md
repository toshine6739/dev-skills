# Reusable Skills Index

**Repository:** https://github.com/toshine6739/dev-skills
**Raw base URL:** https://raw.githubusercontent.com/toshine6739/dev-skills/main/

Skills extracted from real projects, applicable broadly to Next.js / AI service projects. Each file contains: Problem → Solution → Implementation Pattern → Key Rules → Applicable When.

---

## Audio & Real-time Communication

| Skill | File | One-line summary |
|-------|------|-----------------|
| Two-phase pipeline | [two-phase-pipeline.md](two-phase-pipeline.md) | Send cheap result first, follow up with expensive result |
| WebSocket + Next.js coexistence | [websocket-nextjs.md](websocket-nextjs.md) | Run raw `ws` server alongside App Router without interference |
| iOS Safari audio autoplay unlock | [ios-audio-autoplay.md](ios-audio-autoplay.md) | Unlock AudioContext on first user gesture, replay on incoming chunks |

## Authentication & User Data

| Skill | File | One-line summary |
|-------|------|-----------------|
| NextAuth Google OAuth with JWT | [nextauth-google-jwt.md](nextauth-google-jwt.md) | Minimal Google sign-in, `googleId` from token, no DB for auth |
| Onboarding flow gating on preferences | [onboarding-gating.md](onboarding-gating.md) | Fetch prefs after sign-in, route to first incomplete step |

## Theming

| Skill | File | One-line summary |
|-------|------|-----------------|
| CSS custom property theming | [css-theme-system.md](css-theme-system.md) | `[data-theme]` on `<html>`, ThemeProvider, zero JS for color switches |
| `hue-rotate` for icon recoloring | [hue-rotate-icon.md](hue-rotate-icon.md) | Recolor a single PNG to match any theme without multiple assets |
| `color-mix` for theme-aware shadows | [color-mix-shadow.md](color-mix-shadow.md) | Theme-aware glow/shadow with no hardcoded colors |

## Email & Notifications

| Skill | File | One-line summary |
|-------|------|-----------------|
| Resend dual-email pattern | [resend-dual-email.md](resend-dual-email.md) | User ACK + admin alert fired in `Promise.all`, never blocks main flow |

## Performance

| Skill | File | One-line summary |
|-------|------|-----------------|
| In-memory config cache with TTL | [inmemory-ttl-cache.md](inmemory-ttl-cache.md) | 60s cache over slow store reads, invalidated explicitly on save |
| Fire-and-forget async writes | [fire-and-forget.md](fire-and-forget.md) | `.then().catch()` pattern for non-critical writes that must not add latency |

## UI Patterns

| Skill | File | One-line summary |
|-------|------|-----------------|
| Floating Action Button (FAB) | [floating-action-button.md](floating-action-button.md) | Fixed bottom-right entry point for secondary mobile actions |
| Fixed top bar with content offset | [fixed-top-bar.md](fixed-top-bar.md) | Avoid content sliding under fixed header without JS |
| PNG transparency stripping | [png-transparency.md](png-transparency.md) | Python PIL one-liner to remove white backgrounds from opaque PNGs |

## Admin & Observability

| Skill | File | One-line summary |
|-------|------|-----------------|
| Preset-based config UI | [preset-config-ui.md](preset-config-ui.md) | Named presets for admin config with optional field override |
| Server-side pipeline timing logs | [pipeline-timing-logs.md](pipeline-timing-logs.md) | `Date.now()` deltas per phase, readable in production logs |
