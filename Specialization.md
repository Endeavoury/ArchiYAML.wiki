# Specialization

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/other/Specialization.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**Specialization** · ArchiMate 3.2 relationship · `other`

A specific concept is a particular kind of a more general concept.

## When to use it

Which concept is the more specific case?

**Related kind** · [Composition](https://github.com/Endeavoury/ArchiYAML/wiki/Composition) — A whole includes a constituent as an integral part of its structure.

## Example

A senior dispatcher has the responsibilities of a dispatcher and can also approve exceptions. Start with the more specific role.

| Field | Role | Example endpoint | Kind |
| --- | --- | --- | --- |
| `spec.source` | specific concept | [Senior dispatcher](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationship-elements/senior.yaml) (`senior`) | [BusinessRole](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessRole) |
| `spec.target` | general concept | [Dispatcher](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationship-elements/dispatcher.yaml) (`dispatcher`) | [BusinessRole](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessRole) |

Add the list item to `spec.relationships` in your manifest, as in the [complete relationship example](https://github.com/Endeavoury/ArchiYAML/blob/master/tests/fixtures/relationships.yaml). Use endpoint IDs without the `.yaml` extension. Show the link in a view with `ref: specialization` in `edges` and include both endpoints in `nodes`.

```yaml
- apiVersion: archiyaml/v1
  kind: Specialization
  metadata:
    name: specialization
    title: Senior dispatcher → Dispatcher
    description: A specific concept is a particular kind of a more general concept.
    labels:
      domain: logistics
      portfolio: delivery
    annotations:
      example.org/review-cycle: quarterly
      archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/Specialization
    tags:
    - orders
    - other
    links:
    - title: Architecture handbook
      url: https://example.org/docs/fulfillment
  spec:
    source: senior
    target: dispatcher
    owner: enterprise-architecture
    system: order-fulfillment
    lifecycle: production
    properties:
      additionalAuthority: approve-exceptions
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe Specialization
archiyaml template Specialization --output specialization.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 2.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/Specialization/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
