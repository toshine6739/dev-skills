# iOS Safari Audio Autoplay Unlock

**Category:** Audio & Real-time Communication

## Problem
iOS Safari blocks `AudioContext` creation and audio playback unless triggered directly by a user gesture. WebSocket-delivered audio arrives asynchronously and has no user gesture attached, so `.play()` and `AudioContext.resume()` are silently blocked.

## Solution
Create and resume the `AudioContext` inside a user gesture handler (e.g., a "Join" button click), then store the unlocked context in a ref. All subsequent audio chunks use that already-unlocked context and play without restriction.

## Implementation Pattern

```tsx
const audioCtxRef = useRef<AudioContext | null>(null);

// Called inside a user gesture (button onClick)
function joinSession() {
  // Unlock AudioContext on iOS during a gesture
  const ctx = new AudioContext();
  ctx.resume();                       // iOS requires explicit resume
  audioCtxRef.current = ctx;
  // ... rest of join logic
}

// Called when WebSocket delivers audio data
function playAudioChunk(arrayBuffer: ArrayBuffer) {
  const ctx = audioCtxRef.current;
  if (!ctx) return;                   // not unlocked yet — skip

  ctx.decodeAudioData(arrayBuffer, (buffer) => {
    const source = ctx.createBufferSource();
    source.buffer = buffer;
    source.connect(ctx.destination);
    source.start();
  });
}
```

## Key Rules
- `new AudioContext()` AND `.resume()` must both happen inside the gesture handler.
- Store the context in a `ref`, not state — avoids re-render issues and preserves identity.
- Check `audioCtxRef.current` before attempting playback; it will be null until the user joins.
- Do NOT create a new `AudioContext` per chunk — reuse the same unlocked instance.

## Applicable When
- Any web app that plays audio delivered from a server push (WebSocket, SSE, push notification).
- Video conferencing, voice chat, live audio streaming.

## Relay Translator Reference
- `src/app/session/[sessionId]/page.tsx` — `audioCtxRef`, `joinSession()`, `playAudioChunk()`
