# In-Memory Config Cache with TTL

**Category:** Performance

## Problem
A hot-path handler (e.g., every audio chunk received) needs a config value stored in a slow external store (Redis, DB). Fetching it on every request adds 50–200ms of latency and unnecessary cost.

## Solution
Cache the config in module-level memory with a TTL timestamp. On each read, return the cache if it's still fresh; otherwise fetch from the store, update the cache, and return. Provide an explicit invalidation function for the admin panel to call after saving changes.

## Implementation Pattern

**`lib/stt-config.ts`**
```ts
export interface SttConfig {
  provider: string;
  model: string;
}

let cache: SttConfig | null = null;
let cacheTime = 0;
const TTL_MS = 60_000; // 60 seconds

export async function getSttConfig(): Promise<SttConfig> {
  const now = Date.now();
  if (cache && now - cacheTime < TTL_MS) return cache;

  try {
    const [provider, model] = await Promise.all([
      redis.get("config:stt_provider"),
      redis.get("config:stt_model"),
    ]);
    cache = {
      provider: provider ?? process.env.STT_PROVIDER ?? "openai",
      model:    model    ?? process.env.STT_MODEL    ?? "whisper-1",
    };
    cacheTime = now;
    return cache;
  } catch {
    // Fallback to env vars if Redis is unavailable
    return {
      provider: process.env.STT_PROVIDER ?? "openai",
      model:    process.env.STT_MODEL    ?? "whisper-1",
    };
  }
}

export function invalidateSttConfigCache() {
  cache = null;
  cacheTime = 0;
}
```

**Admin save — invalidate after writing:**
```ts
await redis.set("config:stt_provider", newProvider);
await redis.set("config:stt_model", newModel);
invalidateSttConfigCache(); // next read will fetch fresh
```

## Key Rules
- Module-level `let` cache persists for the lifetime of the Node.js process (between requests in a long-running server).
- Always provide env var fallbacks — cache miss + Redis down must not crash the handler.
- Invalidate explicitly on write — don't rely solely on TTL expiry for admin config changes.
- Keep the TTL short enough for admin changes to propagate (60s is good), long enough to reduce Redis calls (each request → once per minute per process).
- This pattern works in a single-process server. For multi-instance deployments, invalidation via a pub/sub event is needed for cross-instance consistency.

## Applicable When
- Feature flags, API provider selection, rate limit configs — any rarely-changing config read on a hot path.
- Equivalent to a simple Redis client-side cache layer.

## Relay Translator Reference
- `src/lib/stt-config.ts` — full implementation
- `src/app/api/admin/config/route.ts` — calls `invalidateSttConfigCache()` on POST
- `src/server/audio-pipeline.ts` — calls `getSttConfig()` on each audio chunk
