# ArchiYAML roadmap

## Delivered in 2.x

| Release | What changed |
| --- | --- |
| 2.6.1 | [Application Structure scans](https://github.com/Endeavoury/ArchiYAML/wiki/Project-scanner) infer UI connections, API resources, workers and data. [Scanner migration](https://github.com/Endeavoury/ArchiYAML/wiki/Migration#upgrade-the-scanner-from-260-to-261) explains the new output location. |
| 2.6.0 | Dependency inventory for .NET, Java, Python, Go, Node.js, React and Angular projects |
| 2.5.0 | [Shared SQLite editing](https://github.com/Endeavoury/ArchiYAML/wiki/Workspace) and [native CLI downloads](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#desktop-downloads) |
| 2.4.0 | [Governance, policy checks and Git review](https://github.com/Endeavoury/ArchiYAML/wiki/Model-quality-and-exchange) |
| 2.3.0 | [VS Code and YAML language server](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#vs-code-and-yaml-language-server) |
| 2.2.0 | [Interactive diagrams and Mermaid export](https://github.com/Endeavoury/ArchiYAML/wiki/Viewer) |
| 2.1.0 | [Templates, migration, bulk edits and graph analysis](https://github.com/Endeavoury/ArchiYAML/wiki/CLI#project-tools-and-architecture-intelligence) |
| 2.0.0 | [CLI and YAML namespace rename](https://github.com/Endeavoury/ArchiYAML/wiki/Migration#rename-the-cli-and-resource-namespace) |

See the [changelog](https://github.com/Endeavoury/ArchiYAML/wiki/Changelog) for individual releases, including 1.1.0 and its terminal UI. [Propose a change](#propose-a-change) to suggest future work.

## Historical milestones through 1.0.0

The original roadmap tracked 18 features. The [verification notes](https://github.com/Endeavoury/ArchiYAML/wiki/Release-verification#10-release-evidence) record the release checks.

## 0.6.0 — Create and validate a project

- [x] **Project scaffolding.** Extend the existing CLI templates with complete starter projects for a single service and a four-level architecture. Generate a manifest, reusable element files and views. Both starters must pass strict validation, open in the viewer and refuse to overwrite existing work. Include equivalent Claude Code and Codex prompts.
- [x] **Extended ArchiMate validation.** Collect unchecked combinations from real models, publish the selected cases and expand the [evidence-backed rules](https://github.com/Endeavoury/ArchiYAML/wiki/Sources). Exercise permitted, denied and unchecked cases in ordinary and strict modes. Publish the coverage change and keep the distinction between an unknown rule and an invalid relationship visible.
- [x] **Actionable diagnostics.** Give CLI, API and viewer users the same diagnostic code, severity, source filename, location, affected ID and suggested correction. A missing node in a view must be identifiable and fixable from the viewer without consulting server logs. Include machine-readable output for CI.

## 0.7.0 — Trace dependencies across layers

- [x] **Impact analysis.** Share one traversal implementation across the CLI, REST API, viewer and MCP. Support upstream and downstream queries, depth limits and relationship filters. Show the path, relationship direction and relevant views for each result. Handle cycles, disconnected elements and truncated results. Support keyboard navigation from search to an element, its neighbors and another view.
- [x] **Multi-hop MCP queries.** Add read-only `analyze_impact`, `find_path`, `trace_layers`, `find_orphans` and `get_architecture_summary`. Return stable IDs and project citations. Test bounded results against a running server from the [Claude Code and Codex demo](https://github.com/Endeavoury/ArchiYAML/wiki/Claude-Code-and-Codex-demo). Add `compare_models` in 0.8.0 and `get_quality_report` in 0.9.0 as their underlying features ship.

Use the order-tracking demo as a regression case. Starting at `runtime`, the result must explain the path to `reliable` through `tracking`, `fulfill` and `delivery`. Distinguish the Serving dependency from the Realization links. An architecture path alone cannot confirm an outage.

## 0.8.0 — Review changes in Git

- [x] **Semantic diff.** Compare two projects or exports by stable ID. Report additions, removals, renames, property edits, changed endpoints and view changes separately. Ignore YAML key ordering and distinguish layout edits from dependency changes. Provide CLI text and JSON, a GitHub Actions example that summarizes a pull request and the read-only MCP tool `compare_models` for mounted snapshots.
- [x] **Linked architecture decision records.** Provide a Markdown template with decision ID, status, context, decision and consequences. Link decisions to element and relationship IDs, expose the links in the viewer and MCP context, and report broken references. A display rename must preserve the link.

Review two changes to the demo. Renaming Order tracking to Parcel tracking must preserve identity. Removing `supports` and its view reference must produce a dependency removal and a view change. The pull request summary must make the difference clear.

## 0.9.0 — Govern and share models

- [x] **Policy as code.** Define versioned YAML policies for required fields by kind, with rule IDs and warning or error severity. Support a CLI policy file and CI exit codes. A missing owner can fail a team policy while the same model still passes structural validation. Report malformed policies separately.
- [x] **Quality dashboard.** Show element, relationship and view counts, owner and description coverage, isolated elements, unchecked relationships and policy violations. Define the denominator for each percentage. Link findings to affected records and return matching results through `get_quality_report`.
- [x] **Diagram export.** Extend [existing SVG export](https://github.com/Endeavoury/ArchiYAML/wiki/Viewer) with PNG and PDF. Verify that all three formats include off-screen content, readable labels, relationship markers and explicit positions on the same reference view.
- [x] **ArchiMate exchange.** Import and export The Open Group ArchiMate Model Exchange File Format. Publish a mapping of supported concepts, properties, relationships and views. Validate exported XML against the target schema and round-trip an independently produced fixture. Preserve identity and endpoints, report unsupported data and prevent silent loss.

See the [exchange mapping and limitations](https://github.com/Endeavoury/ArchiYAML/wiki/Model-quality-and-exchange#exchange-xml).

## 1.0.0-rc.1 — Freeze public contracts

- [x] **Stable schema and API contracts.** Publish the supported YAML schemas, normalized JSON, CLI options and exit codes, REST responses and MCP tool schemas. Define compatibility, deprecation and migration rules for 1.x. Run contract tests against all three [existing model formats](https://github.com/Endeavoury/ArchiYAML/wiki/Compatibility), including projects created with 0.5.0. Document intentional changes and rollback steps in the [migration guide](https://github.com/Endeavoury/ArchiYAML/wiki/Migration).

Run the full workflow from a clean installation. Generate YAML in each assistant, validate it, inspect the same dependency through MCP and the viewer, compare a change, apply a policy and export the result. Record the tested versions and any limitations.

## 1.0.0 — Release verification

| Check | Evidence |
| --- | --- |
| Starter projects, diagnostics and validation | [Getting started](https://github.com/Endeavoury/ArchiYAML/wiki/Getting-started) · [CLI tests](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/test_cli.py) · [Model tests](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/test_models.py) |
| Impact paths, layers and MCP | [Live demo](https://github.com/Endeavoury/ArchiYAML/wiki/Claude-Code-and-Codex-demo) · [Traversal tests](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/test_demo.py) · [MCP tests](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/test_mcp.py) |
| Model comparison and decisions | [Git review](https://github.com/Endeavoury/ArchiYAML/wiki/MCP#review-two-revisions) · [Review tests](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/test_review.py) |
| Policies, quality and exchange | [Governance guide](https://github.com/Endeavoury/ArchiYAML/wiki/Model-quality-and-exchange) · [Governance tests](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/test_governance.py) · [Viewer tests](https://github.com/Endeavoury/ArchiYAML/blob/master/src/frontend/test/diagram.test.js) |
| Contracts, collaboration and discovery | [Compatibility](https://github.com/Endeavoury/ArchiYAML/wiki/Compatibility) · [Workspace tests](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/test_workspace.py) |
| Build, upgrade, performance and publication | [Verification](https://github.com/Endeavoury/ArchiYAML/wiki/Release-verification) · [Release tests](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/test_release.py) · [Tag workflow](https://github.com/Endeavoury/ArchiYAML/actions/workflows/test.yml?query=branch%3Av1.0.0) |

## Additional 1.0.0 requirements

The [workspace guide](https://github.com/Endeavoury/ArchiYAML/wiki/Workspace) explains how to enable these six capabilities. Mounted YAML stays read-only.

| Feature | Acceptance criterion |
| --- | --- |
| Graphical diagram editing | Save a layout change while preserving IDs and unrelated YAML |
| Real-time collaboration | Reconcile concurrent edits without silently losing changes |
| Database-backed storage | Round-trip a project between a database and its Git-managed files |
| Native AI chat in the viewer | Answer a question with links to the supporting model records |
| Writable MCP operations | Preview, authorize and audit a reversible change with explicit write access |
| Cloud infrastructure discovery | Preview discovered resources and reconcile them with existing IDs |

## Propose a change

Open a [feature request](https://github.com/Endeavoury/ArchiYAML/issues/new?template=feature_request.md) with the user's question, an example and a measurable outcome. For format changes, include an [architecture decision record](https://github.com/Endeavoury/ArchiYAML/wiki/Architecture-decisions).

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/ROADMAP.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
