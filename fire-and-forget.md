# Fire-and-Forget Async Writes

**Category:** Performance

## Problem
A request handler needs to log, index, or record data in an external store (Redis, DB, analytics), but these writes are non-critical — the response should not wait for them. Sequential `await` calls for logging add hundreds of milliseconds to every response.

## Solution
Start the async operation without `await`. Attach `.catch()` to suppress unhandled promise rejection warnings and log the error. The handler continues and responds immediately.

## Implementation Pattern

**Single fire-and-forget**
```ts
// DON'T:
await redis.lpush("session:messages", JSON.stringify(entry)); // adds ~100ms

// DO:
redis.lpush("session:messages", JSON.stringify(entry))
  .catch((err) => console.error("[redis] lpush failed", err));
```

**Multiple independent writes in parallel, none blocking response**
```ts
// All three start simultaneously, none delays the response
redis.lpush(keys.sessionMessages(sessionId), JSON.stringify(logEntry))
  .catch(() => {});
redis.hset(keys.session(sessionId), { lastActivity: Date.now() })
  .catch(() => {});
analytics.track("audio_processed", { sessionId, duration })
  .catch(() => {});

return Response.json({ ok: true }); // returns before any write completes
```

**With `Promise.all` for grouped fire-and-forget**
```ts
Promise.all([
  redis.lpush("log", entry),
  redis.sadd("index", id),
]).catch((err) => console.error("[redis] index write failed", err));
// no await — continues immediately
```

## Key Rules
- Always attach `.catch()` — a bare unawaited promise that rejects causes an `UnhandledPromiseRejection` warning (or crash in Node with `--unhandled-rejections=throw`).
- Only use for truly non-critical writes — if the data is load-bearing for the response, await it.
- For grouped operations that must all succeed together, use a transaction or accept partial failure; `Promise.all` without await means you won't know which failed.
- In serverless environments (Vercel, Cloudflare Workers), unawaited promises may not complete before the function exits — this pattern is safe only in long-running processes.

## Applicable When
- Audit logging, activity feeds, analytics, search indexing.
- Any write where the user doesn't need confirmation and data loss is acceptable.

## Relay Translator Reference
- `src/server/ws-handler.ts` — Redis session logging after audio processing
- `src/app/api/feedback/route.ts` — email sends after DB write
