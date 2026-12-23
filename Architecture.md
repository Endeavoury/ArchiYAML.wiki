# ArchiYAML architecture

A project describes a graph of elements and relationships. Each view chooses a subset to display. The CLI, web viewer and agent tools share the Python loader and validation rules. Project files provide persistence. The service needs no model database.

## From YAML to a diagram

```mermaid
flowchart LR
  M[Project manifest] --> L[Python loader]
  E[Element files] --> L
  L --> V[Validate model]
  C[Catalog, schemas and rules] --> V
  V --> Q[Query or resolve a view]
  Q --> J[JSON export]
  Q --> R[REST response]
  Q --> T[MCP tools]
  J --> W[Angular viewer]
  R --> W
  W --> S[SVG diagram]
```

For example, the [orders manifest](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/orders.yaml) references `tracking.yaml` in a view and `tracking` in a relationship. The [loader](https://github.com/Endeavoury/ArchiYAML/blob/master/src/backend/archiyaml/project.py) checks the filename against the ID and expands the project. The [validator](https://github.com/Endeavoury/ArchiYAML/blob/master/src/backend/archiyaml/validation.py) checks the graph. The [renderer](https://github.com/Endeavoury/ArchiYAML/blob/master/src/frontend/web/diagram.js) lays out the selected nodes and edges.

## Deployment paths

```mermaid
flowchart TB
  Browser -->|Local viewer| Web[Caddy on port 8080]
  Web -->|/api| Rest[Flask REST]
  Agent -->|/mcp| MCP[Read-only MCP]
  subgraph API[API container on port 8000]
    Rest --> Reader[Workspace reader]
    MCP --> Reader
    Rest -->|POST /api/open| Upload[In-memory project]
  end
  Reader --> Mount[(Read-only model directory)]
  Browser -->|Published demo| Pages[Static site]
  Pages --> Snapshot[Exported model.json]
```

- **Local viewer** — Caddy serves the compiled client and forwards REST requests. [ASGI setup](https://github.com/Endeavoury/ArchiYAML/blob/master/src/backend/api/asgi.py) hosts REST and MCP on the API port. Each workspace query reads a fresh snapshot.
- **Upload** — The browser sends the selected files in one request. The server resolves references within that request. Uploads do not change the workspace or become MCP projects.
- **Static viewer** — The [Pages builder](https://github.com/Endeavoury/ArchiYAML/blob/master/src/frontend/pages.js) exports the model during the build. The browser loads JSON directly. Changes to source YAML require a rebuild.

## Where to make a change

| Change | Start here | Verify with |
| --- | --- | --- |
| New vocabulary or rule | [Contract](https://github.com/Endeavoury/ArchiYAML/tree/master/src/contract) and [evidence](https://github.com/Endeavoury/ArchiYAML/wiki/Sources) | [Generation and validation](https://github.com/Endeavoury/ArchiYAML/wiki/Contributing#update-the-yaml-contract) |
| Project lookup or upload | [Workspace](https://github.com/Endeavoury/ArchiYAML/blob/master/src/backend/api/workspace.py) | [API tests](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/test_api.py) and [MCP tests](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/test_mcp.py) |
| Selection or links | [Viewer](https://github.com/Endeavoury/ArchiYAML/blob/master/src/frontend/web/main.ts) and [link handling](https://github.com/Endeavoury/ArchiYAML/blob/master/src/frontend/web/links.js) | [Viewer tests](https://github.com/Endeavoury/ArchiYAML/blob/master/src/frontend/test/diagram.test.js) |
| Public deployment | [Pages workflow](https://github.com/Endeavoury/ArchiYAML/blob/master/.github/workflows/pages.yml) | [Release procedure](https://github.com/Endeavoury/ArchiYAML/wiki/Releases#publish-the-pages-demos) |

See the [decision log](https://github.com/Endeavoury/ArchiYAML/wiki/Architecture-decisions), [trust boundaries](https://github.com/Endeavoury/ArchiYAML/wiki/Security-architecture) and [configuration guide](https://github.com/Endeavoury/ArchiYAML/wiki/Configuration).

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/ARCHITECTURE.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
