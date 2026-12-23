# Flow

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/dynamic/Flow.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**Flow** · ArchiMate 3.2 relationship · `dynamic`

Something passes from a sender to a receiver, such as a package, message or payment.

## When to use it

What is transferred and between whom?

**Related kind** · [Triggering](https://github.com/Endeavoury/ArchiYAML/wiki/Triggering) — One occurrence or behavior precedes or causes another in time.

## Example

Packing passes a parcel to shipping. The label identifies the packed goods that move between the two processes.

| Field | Role | Example endpoint | Kind |
| --- | --- | --- | --- |
| `spec.source` | sender | [Pack order](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationship-elements/pack.yaml) (`pack`) | [BusinessProcess](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessProcess) |
| `spec.target` | receiver | [Ship order](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationship-elements/ship.yaml) (`ship`) | [BusinessProcess](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessProcess) |

`spec.label` — Item transferred along the flow.

Add the list item to `spec.relationships` in your manifest, as in the [complete relationship example](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationships.yaml). Use endpoint IDs without the `.yaml` extension. Show the link in a view with `ref: flow` in `edges` and include both endpoints in `nodes`.

```yaml
- apiVersion: archiyaml/v1
  kind: Flow
  metadata:
    name: flow
    title: Pack order → Ship order
    description: Something passes from a sender to a receiver, such as a package,
      message or payment.
    labels:
      domain: logistics
      portfolio: delivery
    annotations:
      example.org/review-cycle: quarterly
      archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/Flow
    tags:
    - orders
    - dynamic
    links:
    - title: Architecture handbook
      url: https://example.org/docs/fulfillment
  spec:
    source: pack
    target: ship
    label: Packed goods
    owner: fulfillment-operations
    system: order-fulfillment
    lifecycle: production
    properties:
      unit: parcel
      frequency: per-order
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe Flow
archiyaml template Flow --output flow.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 2.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/Flow/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
