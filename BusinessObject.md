# Business Object

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/business/BusinessObject.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**BusinessObject** · ArchiMate 3.2 element · `business`

A concept in the business domain that participants reason about or act upon.

## When to use it

Which business concept does the work concern?

**Related kind** · [DataObject](https://github.com/Endeavoury/ArchiYAML/wiki/DataObject) — Information arranged in a form that software can process automatically.

## Example

Sales and fulfillment refer to the same sales order by its order number. The business concept can have several digital and printed forms.

Save this resource as `business-object.yaml` in the directory named by `spec.elements`. Add `business-object.yaml` to a view’s `nodes` and use `business-object` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: BusinessObject
metadata:
  name: business-object
  title: Sales order
  description: A concept in the business domain that participants reason about or
    act upon.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/BusinessObject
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
    identifier: orderNumber
    classification: confidential
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe BusinessObject
archiyaml template BusinessObject --output business-object.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 7.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/BusinessObject/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
