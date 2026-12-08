# DeepSeek Wrapper

A small, self-hosted web client for DeepSeek. The Node backend wraps DeepSeek's unofficial web API — authentication, sessions, proof-of-work, uploads, and streaming — while the frontend is a single static HTML file with no build step and no external dependencies.

> **Unofficial.** This project is not affiliated with DeepSeek. The endpoints it uses are reverse-engineered and can change without notice.

![DeepSeek Wrapper running on mobile](docs/assets/screenshot.png)

## Features

- **One chat per browser** — the backend is stateless; conversations live in `localStorage`.
- **No login screen** — DeepSeek credentials stay in server environment variables, never in the client.
- **Streaming replies** — server-sent events with batched deltas.
- **Markdown rendering** — headings, lists, quotes, code blocks, links, bold/italic.
- **Think + Search toggles** — mapped to DeepSeek's completion flags.
- **File & image uploads** — routed through DeepSeek's vision pipeline (up to 6 files, 25 MB each).
- **Proof-of-work solved server-side** in a worker thread using DeepSeek's own WASM.
- **Responsive UI** — light/dark themes, mobile-first layout, safe-area support.

## Project structure

```text
.
├── public/
│   └── index.html          # single-file frontend
├── server/
│   ├── server.js           # Express proxy, SSE parser, uploads
│   ├── pow.js              # DeepSeek PoW worker bundle
│   ├── chunk8138.js        # worker chunk loaded via importScripts
│   ├── sha3.wasm           # SHA3 WASM used by the PoW
│   ├── package.json
│   ├── package-lock.json
│   └── .env.example
├── docs/
│   ├── SETUP.md            # step-by-step setup & deployment
│   ├── ARCHITECTURE.md     # request flow and internals
│   └── assets/screenshot.png
├── .editorconfig
├── .nvmrc
├── .gitignore
├── LICENSE
├── SECURITY.md
└── README.md
```

## Quick start

Requires **Node.js 18.17+**.

```bash
git clone https://github.com/kushalkumarj2006/deepseek-wrapper.git
cd deepseek-wrapper/server
cp .env.example .env
# fill in DS_USER_TOKEN and DS_SMID_V2 — see docs/SETUP.md
npm ci
npm start
```

Open <http://localhost:3000>. The server serves both the UI and the API.

> A `userToken` and `smidV2` cookie from a logged-in `chat.deepseek.com` session are required. Extraction takes under a minute on desktop or mobile — see [docs/SETUP.md](docs/SETUP.md#1-get-deepseek-credentials).

## Configuration

Environment variables live in `server/.env`:

| Name | Required | Default | Notes |
|---|---|---|---|
| `DS_USER_TOKEN` | yes | — | `userToken` value from `chat.deepseek.com`. |
| `DS_SMID_V2` | yes | — | `smidV2` cookie from the same session. |
| `PORT` | no | `3000` | HTTP port. |
| `DEBUG` | no | `0` | `1` for verbose DeepSeek request/response logs. |

## API

### `POST /api/chat`

`multipart/form-data` with:

| Field | Type | Notes |
|---|---|---|
| `prompt` | string | May be empty when files are attached. |
| `thinking` | `"0"` / `"1"` | Enable chain-of-thought. |
| `search` | `"0"` / `"1"` | Enable web search. |
| `session_id` | string | Omitted on the first message. |
| `parent_message_id` | number | Omitted on the first message. |
| `files` | file(s) | Up to 6 files, 25 MB each. |

Returns `text/event-stream`; each event is `data: {json}`:

```jsonc
{ "sid": "..." }               // session created (first message)
{ "s": "uploading" }           // status
{ "s": "thinking" }            // status
{ "t": "..." }                 // thinking delta
{ "r": "..." }                 // response delta
{ "title": "..." }             // auto-generated chat title
{ "sid": "...", "pid": 42 }    // session id + latest parent message id
{ "done": 1 }                  // stream complete
{ "e": "...", "reset": 1 }     // error; reset means drop sid/pid
```

### `GET /health`

Returns `ok` when the process is up.

## Deployment

The simplest public setup is a single origin: the backend serves the UI, and a tunnel exposes port 3000.

```bash
cloudflared tunnel --url http://localhost:3000
```

Use the printed `https://*.trycloudflare.com` URL. Quick tunnels are ephemeral; for a stable hostname use a named Cloudflare Tunnel or deploy the `server/` directory to Render (see [docs/SETUP.md](docs/SETUP.md#deployment)).

## Security

`DS_USER_TOKEN` grants full access to the linked DeepSeek account. Anyone who can reach `/api/chat` can use that account. Keep the URL private, or put Cloudflare Access / basic auth in front of it. Read [SECURITY.md](SECURITY.md) before exposing an instance.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Set DS_USER_TOKEN and DS_SMID_V2 in .env` | missing `server/.env` | create it from `.env.example` |
| `Session create: no id in response` | expired/revoked token | re-extract credentials (`DEBUG=1` shows `INVALID_TOKEN`) |
| `pow init: ... importScripts not supported` | DeepSeek rotated the worker chunk | download the new `8138.*.js` and replace `server/chunk8138.js` |
| CORS error in the browser | opened via `file://` | serve over HTTP (the backend does this) |
| Empty replies with Think on | DeepSeek streams only `THINK` fragments | the UI promotes the thinking text; see [ARCHITECTURE.md](docs/ARCHITECTURE.md#thinking-mode) |

## Documentation

- [Setup & deployment](docs/SETUP.md)
- [Architecture & request flow](docs/ARCHITECTURE.md)
- [Security policy](SECURITY.md)

## License

[MIT](LICENSE)
