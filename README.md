![http-proxy-cli — Nicholas Ashkar repository collection](assets/nicholas-ashkar/banner.png)

# http-proxy-cli

Inspect development HTTP traffic and replay recorded requests.


<a id="usage"></a>

## What it does

Starts a loopback proxy with optional body inspection, path filtering, injected headers and NDJSON logs. replay sends recorded requests to a selected target. See the pinned [implementation](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/index.js).


<a id="install"></a>

## Quickstart

Node requirement from the inspected manifest: **`>=20`**. Run a local upstream service first. The proxy binds to 127.0.0.1; protect any log files you create.

The following example is **source-inspected, not executed**. It uses a pinned checkout; npm package publication is not assumed. Replace project paths or provide the stated input fixtures before running it.

```bash
git clone https://github.com/NickCirv/http-proxy-cli.git
cd http-proxy-cli
git checkout cae6dd258322360bbaca8d85462b9f59afcf3db8
npm install --ignore-scripts
node index.js start --port 8080 --target http://127.0.0.1:3000
```

Dependencies are installed with lifecycle scripts disabled in this recipe. Read the package scripts before enabling any lifecycle step required by your environment.

## Usage and reference

`http-proxy-cli` | `hproxy` are the executable names declared by the package. [Command reference](docs/REFERENCE.md) covers source-backed options and entry points.

| Control | Behavior in the inspected implementation |
| --- | --- |
| `start` | Start a loopback forwarding proxy |
| `--target URL` | Choose upstream destination |
| `--inspect` | Print bodies |
| `--log PATH` | Save NDJSON traffic |
| `replay PATH` | Resend recorded requests |

## Limits and operational notes

Replays can repeat mutations. Authorization redaction does not sanitize arbitrary body fields, cookies or URL parameters. HTTPS CONNECT is tunneled rather than decrypted.

## Development

No runtime checks were executed for this documentation review. The committed smoke test checks entrypoint JavaScript syntax; it does not exercise the command behavior.

| Script | Declared command |
| --- | --- |
| `test` | `node --test` |

Work from the pinned source, keep changes focused, and reproduce the affected behavior with a small fixture before proposing a change. Existing contribution and security policies remain authoritative where present.

## Research and status

[Research record](docs/RESEARCH.md) identifies the inspected revision, source evidence, documentation disposition and verification gaps. Static inspection supports the descriptions here; runtime behavior, dependency installation and current hosted services remain unverified.

## License and author

[License](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/LICENSE)

[Nicholas Ashkar](https://nicholashkar.com) · Applied AI, systems and consulting.
