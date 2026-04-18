# Two-Phase Pipeline Pattern

**Category:** Audio & Real-time Communication

## Problem
An AI pipeline has two stages where the first stage is cheap and fast (e.g., STT + translation) and the second is slow and expensive (e.g., TTS synthesis). Waiting for both before responding wastes time the user could spend reading.

## Solution
Split the pipeline into Phase 1 and Phase 2. Send the Phase 1 result to the client immediately, then send the Phase 2 result when ready. The client renders text from Phase 1 while audio from Phase 2 is still generating.

## Implementation Pattern

**Server (ws-handler.ts)**
```ts
// Phase 1: fast — transcribe + translate
const { transcript, translation } = await transcribeAndTranslate(audioBuffer, srcLang, tgtLang);

// Send text to all participants immediately
broadcast({ type: "transcript", text: transcript });
broadcast({ type: "translation", text: translation });

// Phase 2: slow — synthesize speech
const audioBuffer = await synthesizeSpeech(translation, tgtLang);
broadcast({ type: "audio", data: audioBuffer });
```

**Separate the two functions explicitly:**
```ts
export async function transcribeAndTranslate(input) { ... }   // Phase 1
export async function synthesizeSpeech(text, lang) { ... }    // Phase 2
```

## Key Rules
- Never `await` Phase 2 before sending Phase 1 results.
- If Phase 2 is optional (e.g., text-only mode), Phase 1 result is still fully useful.
- Instrument both phases separately for latency tracking.

## Applicable When
- Any pipeline where an intermediate result has independent user value.
- LLM streaming is another variant: stream tokens as they arrive instead of waiting for the full response.

## Relay Translator Reference
- `src/server/audio-pipeline.ts` — `transcribeAndTranslate()` and `synthesizeSpeech()`
- `src/server/ws-handler.ts` — sends transcript before TTS completes
