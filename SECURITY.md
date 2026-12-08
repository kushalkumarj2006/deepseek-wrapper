# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 1.x | ✅ |

## Reporting a vulnerability

Open a **private security advisory** on GitHub (Security → Advisories → New draft advisory). Do not open a public issue for credential leaks or authentication bypasses. Include reproduction steps and the affected version.

## What this project stores

Nothing. The server keeps `DS_USER_TOKEN` and `DS_SMID_V2` in its environment and uses them per request. Conversations live in each browser's `localStorage`; there is no database and no logging of message content unless `DEBUG=1`.

## Credential safety

- `DS_USER_TOKEN` grants **full access to the linked DeepSeek account**. Treat `.env` as a password file; it is gitignored.
- Never commit `.env`, paste tokens into issues, or ship them to a frontend bundle.
- Logging out of `chat.deepseek.com` revokes the token. Re-extract afterwards.
- Rotate credentials if a machine, backup, or deployment is compromised.

## Exposing an instance

`POST /api/chat` is unauthenticated by design. Anyone who can reach it can use the linked account and consume its quota. Before sharing a URL:

- Keep the hostname private (random tunnel URLs are not secret forever).
- Put Cloudflare Access, basic auth, or a private network in front of the service.
- Monitor usage and rotate credentials if abused.

## Third-party risk

The DeepSeek web API is unofficial. Requests are made with your credentials to `chat.deepseek.com`. Review DeepSeek's terms before automating an account; misuse can lead to rate limits or account restrictions.

## Dependencies

Keep dependencies current (`npm audit`, Dependabot). The PoW assets (`pow.js`, `chunk8138.js`, `sha3.wasm`) are third-party bundles copied from DeepSeek's web client; only replace them with files from that origin.
