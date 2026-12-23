# Influence

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/dependency/Influence.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**Influence** · ArchiMate 3.2 relationship · `dependency`

A factor affects how a motivation element is achieved or implemented.

## When to use it

What affects the attainment of the target?

**Related kind** · [Triggering](https://github.com/Endeavoury/ArchiYAML/wiki/Triggering) — One occurrence or behavior precedes or causes another in time.

## Example

Rising delivery costs increase pressure to deliver faster because delays add expense. The example records a positive influence with `+`.

| Field | Role | Example endpoint | Kind |
| --- | --- | --- | --- |
| `spec.source` | influencing factor | [Rising delivery costs](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationship-elements/cost.yaml) (`cost`) | [Driver](https://github.com/Endeavoury/ArchiYAML/wiki/Driver) |
| `spec.target` | affected motivation | [Faster delivery](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationship-elements/speed.yaml) (`speed`) | [Goal](https://github.com/Endeavoury/ArchiYAML/wiki/Goal) |

`spec.strength` — Qualitative effect on the target. Allowed values are `--`, `-`, `0`, `+`, `++`.

Add the list item to `spec.relationships` in your manifest, as in the [complete relationship example](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationships.yaml). Use endpoint IDs without the `.yaml` extension. Show the link in a view with `ref: influence` in `edges` and include both endpoints in `nodes`.

```yaml
- apiVersion: archiyaml/v1
  kind: Influence
  metadata:
    name: influence
    title: Rising delivery costs → Faster delivery
    description: A factor affects how a motivation element is achieved or implemented.
    labels:
      domain: logistics
      portfolio: delivery
    annotations:
      example.org/review-cycle: quarterly
      archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/Influence
    tags:
    - orders
    - dependency
    links:
    - title: Architecture handbook
      url: https://example.org/docs/fulfillment
  spec:
    source: cost
    target: speed
    strength: +
    owner: enterprise-architecture
    system: order-fulfillment
    lifecycle: production
    properties:
      rationale: Delays increase the cost of each delivery
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe Influence
archiyaml template Influence --output influence.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 2.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/Influence/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
