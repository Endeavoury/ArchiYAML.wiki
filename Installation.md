# Install ArchiYAML

Choose one route. The CLI can validate and export models on its own. Docker Compose adds a viewer, REST and MCP. Helm runs the services in an existing Kubernetes cluster.

## Run from a checkout

Run these commands from the repository root with Docker and the Compose plugin.

```sh
docker compose up --build -d --wait
docker compose ps
curl -fsS http://127.0.0.1:8080/api/projects
```

Open [the viewer](http://127.0.0.1:8080/). The default setup lists `google.yaml`. To stop this stack, run `docker compose down`. See [configuration](https://github.com/Endeavoury/ArchiYAML/wiki/Configuration) for a different directory or ports and [examples](https://github.com/Endeavoury/ArchiYAML/wiki/Examples) for the two-project setup.

## Install the CLI

Use Python 3.11 or newer. From a checkout in a POSIX shell, run the following.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install .
archiyaml validate tests/fixtures/orders.yaml --strict
```

A successful validation exits with status zero. On Windows, activate the environment with `.\.venv\Scripts\Activate.ps1` in PowerShell. For an installed release, follow the [wheel download and verification steps](https://github.com/Endeavoury/ArchiYAML/wiki/Releases#download-a-version) and [wheel installation](https://github.com/Endeavoury/ArchiYAML/wiki/Releases#install-the-skills).

## Deploy release packages

| Environment | Procedure | Check |
| --- | --- | --- |
| Docker without a checkout | [Load the two release archives](https://github.com/Endeavoury/ArchiYAML/wiki/Releases#docker) | Populate the model directory and check the API listing. |
| Kubernetes | [Install the chart](https://github.com/Endeavoury/ArchiYAML/wiki/Releases#kubernetes-and-helm) using Helm and a configured cluster context. | Mount a claim with model files and port-forward the services. |
| Static preview | [Build the site](https://github.com/Endeavoury/ArchiYAML/wiki/Viewer#github-pages) with the CLI and Node.js. | Serve the generated directory over HTTP and open both examples. |

Review the [security boundaries](https://github.com/Endeavoury/ArchiYAML/wiki/Security-architecture) before granting other people access. For failures, see [troubleshooting](https://github.com/Endeavoury/ArchiYAML/wiki/Troubleshooting).

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/installation.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
