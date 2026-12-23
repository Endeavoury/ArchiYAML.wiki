# Technology Function

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/technology/TechnologyFunction.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**TechnologyFunction** · ArchiMate 3.2 element · `technology`

A related set of infrastructure operations performed by a technology resource.

## When to use it

What operational responsibility does the infrastructure perform?

**Related kind** · [TechnologyService](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyService) — Defined infrastructure behavior offered to consumers through the technology environment.

## Example

Packet filtering applies a default-deny policy and logs dropped packets. This groups the recurring behavior of the network controls.

Save this resource as `technology-function.yaml` in the directory named by `spec.elements`. Add `technology-function.yaml` to a view’s `nodes` and use `technology-function` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: TechnologyFunction
metadata:
  name: technology-function
  title: Packet filtering
  description: A related set of infrastructure operations performed by a technology
    resource.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/TechnologyFunction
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
    policy: default-deny
    logDrops: true
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe TechnologyFunction
archiyaml template TechnologyFunction --output technology-function.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 10.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/TechnologyFunction/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
