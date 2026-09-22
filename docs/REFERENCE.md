# http-proxy-cli — command reference

[Overview](../README.md) · [Research record](RESEARCH.md)

Describes revision `cae6dd258322360bbaca8d85462b9f59afcf3db8`. Commands are source-inspected; no execution results are asserted.

## Workflow

Starts a loopback proxy with optional body inspection, path filtering, injected headers and NDJSON logs. replay sends recorded requests to a selected target.

Run a local upstream service first. The proxy binds to 127.0.0.1; protect any log files you create.

```bash
node index.js start --port 8080 --target http://127.0.0.1:3000
```

## Commands and controls

| Control | Behavior in the inspected implementation |
| --- | --- |
| `start` | Start a loopback forwarding proxy |
| `--target URL` | Choose upstream destination |
| `--inspect` | Print bodies |
| `--log PATH` | Save NDJSON traffic |
| `replay PATH` | Resend recorded requests |

## Interpretation and side effects

Replays can repeat mutations. Authorization redaction does not sanitize arbitrary body fields, cookies or URL parameters. HTTPS CONNECT is tunneled rather than decrypted.

## Implementation reference

- [package.json](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/package.json)
- [index.js](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/index.js)
- [test/smoke.test.js](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/test/smoke.test.js)
