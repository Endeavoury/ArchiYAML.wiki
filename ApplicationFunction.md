# Application Function

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/application/ApplicationFunction.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**ApplicationFunction** · ArchiMate 3.2 element · `application`

Automated behavior performed by an application component to carry out a responsibility.

## When to use it

What does the component do internally?

**Related kind** · [ApplicationService](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationService) — Defined application behavior made available to consumers independently of the component that implements it or the interface used to reach it.

## Example

The tracking backend calculates an estimated arrival time from the route and departure time. The calculation can be reused in several workflows.

Save this resource as `application-function.yaml` in the directory named by `spec.elements`. Add `application-function.yaml` to a view’s `nodes` and use `application-function` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: ApplicationFunction
metadata:
  name: application-function
  title: Compute arrival time
  description: Automated behavior performed by an application component to carry out
    a responsibility.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/ApplicationFunction
  tags:
  - orders
  - application
  links:
  - title: Architecture handbook
    url: https://example.org/docs/fulfillment
spec:
  group: application
  owner: order-platform
  system: order-fulfillment
  lifecycle: production
  properties:
    inputs:
    - route
    - departure
    output: estimated-arrival
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe ApplicationFunction
archiyaml template ApplicationFunction --output application-function.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 8.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/ApplicationFunction/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
