# Path

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/technology/Path.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**Path** · ArchiMate 3.2 element · `technology`

A connection through which technology participants can exchange data, energy or physical material.

## When to use it

Which participants are connected for exchange?

**Related kind** · [CommunicationNetwork](https://github.com/Endeavoury/ArchiYAML/wiki/CommunicationNetwork) — The infrastructure and behavior connecting devices or system software to carry and route data.

## Example

A redundant 1,000 Mbps uplink connects the depot to remote systems. Model the connection when tracing which sites can exchange data.

Save this resource as `path.yaml` in the directory named by `spec.elements`. Add `path.yaml` to a view’s `nodes` and use `path` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: Path
metadata:
  name: path
  title: Depot uplink
  description: A connection through which technology participants can exchange data,
    energy or physical material.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/Path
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
    bandwidthMbps: 1000
    redundant: true
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe Path
archiyaml template Path --output path.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 9.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/Path/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
