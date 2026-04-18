# Server-Side Pipeline Timing Logs

**Category:** Admin & Observability

## Problem
A multi-step async pipeline (STT → translation → TTS) has unknown bottlenecks. Without instrumentation you can't tell which step is slow, and adding a full observability platform is overkill for early-stage development.

## Solution
`Date.now()` deltas at the boundary of each step, logged as `[pipeline] label: Xms`. No libraries, no infrastructure — readable directly in `fly logs`, `docker logs`, or any stdout-aggregating log viewer.

## Implementation Pattern

```ts
export async function processAudio(audioBuffer: Buffer, srcLang: string, tgtLang: string) {
  const t0 = Date.now();

  // --- Phase 1: STT ---
  const transcript = await runSTT(audioBuffer, srcLang);
  const t1 = Date.now();
  console.log(`[pipeline] stt (${provider}/${model}): ${t1 - t0}ms`);

  // --- Phase 2: Translation ---
  const translation = await translateText(transcript, srcLang, tgtLang);
  const t2 = Date.now();
  console.log(`[pipeline] translation: ${t2 - t1}ms`);
  console.log(`[pipeline] phase1 total: ${t2 - t0}ms`);

  // --- Phase 3: TTS ---
  const audio = await synthesizeSpeech(translation, tgtLang);
  const t3 = Date.now();
  console.log(`[pipeline] tts: ${t3 - t2}ms`);
  console.log(`[pipeline] end-to-end: ${t3 - t0}ms`);

  return audio;
}
```

**Optional: include client-to-server network latency**
```ts
// Client sends timestamp in the WebSocket message
const clientSendTime = msg.clientSendTime ?? Date.now();
const networkLatency = Date.now() - clientSendTime;
console.log(`[pipeline] network+queue: ${networkLatency}ms`);
```

## Reading the Logs

```bash
# Live
fly logs -a relay-translator | grep '\[pipeline\]'

# Docker
docker logs <container> 2>&1 | grep '\[pipeline\]'
```

Sample output:
```
[pipeline] network+queue: 45ms
[pipeline] stt (groq/whisper-large-v3-turbo): 312ms
[pipeline] translation: 180ms
[pipeline] phase1 total: 492ms
[pipeline] tts: 740ms
[pipeline] end-to-end: 1232ms
```

## Key Rules
- Log at the **end** of each step with the delta from the **step start** (not pipeline start) — makes per-step time directly readable without arithmetic.
- Include the provider/model name in the STT log — makes A/B comparison between providers trivial.
- Use a consistent prefix (`[pipeline]`) so you can `grep` it out of noisy logs.
- Phase total logs (e.g., `phase1 total`) make it easy to see the user-visible latency milestones.
- Remove or gate behind `NODE_ENV !== "production"` if log volume becomes expensive.

## Applicable When
- Any multi-step async server pipeline: LLM chains, image processing, data ingestion.
- Useful during development and early production; replace with a proper APM (Datadog, Sentry) when scale demands it.

## Relay Translator Reference
- `src/server/audio-pipeline.ts` — full timing instrumentation across STT, translation, TTS
- `src/server/ws-handler.ts` — `clientSendTime` capture for network latency
