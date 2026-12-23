# Business Interface

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/business/BusinessInterface.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**BusinessInterface** · ArchiMate 3.2 element · `business`

A channel or contact point through which consumers reach a business service.

## When to use it

Where or how does the customer access the service?

**Related kind** · [BusinessService](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessService) — Defined business behavior made available by an actor, role or collaboration to its environment.

## Example

Customers reach the service desk by phone in English or Dutch. The desk is their point of access to support.

Save this resource as `business-interface.yaml` in the directory named by `spec.elements`. Add `business-interface.yaml` to a view’s `nodes` and use `business-interface` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: BusinessInterface
metadata:
  name: business-interface
  title: Service desk
  description: A channel or contact point through which consumers reach a business
    service.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/BusinessInterface
  tags:
  - orders
  - business
  links:
  - title: Architecture handbook
    url: https://example.org/docs/fulfillment
spec:
  group: business
  owner: fulfillment-operations
  system: order-fulfillment
  lifecycle: production
  properties:
    channel: phone
    languages:
    - en
    - nl
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe BusinessInterface
archiyaml template BusinessInterface --output business-interface.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 6.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/BusinessInterface/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
