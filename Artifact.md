# Artifact

[All kinds](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-examples) · [YAML template](https://github.com/Endeavoury/ArchiYAML/blob/master/src/contract/templates/technology/Artifact.yaml) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

**Artifact** · ArchiMate 3.2 element · `technology`

A concrete data item used or produced when software is built, deployed or operated.

## When to use it

What file, image or other implementation item is built or deployed?

**Related kind** · [DataObject](https://github.com/Endeavoury/ArchiYAML/wiki/DataObject) — Information arranged in a form that software can process automatically.

## Example

The scanner firmware image is a binary file released as version 2.1.0. Technicians deploy that specific image to devices.

Save this resource as `artifact.yaml` in the directory named by `spec.elements`. Add `artifact.yaml` to a view’s `nodes` and use `artifact` as the ID in relationships.

```yaml
apiVersion: archiyaml/v1
kind: Artifact
metadata:
  name: artifact
  title: Scanner firmware image
  description: A concrete data item used or produced when software is built, deployed
    or operated.
  labels:
    domain: logistics
    portfolio: delivery
  annotations:
    example.org/review-cycle: quarterly
    archiyaml.io/kind-ref: archiyaml://catalog/archimate/3.2/Artifact
  tags:
  - orders
  - technology
  links:
  - title: Architecture handbook
    url: https://example.org/docs/fulfillment
spec:
  group: technology
  owner: infrastructure
  system: order-fulfillment
  lifecycle: production
  properties:
    mediaType: application/octet-stream
    release: 2.1.0
```

## Adapt the template

Choose a unique `metadata.name` and a descriptive `metadata.title`. Replace the sample owner, labels, links and `spec.properties` with project data or remove the optional fields.

```sh
archiyaml describe Artifact
archiyaml template Artifact --output artifact.yaml
```

Run the commands in a scratch directory with the [CLI installed](https://github.com/Endeavoury/ArchiYAML/wiki/Installation#install-the-cli). The template command creates a new file and refuses to overwrite an existing one.

[Vocabulary source](https://github.com/Endeavoury/ArchiYAML/wiki/Sources#kind-definitions-and-provenance) · The Open Group, N221, p. 10.

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/Artifact/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
