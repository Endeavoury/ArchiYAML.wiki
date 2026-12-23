# Driver

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/motivation/Driver.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**Driver** · ArchiMate 3.2 element · `motivation`

A condition inside or outside the organization that creates pressure to set goals or make changes.

## When to use it

What is prompting the organization to act?

**Related kind** · [Assessment](https://github.com/Endeavoury/ArchiYAML/wiki/Assessment) — A conclusion reached by evaluating the enterprise in light of a driver.

## Example

The cost per shipment has risen by 12% over a year. That increase is the pressure behind a review of dispatch operations.

Save this resource as `driver.yaml` in the directory named by `spec.elements`. Add `driver.yaml` to a view’s `nodes` and use `driver` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: Driver
metadata:
  name: driver
  title: Rising delivery costs
  description: A condition inside or outside the organization that creates pressure
    to set goals or make changes.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/Driver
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
    metric: cost-per-shipment
    annualIncreasePercent: 12
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe Driver
archiyaml template Driver --output driver.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 3.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/Driver/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
