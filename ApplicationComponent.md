# Application Component

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/application/ApplicationComponent.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**ApplicationComponent** · ArchiMate 3.2 element · `application`

A replaceable software module that packages application functionality along implementation boundaries.

## When to use it

Which software unit implements this behavior?

**Related kind** · [ApplicationFunction](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationFunction) — Automated behavior performed by an application component to carry out a responsibility.

## Example

The tracking backend is a Python application maintained in its own repository. It encapsulates the software that handles tracking requests.

Save this resource as `application-component.yaml` in the directory named by `spec.elements`. Add `application-component.yaml` to a view’s `nodes` and use `application-component` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: ApplicationComponent
metadata:
  name: application-component
  title: Tracking backend
  description: A replaceable software module that packages application functionality
    along implementation boundaries.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/ApplicationComponent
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
    runtime: python
    repository: https://example.org/orders/backend
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe ApplicationComponent
archiyaml template ApplicationComponent --output application-component.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 8.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/ApplicationComponent/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
