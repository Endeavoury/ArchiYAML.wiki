# Acknowledgements

Thanks to the [contributors](https://github.com/Endeavoury/ArchiYAML/graphs/contributors) who build, document and test ArchiYAML.

## Modeling references

The Open Group publishes ArchiMate®. The Archi project supplies the implementation matrix used to cross-check selected relationship rules. The [evidence guide](https://github.com/Endeavoury/ArchiYAML/wiki/Sources) identifies source versions, attribution and coverage limits. The [resource guide](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources#design-choices) explains influences from Kubernetes and Backstage.

## Software used by the project

| Area | Projects and contribution |
| --- | --- |
| [Python backend](https://github.com/Endeavoury/ArchiYAML/blob/master/pyproject.toml) | PyYAML reads YAML, jsonschema checks document structure, Flask serves REST, and the MCP Python SDK provides agent tools. |
| [Viewer](https://github.com/Endeavoury/ArchiYAML/blob/master/src/frontend/package.json) | Angular and Spartan provide UI components. Dagre calculates layout, D3 supports diagram interactions, Lucide supplies icons and Inter supplies the typeface. |
| [Delivery](https://github.com/Endeavoury/ArchiYAML/blob/master/.github/workflows/test.yml) | Caddy serves the web application. Docker and Helm package deployments. GitHub Actions runs tests and publishes releases. |

This list highlights major dependencies. Consult the dependency manifests and upstream notices for individual terms. Third-party works and trademarks remain subject to their own terms under the [license](https://github.com/Endeavoury/ArchiYAML/wiki/License#your-work-and-third-party-rights).

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/ACKNOWLEDGEMENTS.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
