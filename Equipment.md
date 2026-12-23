# Equipment

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/physical/Equipment.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**Equipment** · ArchiMate 3.2 element · `physical`

A machine, tool or instrument used to handle, transform, move or store physical materials.

## When to use it

Which machine performs the physical work?

**Related kind** · [Device](https://github.com/Endeavoury/ArchiYAML/wiki/Device) — Physical computing equipment capable of storing or running deployed software and artifacts.

## Example

A sorting belt handles up to 1,200 parcels per hour. Its maintenance interval affects depot capacity planning.

Save this resource as `equipment.yaml` in the directory named by `spec.elements`. Add `equipment.yaml` to a view’s `nodes` and use `equipment` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: Equipment
metadata:
  name: equipment
  title: Sorting belt
  description: A machine, tool or instrument used to handle, transform, move or store
    physical materials.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/Equipment
  tags:
  - orders
  - physical
  links:
  - title: Architecture handbook
    url: https://example.org/docs/fulfillment
spec:
  group: physical
  owner: depot-operations
  system: order-fulfillment
  lifecycle: production
  properties:
    capacityPerHour: 1200
    maintenanceDays: 30
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe Equipment
archiyaml template Equipment --output equipment.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 11.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/Equipment/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
