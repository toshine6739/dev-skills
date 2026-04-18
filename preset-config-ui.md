# Preset-Based Config UI

**Category:** Admin & Observability

## Problem
An admin panel needs to let operators configure a technical option (API provider, model, feature flag) that has a small set of well-known valid values. A raw text input is error-prone; a simple dropdown hides the context (cost, speed tradeoffs) that guides the choice.

## Solution
Define named presets as a typed record. Render them as card buttons with visible labels and metadata. Selecting a preset fills in all related fields automatically. The operator can still inspect or override individual fields if needed.

## Implementation Pattern

**Define presets**
```ts
const STT_PRESETS: Record<string, { provider: string; model: string; label: string; note: string }> = {
  openai_whisper: {
    provider: "openai",
    model: "whisper-1",
    label: "OpenAI Whisper",
    note: "$0.006/min — reliable, moderate latency",
  },
  groq_turbo: {
    provider: "groq",
    model: "whisper-large-v3-turbo",
    label: "Groq Whisper Turbo",
    note: "$0.04/hr — fastest, ~200ms",
  },
  groq_large: {
    provider: "groq",
    model: "whisper-large-v3",
    label: "Groq Whisper Large",
    note: "$0.11/hr — most accurate",
  },
};
```

**Render preset buttons**
```tsx
<div className="flex flex-col gap-2">
  {Object.entries(STT_PRESETS).map(([key, preset]) => {
    const selected = sttProvider === preset.provider && sttModel === preset.model;
    return (
      <button
        key={key}
        onClick={() => { setSttProvider(preset.provider); setSttModel(preset.model); }}
        className={`text-left px-4 py-3 rounded-xl border transition-colors ${
          selected
            ? "border-indigo-500 bg-indigo-950 text-indigo-300"
            : "border-slate-700 bg-slate-800 text-slate-300 hover:border-slate-500"
        }`}
      >
        <p className="font-medium text-sm">{preset.label}</p>
        <p className="text-xs text-slate-500 mt-0.5">{preset.note}</p>
      </button>
    );
  })}
</div>

{/* Optional: show current raw values for transparency */}
<p className="text-xs text-slate-600">
  Provider: {sttProvider} / Model: {sttModel}
</p>
```

## Key Rules
- The `note` field is important — it gives the operator the context to make the right choice (cost, speed, accuracy).
- Derive `selected` state from the actual field values, not the preset key — stays correct if someone manually changes fields.
- If you allow free-text override, show the raw values below the preset buttons so the operator can verify what will be saved.
- Save the underlying field values (provider, model), not the preset key — presets are UI-only.

## Applicable When
- API provider selection (OpenAI vs Groq vs Anthropic).
- Model selection within a provider.
- Feature flag presets ("safe / balanced / aggressive").
- Any config with ≤10 well-known options where context helps the operator choose.

## Relay Translator Reference
- `src/app/admin/AdminPanel.tsx` — `STT_PRESETS`, preset button rendering, STT Settings section
- `src/app/api/admin/config/route.ts` — saves `sttProvider` and `sttModel` to Redis
