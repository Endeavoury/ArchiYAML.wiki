# Contributing to ArchiYAML

Choose a [bug report](https://github.com/Endeavoury/ArchiYAML/blob/master/.github/ISSUE_TEMPLATE/bug_report.md), [feature request](https://github.com/Endeavoury/ArchiYAML/blob/master/.github/ISSUE_TEMPLATE/feature_request.md) or [documentation improvement](https://github.com/Endeavoury/ArchiYAML/blob/master/.github/ISSUE_TEMPLATE/documentation.md) through [GitHub issues](https://github.com/Endeavoury/ArchiYAML/issues/new/choose). For a bug, include the smallest YAML project that reproduces it, the version, the command you ran and what you expected. Remove sensitive model data.

## Repository layout

| Project | Contents |
| --- | --- |
| [src/frontend](https://github.com/Endeavoury/ArchiYAML/tree/master/src/frontend) | Angular viewer, diagram renderer and browser tests |
| [src/backend](https://github.com/Endeavoury/ArchiYAML/tree/master/src/backend) | Python library and CLI in `archiyaml/`, REST and MCP servers in `api/` |
| [src/contract](https://github.com/Endeavoury/ArchiYAML/tree/master/src/contract) | Shared type catalog, validation rules, schemas and YAML templates |
| [src/skill](https://github.com/Endeavoury/ArchiYAML/tree/master/src/skill) | Authoring and context skills linked from `.agents/skills` and `.claude/skills` |
| [example/intelligence](https://github.com/Endeavoury/ArchiYAML/tree/master/example/intelligence) | Standalone Intelligence Cycle model, diagrams, exports and example tests |
| [example/google](https://github.com/Endeavoury/ArchiYAML/tree/master/example/google) | Google product portfolio, Lantern Books exercise, exports and tests |

Run commands from the repository root. Shared tests, generation tools and Helm charts live in [tests](https://github.com/Endeavoury/ArchiYAML/tree/master/tests), [tools](https://github.com/Endeavoury/ArchiYAML/tree/master/tools) and [charts](https://github.com/Endeavoury/ArchiYAML/tree/master/charts). Compose defaults to the Google example. Set `ARCHIYAML_MODELS=./models` to serve local models or point the variable at another project directory.

## Development setup

Use Python 3.11 or newer. For frontend work, see the [Node.js requirements](https://github.com/Endeavoury/ArchiYAML/wiki/Viewer#development). Run these commands from the repository root.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[test,api]'
python -m pytest -q
ruff check src tools tests
ruff format --check src tools tests
```

## Check your changes

| Area | Verification |
| --- | --- |
| Python library, REST or MCP | Add a regression test in `tests/test_*.py`. Run `python -m pytest -q`. |
| Viewer | Run `npm ci --prefix src/frontend`, then `npm test --prefix src/frontend`. Check the [Docker viewer](https://github.com/Endeavoury/ArchiYAML/wiki/Viewer) and include a screenshot for visible changes. |
| Example | Follow the [Intelligence Cycle checks](https://github.com/Endeavoury/ArchiYAML/wiki/Intelligence-Cycle#edit-and-verify) or [Google checks](https://github.com/Endeavoury/ArchiYAML/wiki/Google-example#edit-and-verify) to validate all views and refresh exports. |
| Distribution | Run the [release checks](https://github.com/Endeavoury/ArchiYAML/wiki/Release-verification). Install Helm to exercise chart tests locally. |

## Update the YAML contract

Edit [the catalog](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/catalog.yaml) for vocabulary changes. Update the worked scenarios in [`tools/kind_docs.py`](https://github.com/Endeavoury/ArchiYAML/blob/master/tools/kind_docs.py) when adding or changing examples. Regenerate the schemas, templates, [individual guides](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples), reference and sample exports. Commit generated changes together. The generator validates the registry against [its schema](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/catalog.schema.json). Tests in `tests/test_*.py` check every snippet in a model and compare regenerated files byte for byte. Run `python tools/verify_rules.py` separately with network access to audit the pinned relationship data.

```sh
PYTHONPATH=src/backend python tools/generate.py
python -m pytest -q
```

## Contribution terms

Read the [project license](https://github.com/Endeavoury/ArchiYAML/wiki/License) before submitting code, documentation or examples. You retain your copyright and grant the rights described under **Permitted uses**. Submit only material you are authorized to contribute. Reference The Open Group’s publications by link or page number and keep restricted copies out of the repository.

## Open a pull request

Complete the [pull request template](https://github.com/Endeavoury/ArchiYAML/blob/master/.github/PULL_REQUEST_TEMPLATE.md). Use a short imperative commit subject. Describe the problem, explain the change, link any related issue and list the checks you ran. Document any changes to file formats, CLI behavior or API responses. Keep unrelated changes out of the pull request.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/CONTRIBUTING.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
