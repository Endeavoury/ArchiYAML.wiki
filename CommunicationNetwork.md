# Communication Network

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/technology/CommunicationNetwork.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**CommunicationNetwork** · ArchiMate 3.2 element · `technology`

The infrastructure and behavior connecting devices or system software to carry and route data.

## When to use it

What network transports the data?

**Related kind** · [Path](https://github.com/Endeavoury/ArchiYAML/wiki/Path) — A connection through which technology participants can exchange data, energy or physical material.

## Example

An Ethernet LAN connects depot devices in a star topology. Model the network when its infrastructure matters to the design.

Save this resource as `communication-network.yaml` in the directory named by `spec.elements`. Add `communication-network.yaml` to a view’s `nodes` and use `communication-network` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: CommunicationNetwork
metadata:
  name: communication-network
  title: Depot LAN
  description: The infrastructure and behavior connecting devices or system software
    to carry and route data.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/CommunicationNetwork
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
    topology: star
    medium: ethernet
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe CommunicationNetwork
archiyaml template CommunicationNetwork --output communication-network.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 9.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/CommunicationNetwork/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
