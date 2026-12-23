# Plateau

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/implementation_migration/Plateau.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**Plateau** · ArchiMate 3.2 element · `implementation_migration`

An architecture configuration that remains relatively stable for a period of time.

## When to use it

Which architecture state holds during this period?

**Related kind** · [Gap](https://github.com/Endeavoury/ArchiYAML/wiki/Gap) — A stated difference between two relatively stable architecture states.

## Example

From June 2026, automated dispatch becomes the depot’s operating baseline. Use this state to compare the architecture before and after rollout.

Save this resource as `plateau.yaml` in the directory named by `spec.elements`. Add `plateau.yaml` to a view’s `nodes` and use `plateau` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: Plateau
metadata:
  name: plateau
  title: Automated dispatch baseline
  description: An architecture configuration that remains relatively stable for a
    period of time.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/Plateau
  tags:
  - orders
  - implementation-migration
  links:
  - title: Architecture handbook
    url: https://example.org/docs/fulfillment
spec:
  group: implementation_migration
  owner: delivery-program
  system: order-fulfillment
  lifecycle: production
  properties:
    effectiveFrom: '2026-06-01'
    scope: depot-operations
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe Plateau
archiyaml template Plateau --output plateau.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 12.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/Plateau/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
