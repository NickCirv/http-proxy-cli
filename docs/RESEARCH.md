# http-proxy-cli — research record

## Revision and scope

- Repository: [NickCirv/http-proxy-cli](https://github.com/NickCirv/http-proxy-cli)
- Commit: `cae6dd258322360bbaca8d85462b9f59afcf3db8`
- Tree: `7583ad34d6ecba141b67c26f1c47e60870295c36`
- Captured: 6 of 6 eligible text files (all eligible text files).
- Recursive tree truncated: `False`.
- Runtime verification: **unverified**; no repository code, installation or test command was executed.

The captured file inventory is broader than the semantic review. Authoring inspected package metadata, entrypoint/argument handling and implementation paths relevant to the claims below, plus test declarations. This is documentation research, not a line-by-line security audit. Generated/binary artifacts, lockfiles and file types outside the acquisition filter were not inspected.

## Claim and evidence

| Claim | Pinned evidence | Status |
| --- | --- | --- |
| Runtime requirement and executable mapping | [package.json](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/package.json) | verified in manifest; installation unverified |
| Inspect development HTTP traffic and replay recorded requests. | [implementation](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/index.js) | partially verified by static implementation review |
| Operational limits and side effects | [implementation](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/index.js) and source map in [reference](REFERENCE.md) | partially verified; runtime unverified |
| Test command definition | [package.json](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/package.json) | verified as a declaration only |

## Findings carried into the rewrite

Replays can repeat mutations. Authorization redaction does not sanitize arbitrary body fields, cookies or URL parameters. HTTPS CONNECT is tunneled rather than decrypted.

No runtime checks were executed for this documentation review. The committed smoke test checks entrypoint JavaScript syntax; it does not exercise the command behavior.

## Documentation inventory and disposition

| Existing document | Disposition |
| --- | --- |
| [README.md](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/README.md) | Rewritten overview; historical copy remains at this pinned URL. |

New supporting documents: `docs/REFERENCE.md` and `docs/RESEARCH.md`. No original source or protected legal/security file was changed.

## Protected-file evidence

- `LICENSE` SHA-256 `8edf13ba2a2e443fa49e42493414f6952a4a14b6c407983a7c95162ab37f6265`.

## Remaining verification

Clean installation, useful-command execution, malformed input, side-effect boundaries, platform compatibility and end-to-end tests remain unverified. Package-registry availability and live API destinations were not checked. No performance, customer-adoption, compliance or production-readiness claim is made.

## Captured evidence index

- [LICENSE](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/LICENSE) · blob `481c289c06c96c07330f8c7dedd847c5c07ca384`.
- [README.md](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/README.md) · blob `51a91fc905185c0501676494e3ae7c5cc55fd9a7`.
- [package.json](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/package.json) · blob `1549cf39928274202c5c1dd772c029433538cc3c`.
- [.github/workflows/ci.yml](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/.github/workflows/ci.yml) · blob `44515034a394670de44454a7a1bd2c7ef0c9836e`.
- [index.js](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/index.js) · blob `72b156fa2c6d5e6622e3873c2a66822e5e813577`.
- [test/smoke.test.js](https://github.com/NickCirv/http-proxy-cli/blob/cae6dd258322360bbaca8d85462b9f59afcf3db8/test/smoke.test.js) · blob `ebbccaaf2583b4850575f835313e4b0afd21bff7`.

## Tree files outside the captured text set

These paths were mapped but their contents were not acquired in this research pass:

- `banner.svg`
