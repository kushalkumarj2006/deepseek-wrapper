# Architecture

DeepSeek Wrapper is two pieces with no shared build: a static frontend and a stateless Node proxy.

```text
Browser (public/index.html)
   │  multipart POST /api/chat
   ▼
Node / Express (server/server.js)
   │  Authorization: Bearer <userToken>  +  smidV2 cookie
   │  PoW solved in a worker thread
   ▼
chat.deepseek.com (unofficial web API)
```

## Components

| File | Responsibility |
|---|---|
| `public/index.html` | UI, markdown rendering, SSE parsing, `localStorage` session state. |
| `server/server.js` | CORS, uploads, DeepSeek proxy, PoW queue, SSE re-streaming. |
| `server/pow.js` | DeepSeek's worker bundle, loaded in a `vm` sandbox that mimics a Web Worker. |
| `server/chunk8138.js` | Chunk loaded by `pow.js` via `importScripts`; contains the `onmessage` handler. |
| `server/sha3.wasm` | SHA3 implementation used to solve the challenge; served from disk. |

## Request lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant S as Server
    participant D as DeepSeek

    B->>S: POST /api/chat (prompt, sid, pid, files[])
    opt files attached
        S->>D: POST /api/v0/file/upload_file (+ PoW)
        D-->>S: { id, status }
        S->>D: GET /api/v0/file/fetch_files
        D-->>S: { status: "SUCCESS" }
    end
    opt no session yet
        S->>D: POST /api/v0/chat_session/create
        D-->>S: { chat_session.id }
        S-->>B: { sid }
    end
    S->>D: POST /api/v0/chat/create_pow_challenge
    D-->>S: { challenge }
    Note over S: Solve PoW in worker
    S->>D: POST /api/v0/chat/completion (+ X-Ds-Pow-Response)
    D-->>S: SSE fragments
    S-->>B: SSE { t }, { r }, { sid, pid }, { done }
```

The server keeps **no state** between requests. `session_id` and `parent_message_id` round-trip through the browser (`localStorage` keys `ds_sid` / `ds_pid`), so restarting the server is invisible to clients and two browsers get independent conversations.

## Streaming

DeepSeek streams JSON patches:

```jsonc
{ "p": "response/fragments", "o": "APPEND", "v": [{ "id": 2, "type": "THINK", "content": "..." }] }
{ "p": "response/fragments/-1/content", "o": "APPEND", "v": " more text" }
```

`streamCompletion()` in `server/server.js`:

1. Buffers bytes, splits SSE blocks, parses `event:` / `data:` lines.
2. Tracks fragments by id; `-1` means "append to the last fragment".
3. Forwards fragment content as `{ t }` for `THINK`, everything else as `{ r }`.
4. Emits `{ title }` when DeepSeek names the chat, `{ sid, pid }` from the `ready` event, then `{ done: 1 }`.

Response deltas are batched for ~60 ms before writing, which keeps SSE overhead low.

The frontend parses the same format with a `TextDecoder` + `\n\n` splitter, appends deltas, and re-renders the current bubble via `requestAnimationFrame` (markdown is re-rendered from the accumulated string).

## Thinking mode

As of late 2026, `thinking_enabled: true` can produce **only** `THINK` fragments — no `RESPONSE` fragment. When the stream ends with thinking text and no answer text, the UI promotes the thinking content to the visible answer instead of showing an empty bubble. This is a frontend fallback; the proxy still forwards exactly what DeepSeek sends.

## Proof of work

`/api/v0/chat/create_pow_challenge` returns a challenge. DeepSeek's worker (bundled as `pow.js` + `chunk8138.js` + `sha3.wasm`) solves it inside a `worker_threads` worker. The server runs the bundle in a `vm` context with Web Worker shims (`self`, `postMessage`, `importScripts`, `Response`) and a FIFO queue, since the worker handles one job at a time.

The PoW header must be generated per request (uploads and completion separately).

## Frontend state

| Key | Meaning |
|---|---|
| `ds_sid` | DeepSeek `chat_session_id` |
| `ds_pid` | Last `parent_message_id` |

On a 4xx from DeepSeek (except 429), the server emits `{ reset: 1 }`; the client clears both keys so the next message starts a fresh conversation.

`API_BASE` in `public/index.html`:

- `localhost` / `127.0.0.1` → `http://localhost:3000`
- everything else → `location.origin` (works for LAN, tunnels, Render)

## Design decisions

- **Stateless server** — simple horizontal scaling and no session store to protect.
- **Single origin by default** — the backend serves the UI, avoiding CORS and mixed-origin cookies.
- **No build step** — one HTML file, no bundler, no external runtime dependencies.
- **Credentials server-side only** — the browser never sees `userToken` or `smidV2`.
- **Fail visibly** — upstream errors are forwarded as `{ e }`; the frontend renders them as an error pill and resets stale sessions.

## Limits

- One DeepSeek account per deployment; all visitors share it.
- DeepSeek's API is unofficial; endpoints, headers, and fragment types may change.
- The PoW worker serializes solves, so heavy concurrency queues up.
