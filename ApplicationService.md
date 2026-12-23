# Application Service

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/application/ApplicationService.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**ApplicationService** · ArchiMate 3.2 element · `application`

Defined application behavior made available to consumers independently of the component that implements it or the interface used to reach it.

## When to use it

What functionality can a user or another system consume?

**Related kind** · [ApplicationInterface](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationInterface) — A point where users, other applications or nodes can access application services.

## Example

Order tracking lets callers request shipment status. The team describes the service with availability and response-time targets.

Save this resource as `application-service.yaml` in the directory named by `spec.elements`. Add `application-service.yaml` to a view’s `nodes` and use `application-service` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: ApplicationService
metadata:
  name: application-service
  title: Order tracking
  description: Defined application behavior made available to consumers independently
    of the component that implements it or the interface used to reach it.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/ApplicationService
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
    availabilityPercent: 99.9
    latencyP95Ms: 250
    supportWindow: 24x7
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe ApplicationService
archiyaml template ApplicationService --output application-service.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 8.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/ApplicationService/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
