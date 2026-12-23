# Node

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/technology/Node.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**Node** · ArchiMate 3.2 element · `technology`

A computational or physical resource that hosts, manipulates or interacts with other resources in the technology environment.

## When to use it

What resource hosts or handles the deployed workload?

**Related kind** · [Device](https://github.com/Endeavoury/ArchiYAML/wiki/Device) — Physical computing equipment capable of storing or running deployed software and artifacts.

## Example

The depot server provides eight CPU cores and 32 GiB of memory. Use it as the execution environment for deployed software.

Save this resource as `node.yaml` in the directory named by `spec.elements`. Add `node.yaml` to a view’s `nodes` and use `node` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: Node
metadata:
  name: node
  title: Depot server
  description: A computational or physical resource that hosts, manipulates or interacts
    with other resources in the technology environment.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/Node
  tags:
  - orders
  - technology
  links:
  - title: Architecture handbook
    url: https://example.org/docs/fulfillment
spec:
  group: technology
  owner: infrastructure
  system: order-fulfillment
  lifecycle: production
  properties:
    cpuCores: 8
    memoryGiB: 32
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe Node
archiyaml template Node --output node.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 9.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/Node/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
