# Association

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/dependency/Association.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**Association** · ArchiMate 3.2 relationship · `dependency`

A connection whose meaning is unspecified or is outside the more specific relationship kinds.

## When to use it

Is there a relevant link without a more precise relationship type?

**Related kind** · [Serving](https://github.com/Endeavoury/ArchiYAML/wiki/Serving) — A provider makes its functionality available for use by a consumer.

## Example

The dispatch queue links a dispatcher to a sales order. This example gives the link a direction without asserting that the dispatcher edits the order.

| Field | Role | Example endpoint | Kind |
| --- | --- | --- | --- |
| `spec.source` | first concept | [Dispatcher](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationship-elements/dispatcher.yaml) (`dispatcher`) | [BusinessRole](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessRole) |
| `spec.target` | second concept | [Sales order](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationship-elements/order.yaml) (`order`) | [BusinessObject](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessObject) |

`spec.directed` — True for source to target direction (default undirected).

Add the list item to `spec.relationships` in your manifest, as in the [complete relationship example](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationships.yaml). Use endpoint IDs without the `.yaml` extension. Show the link in a view with `ref: association` in `edges` and include both endpoints in `nodes`.

```yaml
- apiVersion: archiyaml/v1
  kind: Association
  metadata:
    name: association
    title: Dispatcher → Sales order
    description: A connection whose meaning is unspecified or is outside the more
      specific relationship kinds.
    labels:
      domain: logistics
      portfolio: delivery
    annotations:
      example.org/review-cycle: quarterly
      archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/Association
    tags:
    - orders
    - dependency
    links:
    - title: Architecture handbook
      url: https://example.org/docs/fulfillment
  spec:
    source: dispatcher
    target: order
    directed: true
    owner: enterprise-architecture
    system: order-fulfillment
    lifecycle: production
    properties:
      context: dispatch-queue
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe Association
archiyaml template Association --output association.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 2.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/Association/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
