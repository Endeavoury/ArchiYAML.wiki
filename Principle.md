# Principle

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/motivation/Principle.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**Principle** · ArchiMate 3.2 element · `motivation`

A general expectation that guides design decisions across systems in a defined context.

## When to use it

Which rule should guide every design in scope?

**Related kind** · [Requirement](https://github.com/Endeavoury/ArchiYAML/wiki/Requirement) — A specific property or behavior needed from a particular system in the architecture.

## Example

The team agrees to capture shipment information once. Designers can apply this rule whenever a new screen would ask for data already on file.

Save this resource as `principle.yaml` in the directory named by `spec.elements`. Add `principle.yaml` to a view’s `nodes` and use `principle` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: Principle
metadata:
  name: principle
  title: Capture information once
  description: A general expectation that guides design decisions across systems in
    a defined context.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/Principle
  tags:
  - orders
  - motivation
  links:
  - title: Architecture handbook
    url: https://example.org/docs/fulfillment
spec:
  group: motivation
  owner: portfolio-office
  system: order-fulfillment
  lifecycle: production
  properties:
    rationale: Reduce rekeying
    exceptionAuthority: data-governance
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe Principle
archiyaml template Principle --output principle.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 4.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/Principle/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
