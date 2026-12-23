# Realization

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/structural/Realization.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**Realization** · ArchiMate 3.2 relationship · `structural`

A concrete concept helps create, maintain or implement a more abstract concept.

## When to use it

What concrete implementation makes this abstraction possible?

**Related kind** · [Serving](https://github.com/Endeavoury/ArchiYAML/wiki/Serving) — A provider makes its functionality available for use by a consumer.

## Example

Calculating arrival times implements part of the order tracking service. Start at the calculation and point to the service it helps deliver.

| Field | Role | Example endpoint | Kind |
| --- | --- | --- | --- |
| `spec.source` | concrete implementation | [Compute arrival time](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationship-elements/compute.yaml) (`compute`) | [ApplicationFunction](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationFunction) |
| `spec.target` | abstraction | [Order tracking](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationship-elements/tracking.yaml) (`tracking`) | [ApplicationService](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationService) |

Add the list item to `spec.relationships` in your manifest, as in the [complete relationship example](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationships.yaml). Use endpoint IDs without the `.yaml` extension. Show the link in a view with `ref: realization` in `edges` and include both endpoints in `nodes`.

```yaml
- apiVersion: archiyaml/v1
  kind: Realization
  metadata:
    name: realization
    title: Compute arrival time → Order tracking
    description: A concrete concept helps create, maintain or implement a more abstract
      concept.
    labels:
      domain: logistics
      portfolio: delivery
    annotations:
      example.org/review-cycle: quarterly
      archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/Realization
    tags:
    - orders
    - structural
    links:
    - title: Architecture handbook
      url: https://example.org/docs/fulfillment
  spec:
    source: compute
    target: tracking
    owner: enterprise-architecture
    system: order-fulfillment
    lifecycle: production
    properties:
      evidence: arrival-estimate-acceptance-test
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe Realization
archiyaml template Realization --output realization.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 2.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/Realization/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
