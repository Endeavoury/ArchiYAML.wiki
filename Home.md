# ArchiYAML

[![CI/CD](https://github.com/Endeavoury/ArchiYAML/actions/workflows/test.yml/badge.svg?branch=master)](https://github.com/Endeavoury/ArchiYAML/actions/workflows/test.yml)
[![Latest release](https://img.shields.io/github/v/release/Endeavoury/ArchiYAML)](https://github.com/Endeavoury/ArchiYAML/releases/latest)
[![CodeQL](https://github.com/Endeavoury/ArchiYAML/actions/workflows/github-code-scanning/codeql/badge.svg?branch=master)](https://github.com/Endeavoury/ArchiYAML/actions/workflows/github-code-scanning/codeql)
[![Security](https://img.shields.io/github/check-runs/Endeavoury/ArchiYAML/master?nameFilter=security%20%2F%20audit&label=Security)](https://github.com/Endeavoury/ArchiYAML/wiki/Security-policy#github-security-checks)

**Architecture as code in YAML.** Define elements in YAML, review changes in Git and explore the same model across enterprise, domain, solution and system views.

[Google demo](https://endeavoury.github.io/ArchiYAML/) · [US Intelligence demo](https://endeavoury.github.io/ArchiYAML/intelligence/) · [Getting started](https://github.com/Endeavoury/ArchiYAML/wiki/Getting-started) · [Type reference](https://github.com/Endeavoury/ArchiYAML/wiki/Type-reference) · [Releases](https://github.com/Endeavoury/ArchiYAML/releases) · [Contribute](#contribute)

**2.0.0 is a major release because the CLI and YAML namespace changed.** Use `archiyaml` and `apiVersion: archiyaml/v1`. If your project uses the original pre-2.0 namespace, see the [migration guide](https://github.com/Endeavoury/ArchiYAML/wiki/Migration#rename-the-cli-and-resource-namespace).

## How it works

Each element lives in its own YAML file. Relationships use stable IDs and views select files by name. Rename a service once and every diagram that uses it updates. Layout and styling stay in the view.

The Python library and CLI validate models and export JSON. The web viewer renders interactive diagrams. Applications can query the REST API, and AI agents can explore the same model through read-only MCP tools.

## Explore 2.6

Run [`archiyaml scan`](https://github.com/Endeavoury/ArchiYAML/wiki/CLI#scan-a-codebase) in a .NET, Java, Python, Go, Node.js, React or Angular repository to generate an Application Structure viewpoint, a technology view and a combined overview in `architecture.yaml` at the scanned project root. The scanner groups API operations, UI connections, background jobs and data objects. Preview with `archiyaml scan --dry-run` or request a dependency inventory with `archiyaml scan --packages`.

Start with `archiyaml wizard` or `archiyaml init --template microservices`. Try `archiyaml explore`, `archiyaml diagram --viewpoint overview` and `archiyaml score`. See [shared editing](https://github.com/Endeavoury/ArchiYAML/wiki/Workspace#individual-editors), [desktop downloads](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#desktop-downloads), [VS Code](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#vs-code-and-yaml-language-server) and [Git review](https://github.com/Endeavoury/ArchiYAML/wiki/Model-quality-and-exchange#git-review).

| Goal | Start here |
| --- | --- |
| Scan a codebase or look up a command | [Project scanner](https://github.com/Endeavoury/ArchiYAML/wiki/Project-scanner) · [CLI command reference](https://github.com/Endeavoury/ArchiYAML/wiki/Command-reference) |
| Edit YAML, explore dependencies and undo changes | [Terminal UI and CLI guide](https://github.com/Endeavoury/ArchiYAML/wiki/CLI) · [Local browser preview](https://github.com/Endeavoury/ArchiYAML/wiki/CLI#local-browser-preview) |
| Generate YAML and trace business impact | [Claude Code and Codex walkthrough](https://github.com/Endeavoury/ArchiYAML/wiki/Claude-Code-and-Codex-demo) · [Cross-layer queries](https://github.com/Endeavoury/ArchiYAML/wiki/MCP#cross-layer-analysis) |
| Review changes in Git | [Semantic diff and pull request example](https://github.com/Endeavoury/ArchiYAML/wiki/MCP#review-two-revisions) · [Decision template](https://github.com/Endeavoury/ArchiYAML/wiki/Decision-template) |
| Check standards and exchange diagrams | [Policy, quality dashboard, PNG, PDF and XML](https://github.com/Endeavoury/ArchiYAML/wiki/Model-quality-and-exchange) |
| Collaborate on a shared model | [SQLite workspace, layout edits, local MCP writer, AI chat and EC2 inventory](https://github.com/Endeavoury/ArchiYAML/wiki/Workspace) |

## Quick start

Docker Compose opens the [Google example](https://github.com/Endeavoury/ArchiYAML/wiki/Google-example) by default. From the repository root, start the viewer.

```sh
docker compose up --build -d --wait
```

Open [the local viewer](http://127.0.0.1:8080/) to see Google businesses, then follow the [reader journey](http://127.0.0.1:8080/?project=google.yaml#view/overview). In [Duplicate change rehearsal](http://127.0.0.1:8080/?project=google.yaml#view/retry), select **Check notice history** and use **Connections** to see how the bookshop avoids sending a second notice. Stop the services with `docker compose down`.

To work from the command line, use Python 3.11+ in a virtual environment.

```sh
python -m pip install .
archiyaml validate example/google/google.yaml --strict
archiyaml view example/google/google.yaml overview --json
archiyaml impact docs/demo/orders.yaml runtime --target reliable
```

Run `archiyaml` in your project directory for an overview. Commands use `./architecture.yaml` by default. Run [`archiyaml edit`](https://github.com/Endeavoury/ArchiYAML/wiki/Getting-started#open-yaml-in-vi) to open the model in `vi`. To specify another model, use a command such as `archiyaml list object example/google/google.yaml`. The [CLI editing walkthrough](https://github.com/Endeavoury/ArchiYAML/wiki/Getting-started#edit-yaml-from-the-cli) shows how to add, edit and delete objects and relationships in a copy of a project.

## Example

[Order tracking](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationService#example) provides a service to [Fulfill order](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessProcess#example). The [Serving relationship](https://github.com/Endeavoury/ArchiYAML/wiki/Serving#example) points from the provider to the process that uses it.

Browse [all 73 ArchiMate guides and YAML examples](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) or go directly to [junctions](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples#junctions) and [relationships](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples#relationships).

## Explore both examples

The [Google example](https://github.com/Endeavoury/ArchiYAML/wiki/Google-example) follows a bookstore event across Google products and a fictional booking application. The [Intelligence Cycle](https://github.com/Endeavoury/ArchiYAML/wiki/Intelligence-Cycle) follows an assessment of a storm-damaged port. Both use the same four architecture levels and 25 recommended viewpoints.

Use the examples override with a recent Docker Compose installation to load both projects in the same viewer.

```sh
docker compose -f compose.yaml -f compose.examples.yaml up --build -d --wait
```

Open [Google](http://127.0.0.1:8080/?project=google.yaml#view/overview) or [US Intelligence](http://127.0.0.1:8080/?project=intelligence.yaml#view/overview). Use the project picker to switch between them.

## Documentation

| Task | Guides |
| --- | --- |
| Get started | [Installation](https://github.com/Endeavoury/ArchiYAML/wiki/Installation) · [First diagram](https://github.com/Endeavoury/ArchiYAML/wiki/Getting-started) · [FAQ](https://github.com/Endeavoury/ArchiYAML/wiki/FAQ) · [Glossary](https://github.com/Endeavoury/ArchiYAML/wiki/Glossary) |
| Create a model | [Modeling guidelines](https://github.com/Endeavoury/ArchiYAML/wiki/Modeling-guidelines) · [YAML resources](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources) · [73 templates](https://github.com/Endeavoury/ArchiYAML/wiki/Type-reference) |
| Check a model | [ArchiMate coverage](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-coverage) · [Validation evidence](https://github.com/Endeavoury/ArchiYAML/wiki/Sources) · [Troubleshooting](https://github.com/Endeavoury/ArchiYAML/wiki/Troubleshooting) |
| Explore diagrams | [Viewer](https://github.com/Endeavoury/ArchiYAML/wiki/Viewer) · [Policies, quality and export](https://github.com/Endeavoury/ArchiYAML/wiki/Model-quality-and-exchange) · [Compare examples](https://github.com/Endeavoury/ArchiYAML/wiki/Examples) · [Example disclaimer](https://github.com/Endeavoury/ArchiYAML/wiki/Example-disclaimer) |
| Build integrations | [Python library](https://github.com/Endeavoury/ArchiYAML/wiki/Python-library) · [REST API](https://github.com/Endeavoury/ArchiYAML/wiki/REST-API) · [MCP](https://github.com/Endeavoury/ArchiYAML/wiki/MCP) · [Claude Code, Codex and live MCP demo](https://github.com/Endeavoury/ArchiYAML/wiki/Claude-Code-and-Codex-demo) · [Shared workspace, AI chat and AWS](https://github.com/Endeavoury/ArchiYAML/wiki/Workspace) · [AI integration](https://github.com/Endeavoury/ArchiYAML/wiki/AI-integration) · [Prompt walkthrough](https://github.com/Endeavoury/ArchiYAML/wiki/Getting-started#create-diagrams-from-a-prompt) |
| Understand the system | [Architecture diagrams](https://github.com/Endeavoury/ArchiYAML/wiki/Architecture) · [Decision records](https://github.com/Endeavoury/ArchiYAML/wiki/Architecture-decisions) · [Security architecture](https://github.com/Endeavoury/ArchiYAML/wiki/Security-architecture) |
| Deploy | [Configuration](https://github.com/Endeavoury/ArchiYAML/wiki/Configuration) · [Docker and Helm](https://github.com/Endeavoury/ArchiYAML/wiki/Releases) · [GitHub Pages](https://github.com/Endeavoury/ArchiYAML/wiki/Viewer#github-pages) |
| Upgrade | [Changelog](https://github.com/Endeavoury/ArchiYAML/wiki/Changelog) · [Compatibility](https://github.com/Endeavoury/ArchiYAML/wiki/Compatibility) · [Migration](https://github.com/Endeavoury/ArchiYAML/wiki/Migration) · [Security status](https://github.com/Endeavoury/ArchiYAML/wiki/Security-policy#security-status-by-release) |

## Development

See the [repository layout](https://github.com/Endeavoury/ArchiYAML/wiki/Contributing#repository-layout) and [development setup](https://github.com/Endeavoury/ArchiYAML/wiki/Contributing#development-setup) for the backend, frontend, YAML contract and agent skills.

Run `python -m pytest -q tests/test_documentation.py` after installing the [development dependencies](https://github.com/Endeavoury/ArchiYAML/wiki/Contributing#development-setup) to check links, CLI examples and reference coverage.

Use the [testing guide](https://github.com/Endeavoury/ArchiYAML/wiki/Testing) to choose a suite and the [release checklist](https://github.com/Endeavoury/ArchiYAML/wiki/Release-verification) to verify packages.

## Contribute

[Get support](https://github.com/Endeavoury/ArchiYAML/wiki/Support) · [Roadmap](https://github.com/Endeavoury/ArchiYAML/wiki/Roadmap) · [Contributing guide](https://github.com/Endeavoury/ArchiYAML/wiki/Contributing) · [Open a pull request](https://github.com/Endeavoury/ArchiYAML/compare)

[Governance](https://github.com/Endeavoury/ArchiYAML/wiki/Project-governance) · [Maintainers](https://github.com/Endeavoury/ArchiYAML/wiki/Maintainers) · [Code of conduct](https://github.com/Endeavoury/ArchiYAML/wiki/Code-of-conduct) · [Acknowledgements](https://github.com/Endeavoury/ArchiYAML/wiki/Acknowledgements)

## License

ArchiYAML is **source-available** under the [ArchiYAML Source-Available License 1.0](https://github.com/Endeavoury/ArchiYAML/wiki/License). You can run and modify it internally, contribute changes and share your own models, reports and diagrams.

Separate products, redistribution outside the license and hosted services for third parties require **prior written permission**. [Request permission](https://github.com/Endeavoury/ArchiYAML/issues/new?title=Licensing%20request) before proceeding.

ArchiMate® is a registered trademark of The Open Group. ArchiYAML is an independent project that references the ArchiMate 3.2 specification. No certification or endorsement by The Open Group is claimed. See [sources and attribution](https://github.com/Endeavoury/ArchiYAML/wiki/Sources).

### Editor development

Install the project CLI and Node.js 22.22.3 or later on the supported Node lines. Run `npm ci --prefix src/vscode` and `npm run package --prefix src/vscode` to build the [VS Code extension](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#vs-code-and-yaml-language-server). Run `python -m pytest -q tests/test_language.py` to exercise the language server.

### Standalone builds

In a fresh Python 3.12 environment, install `python -m pip install . pyinstaller==6.22.3` and additionally `windows-curses` on Windows. Run `python tools/build_native.py` from the repository root to build and smoke-test the local CLI under `dist/native/`. The release workflow combines the three native builds using `tools/installers.py`. Test the manifest generation with `python -m pytest -q tests/test_release.py`.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
