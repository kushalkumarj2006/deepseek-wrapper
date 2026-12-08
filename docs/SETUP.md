# Setup

Everything needed to run DeepSeek Wrapper locally, on your phone, or behind a public URL.

## Prerequisites

- **Node.js 18.17+** (`node -v`). The server uses global `fetch`, `FormData`, `Blob`, and `Response`.
- A **DeepSeek account** — <https://chat.deepseek.com>.
- Optional for public access: **cloudflared** or a [Render](https://render.com) account.

## 1. Get DeepSeek credentials

The wrapper authenticates with two values from a logged-in DeepSeek session:

| Value | Where it lives |
|---|---|
| `userToken` | `localStorage.userToken` (JSON with a `value` field) |
| `smidV2` | `smidV2` cookie for `chat.deepseek.com` |

### Desktop

1. Open <https://chat.deepseek.com> and log in.
2. DevTools → **Console**.
3. Run:

```js
JSON.stringify({
  userToken: JSON.parse(localStorage.getItem('userToken') || '{}').value,
  smidV2: document.cookie.split('; ').find(r => r.startsWith('smidV2='))?.split('=')[1]
})
```

4. Copy the JSON. Use `userToken` for `DS_USER_TOKEN` and `smidV2` for `DS_SMID_V2`.

If `smidV2` is empty it is an **HttpOnly** cookie: read it from DevTools → **Application** → **Cookies** → `https://chat.deepseek.com`.

### Mobile (bookmarklet)

Chrome for Android blocks `javascript:` bookmarks; use **Firefox for Android** or **Safari on iOS**.

1. Log in at `chat.deepseek.com`.
2. Create a bookmark of any page and edit its URL to:

```js
javascript:prompt('Copy:',JSON.stringify({userToken:(JSON.parse(localStorage.getItem('userToken')||'{}').value||''),smidV2:(document.cookie.match(/(?:^|; )smidV2=([^;]+)/)||[])[1]||''}))
```

3. Open `chat.deepseek.com` and tap the bookmark. Copy the JSON from the dialog.

In Firefox you can also type `javascript:` in the address bar manually, then paste the rest of the snippet.

> Treat both values like a password. Logging out of DeepSeek revokes them, and DeepSeek may rotate them after a re-login — if requests start returning `INVALID_TOKEN`, extract again.

## 2. Configure

```bash
cd server
cp .env.example .env
```

Edit `server/.env`:

```env
DS_USER_TOKEN=your_user_token
DS_SMID_V2=your_smid_v2
PORT=3000
DEBUG=0
```

`DEBUG=1` prints DeepSeek request/response bodies and PoW details — useful when a request fails, but noisy.

## 3. Install and run

```bash
cd server
npm ci
npm start
```

Open <http://localhost:3000>. The backend serves the frontend, so a single origin is enough.

Check the API:

```bash
curl http://localhost:3000/health   # -> ok
```

### Run on your phone (same Wi-Fi)

Start the server on your computer, find its LAN IP (e.g. `192.168.1.20`), and open `http://192.168.1.20:3000`. The frontend uses same-origin `/api/chat` for non-localhost hosts, so no extra configuration is needed.

## 4. Verify

1. Send a message and confirm a streamed reply.
2. Send a second message and ask what you said before — it should remember (session id + parent id are reused).
3. Toggle **Think** and **Search** and confirm they stay highlighted.
4. Attach a small image and ask for its dominant color.

## Deployment

### Option A — Cloudflare Tunnel (fastest)

Keep the server local and expose it:

```bash
cloudflared tunnel --url http://localhost:3000
```

Open the printed `https://<random>.trycloudflare.com` URL.

- Quick tunnels are **ephemeral**: the URL dies when `cloudflared` stops.
- For a stable hostname, create a named tunnel:

```bash
cloudflared tunnel login
cloudflared tunnel create deepseek-wrapper
cloudflared tunnel route dns deepseek-wrapper deepseek.example.com
cloudflared tunnel run --url http://localhost:3000 deepseek-wrapper
```

**Security:** the URL exposes your DeepSeek account through `/api/chat`. Put Cloudflare Access, a reverse-proxy password, or a private network in front of it before sharing.

### Option B — Render

1. Push the repository to GitHub.
2. Render → **New → Web Service** → connect the repo.
3. **Root directory:** `server`
4. **Build command:** `npm ci`
5. **Start command:** `npm start`
6. **Environment variables:** `DS_USER_TOKEN`, `DS_SMID_V2`, `DEBUG=0`.

The free tier is enough. The PoW worker processes one task at a time in a FIFO queue.

### Option C — Static frontend elsewhere (optional)

`public/index.html` is standalone. To host it on GitHub Pages/Netlify while the API runs elsewhere, change `API_BASE` in `public/index.html` to your backend origin:

```js
var API_BASE = /^(localhost|127\.0\.0\.1|\[::1\])$/.test(location.hostname)
  ? 'http://localhost:3000'
  : 'https://your-service.onrender.com';
```

The backend sends `Access-Control-Allow-Origin: *`, so cross-origin requests work. Hosting the UI from the backend is still simpler and avoids CORS entirely.

## Updating PoW assets

DeepSeek occasionally ships a new web build, which changes the worker chunk filename. If the server logs `importScripts` with a new `8138.*.js` URL, or `/api/chat` starts failing after a DeepSeek release:

1. Open DevTools → Network on `chat.deepseek.com`.
2. Find the new `8138.<hash>.js` and the matching `sha3_wasm_bg.<hash>.wasm`.
3. Save them as `server/chunk8138.js` and `server/sha3.wasm`.
4. Restart the server.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Set DS_USER_TOKEN and DS_SMID_V2 in .env` | missing or misplaced `.env` | it must be `server/.env`, next to `server.js` |
| `Session create: no id in response` | token rejected | set `DEBUG=1`; upstream returns `40003 INVALID_TOKEN` when expired — re-extract |
| `pow init: ... importScripts not supported` | rotated worker chunk | replace `server/chunk8138.js` (see above) |
| Browser CORS error | page opened as `file://` | open the server URL, not the HTML file |
| Blank reply with Think enabled | upstream sends only `THINK` fragments | current UI surfaces that text as the answer |
| `EADDRINUSE` | port already in use | change `PORT` or stop the other process |

## Commands

| Task | Command |
|---|---|
| Install | `cd server && npm ci` |
| Start | `cd server && npm start` |
| Health check | `curl localhost:3000/health` |
| Public tunnel | `cloudflared tunnel --url http://localhost:3000` |
