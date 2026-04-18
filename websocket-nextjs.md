# WebSocket + Next.js Coexistence

**Category:** Audio & Real-time Communication

## Problem
Next.js App Router owns the HTTP server. Adding a raw `ws` WebSocket server requires sharing that server without conflicting with Next.js routing, middleware, or the service worker fetch handler.

## Solution
Attach the `ws` server to the same underlying `http.Server` used by Next.js by hooking into the `upgrade` event. Route only WebSocket-path requests to the ws handler; pass everything else through.

## Implementation Pattern

**server.ts (custom Next.js server)**
```ts
import { createServer } from "http";
import next from "next";
import { WebSocketServer } from "ws";
import { handleUpgrade } from "./src/server/ws-handler";

const app = next({ dev: process.env.NODE_ENV !== "production" });
const handle = app.getRequestHandler();

app.prepare().then(() => {
  const server = createServer((req, res) => handle(req, res));

  server.on("upgrade", (req, socket, head) => {
    if (req.url?.startsWith("/ws")) {
      wss.handleUpgrade(req, socket, head, (ws) => {
        wss.emit("connection", ws, req);
      });
    } else {
      socket.destroy(); // reject non-ws upgrades
    }
  });

  server.listen(3000);
});
```

**Service Worker — exclude WS paths from fetch interception:**
```ts
self.addEventListener("fetch", (event) => {
  const url = new URL(event.request.url);
  // Never intercept WebSocket upgrade requests
  if (url.pathname.startsWith("/ws")) return;
  // ... cache logic
});
```

## Key Rules
- The SW fetch handler must not intercept `/ws` paths or upgrades will break silently on iOS Safari.
- Keep WS path distinct (e.g., `/ws`) so routing is unambiguous.
- `socket.destroy()` on unrecognized upgrades prevents hanging connections.

## Applicable When
- Any Next.js app needing a persistent bidirectional channel (chat, live data, audio streaming).

## Relay Translator Reference
- `server.ts` — custom server with upgrade handler
- `src/server/ws-handler.ts` — WebSocket connection logic
- `public/sw.js` — service worker with WS exclusion
