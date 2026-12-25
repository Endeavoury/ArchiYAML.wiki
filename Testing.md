# Testing ArchiYAML

Run commands from the repository root after completing the [development setup](https://github.com/Endeavoury/ArchiYAML/wiki/Contributing#development-setup). Use the smallest relevant suite while editing and repeat the broader checks before submitting changes.

## Test suites

| Area | Command | What it exercises |
| --- | --- | --- |
| Backend | `python -m pytest -q` | Python model loading, validation, CLI, REST, MCP and package checks in `tests/test_*.py` |
| Documentation | `python -m pytest -q tests/test_documentation.py` | Local Markdown links and headings, CLI example syntax and command options, the scanner diagram, release links and VS Code versions |
| API boundaries | `python -m pytest -q tests/test_api.py tests/test_mcp.py` | Invalid requests, workspace isolation and tool responses |
| Release | `python -m pytest -q tests/test_release.py` | Versions, security entry, skill archives and chart checks when Helm is installed |
| Examples | `python -m pytest -q example/google example/intelligence` | Example-specific content and export expectations |
| Frontend | `npm ci --prefix src/frontend` then `npm test --prefix src/frontend` | Angular compilation and Node tests in `src/frontend/test/*.test.js` |

The main GitHub Actions workflow runs the documentation tests as part of pytest. Stage new Markdown files before running locally so Git lists them. The tests parse command examples without executing shell scripts. They build the [scanner example](https://github.com/Endeavoury/ArchiYAML/wiki/Project-scanner#example) in a temporary directory, validate the model and compare the diagram with the guide. Check external URLs separately.

Pytest defaults to `tests/`. Run the example paths explicitly. Use `python -m pytest -q -rs` to see skipped checks. Install Helm to exercise chart tests.

## Exercise a change across layers

For a change to the meaning of Serving, inspect the definition, validate the fixture and resolve its view.

```sh
archiyaml describe Serving
archiyaml validate tests/fixtures/orders.yaml --strict
archiyaml view tests/fixtures/orders.yaml overview --json
```

The `supports` edge should point from `tracking` to `fulfill`. Add a failure case for an invalid endpoint and check the diagnostic. For a UI change, also inspect a diagram in the browser and attach a sanitized screenshot.

## CI and release checks

The [main workflow](https://github.com/Endeavoury/ArchiYAML/blob/master/.github/workflows/test.yml) tests Python versions, packages artifacts and checks the viewer against Docker services. The [example workflow](https://github.com/Endeavoury/ArchiYAML/blob/master/.github/workflows/example.yml) runs a separate matrix for both projects. The [security policy](https://github.com/Endeavoury/ArchiYAML/wiki/Security-policy#github-security-checks) describes dependency and code checks. For a distribution rehearsal use the [release verification commands](https://github.com/Endeavoury/ArchiYAML/wiki/Release-verification).

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/testing.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
