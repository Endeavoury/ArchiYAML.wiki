# Compatibility guide

This page records the source tree's declared requirements and the versions exercised by its workflows. See the [changelog](https://github.com/Endeavoury/ArchiYAML/wiki/Changelog) for historical differences.

## Runtimes and delivery

| Component | Baseline | Evidence |
| --- | --- | --- |
| Python library and CLI | Python 3.11 or newer. CI exercises 3.11 and 3.14. | [Package metadata](https://github.com/Endeavoury/ArchiYAML/blob/master/pyproject.toml) and [CI](https://github.com/Endeavoury/ArchiYAML/blob/master/.github/workflows/test.yml) |
| API container | Python 3.12 on Linux. The workspace reader uses Linux filesystem flags. | [API image](https://github.com/Endeavoury/ArchiYAML/blob/master/src/backend/api/Dockerfile) |
| Viewer development | Node.js 22.22.3+, 24.15.0+ or 26+ on the documented lines. CI uses 22. | [Viewer setup](https://github.com/Endeavoury/ArchiYAML/wiki/Viewer#development) |
| Viewer build | Angular 22.3, TypeScript 6.0.x and the committed npm lockfile. The Docker build uses Node 26 and Caddy 2.11. | [Package manifest](https://github.com/Endeavoury/ArchiYAML/blob/master/src/frontend/package.json) and [web image](https://github.com/Endeavoury/ArchiYAML/blob/master/src/frontend/Dockerfile) |
| Compose | Docker Compose with support for `--wait`. The two-project setup also requires `!override`. | [Override file](https://github.com/Endeavoury/ArchiYAML/blob/master/compose.examples.yaml) |
| Release downloads | Linux AMD64 images, wheel, Helm chart, skill ZIPs, VSIX, native Linux x64, Windows x64 and macOS arm64 builds, Homebrew formula, WinGet manifest, digests and checksums. CI packages the chart with Helm 3.19.0. | [Release guide](https://github.com/Endeavoury/ArchiYAML/wiki/Releases) |

Use `npm ci` with the lockfile. When upgrading Angular, check the TypeScript peer ranges of both the build package and compiler before changing the [Dependabot settings](https://github.com/Endeavoury/ArchiYAML/blob/master/.github/dependabot.yml).

## Model formats

| Identifier | Use | Example |
| --- | --- | --- |
| `archiyaml/v1` | Versioned YAML resources with kind, metadata and spec | [Delivery project](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/enterprise.yaml) |
| `architecture/v2` | File-based project using element filenames | [Orders project](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/orders.yaml) |
| `architecture/v1` | Self-contained model with ID references | [Google export](https://github.com/Endeavoury/ArchiYAML/blob/master/example/google/exports/google.json) |

The package version, file format and ArchiMate language version are separate. See [modeling guidelines](https://github.com/Endeavoury/ArchiYAML/wiki/Modeling-guidelines) and [ArchiMate coverage](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-coverage).

The 2.0.0 [namespace change](https://github.com/Endeavoury/ArchiYAML/wiki/Migration#rename-the-cli-and-resource-namespace) breaks compatibility with YAML resources from the original releases through v1.1.0. The [historical rebuilds](https://github.com/Endeavoury/ArchiYAML/wiki/Releases#historical-builds) already use the new namespace.

## 2.x compatibility contract

The [interface snapshot](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/contracts.json) lists CLI arguments, REST routes and read-only HTTP MCP input schemas. See the [API response guide](https://github.com/Endeavoury/ArchiYAML/wiki/REST-API), [MCP tools](https://github.com/Endeavoury/ArchiYAML/wiki/MCP), [resource mapping](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources) and [normalized JSON schema](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/model.schema.json). The CLI returns 0 on success, 1 for failed operations or validation errors and 2 for invalid argument syntax. JSON consumers should ignore unrecognized fields.

Within 2.x, existing documented fields, tool names, CLI options and routes retain their meaning. Command defaults can change. In particular, [2.6.1 changes the scanner output and destination](https://github.com/Endeavoury/ArchiYAML/wiki/Migration#upgrade-the-scanner-from-260-to-261). New optional fields and commands may appear. Deprecations are announced in the changelog with migration instructions before removal in a major release. Verified relationship checks may expand. Review validation changes before upgrading CI. Experimental workspace features, AI provider responses and visual layout coordinates can evolve independently.

Maintainers regenerate the snapshot with `PYTHONPATH=src:src/backend python tools/contracts.py` after reviewing intentional changes. Run `python -m pytest -q tests/test_workspace.py` to check the snapshot and all three input formats.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/compatibility.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
