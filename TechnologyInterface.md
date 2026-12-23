# Technology Interface

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/technology/TechnologyInterface.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**TechnologyInterface** · ArchiMate 3.2 element · `technology`

An access point through which a consumer reaches an infrastructure service.

## When to use it

Where does the consumer connect to the infrastructure service?

**Related kind** · [TechnologyService](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyService) — Defined infrastructure behavior offered to consumers through the technology environment.

## Example

Clients connect to the storage endpoint over HTTPS on port 443. This is the access point for the storage service.

Save this resource as `technology-interface.yaml` in the directory named by `spec.elements`. Add `technology-interface.yaml` to a view’s `nodes` and use `technology-interface` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: TechnologyInterface
metadata:
  name: technology-interface
  title: Storage endpoint
  description: An access point through which a consumer reaches an infrastructure
    service.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/TechnologyInterface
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
    protocol: HTTPS
    port: 443
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe TechnologyInterface
archiyaml template TechnologyInterface --output technology-interface.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 9.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/TechnologyInterface/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
