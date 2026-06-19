<div align="center">

# http-proxy-cli

**Inspect, log, filter and replay HTTP traffic from your terminal — zero dependencies**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue?labelColor=0B0A09)](LICENSE)
[![Node](https://img.shields.io/badge/node-%3E%3D18-brightgreen?labelColor=0B0A09)](https://nodejs.org)
[![Zero dependencies](https://img.shields.io/badge/dependencies-0-success?labelColor=0B0A09)](package.json)

</div>

## Install

```bash
npx github:NickCirv/http-proxy-cli start
```

Or install globally for the `hproxy` alias:

```bash
npm install -g github:NickCirv/http-proxy-cli
```

**Requires Node.js 18+. No `npm install` needed — zero external dependencies.**

## Usage

```bash
# Listen on :8080, forward to localhost:3000
hproxy start

# Custom port and target, pretty-print bodies, save log
hproxy start --port 9000 --target http://api.example.com --inspect --log requests.log

# Replay captured requests against a different target
hproxy replay requests.log --target http://localhost:4000
```

| Flag | Default | Description |
|------|---------|-------------|
| `--port <n>` | `8080` | Proxy listen port |
| `--target <url>` | `http://localhost:3000` | Forward requests to this URL |
| `--inspect` | off | Pretty-print request and response bodies |
| `--log <file>` | — | Save requests as NDJSON to this file |
| `--filter <string>` | — | Only log paths containing this string |
| `--inject-header <h>` | — | Add a header to every forwarded request |
| `--index <n>` *(replay)* | — | Replay only the entry at this 0-based index |

## What it does

Starts a local HTTP proxy on `127.0.0.1` that forwards traffic to a target URL and logs every request/response to the terminal with colour-coded method, status, timing and size. Use `--inspect` to pretty-print JSON bodies, `--log` to capture an NDJSON audit file, and `replay` to re-fire saved requests against any target. Authorization headers are automatically redacted in terminal output. HTTPS `CONNECT` tunnels pass through untouched.

---
<sub>Zero dependencies · Node ≥18 · MIT · by <a href="https://github.com/NickCirv">NickCirv</a></sub>
