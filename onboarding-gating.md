# Onboarding Flow Gating on Preferences

**Category:** Authentication & User Data

## Problem
New users need to complete setup steps (language, theme, etc.) before reaching the main UI. Returning users should skip completed steps. The flow must not flash the wrong screen while preferences load.

## Solution
Use a `step` state machine that starts at `"loading"`. After sign-in, fetch preferences and advance to the first incomplete step. Each step renders its own UI; the home screen only appears when all steps are done.

## Implementation Pattern

```tsx
type OnboardingStep = "loading" | "lang" | "theme" | "home";

const [step, setStep] = useState<OnboardingStep>("loading");

useEffect(() => {
  if (!session?.user) return;

  fetch("/api/user/preferences")
    .then((r) => r.json())
    .then(({ preferredLanguage, preferredTheme }) => {
      if (!preferredLanguage) { setStep("lang"); return; }
      if (!preferredTheme)    { setStep("theme"); return; }
      setStep("home");
    })
    .catch(() => setStep("home")); // fail open — don't block users
}, [session]);

// Render by step:
{step === "loading" && <Spinner />}
{step === "lang"    && <LanguageSetup onNext={() => setStep("theme")} />}
{step === "theme"   && <ThemeSetup onNext={() => setStep("home")} />}
{step === "home"    && <MainUI />}
```

**Saving a step and advancing:**
```ts
async function saveLanguage() {
  await fetch("/api/user/preferences", {
    method: "PATCH",
    body: JSON.stringify({ preferredLanguage: selectedLang }),
  });
  setStep("theme"); // advance regardless of success — fail open
}
```

## Key Rules
- Start at `"loading"`, not the first step — prevents flash of onboarding for returning users.
- Fail open on fetch error (`.catch(() => setStep("home"))`) — never strand a user in loading state.
- Each step saves its own preference independently via PATCH so partial progress is preserved.
- Steps are ordered; the check is sequential (`if !lang → if !theme → home`).

## Applicable When
- Any app with multi-step first-run setup (permissions, profile, preferences, tutorial).

## Relay Translator Reference
- `src/app/page.tsx` — `step` state, `useEffect` preference fetch, per-step render
- `src/app/api/user/preferences/route.ts` — PATCH handler
