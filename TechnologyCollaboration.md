# Technology Collaboration

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/technology/TechnologyCollaboration.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**TechnologyCollaboration** · ArchiMate 3.2 element · `technology`

A combination of infrastructure participants organized to perform technology behavior together.

## When to use it

Which infrastructure resources cooperate as a unit?

**Related kind** · [TechnologyInteraction](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyInteraction) — An infrastructure operation performed jointly by multiple technology participants.

## Example

Three storage replicas operate as a cluster. Two replicas must agree to reach quorum.

Save this resource as `technology-collaboration.yaml` in the directory named by `spec.elements`. Add `technology-collaboration.yaml` to a view’s `nodes` and use `technology-collaboration` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: TechnologyCollaboration
metadata:
  name: technology-collaboration
  title: Storage cluster
  description: A combination of infrastructure participants organized to perform technology
    behavior together.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/TechnologyCollaboration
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
    replicas: 3
    quorum: 2
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe TechnologyCollaboration
archiyaml template TechnologyCollaboration --output technology-collaboration.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 9.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/TechnologyCollaboration/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
