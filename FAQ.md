# Frequently asked questions

## Can I try the viewer without installing anything?

Yes. Open the [Google demo](https://endeavoury.github.io/ArchiYAML/) and use the header picker to switch to [US Intelligence](https://endeavoury.github.io/ArchiYAML/intelligence/). The public viewer uses prebuilt snapshots. To open your own YAML, use the [local installation](https://github.com/Endeavoury/ArchiYAML/wiki/Installation).

## Where do I start a new model?

Start with the [first diagram guide](https://github.com/Endeavoury/ArchiYAML/wiki/Getting-started). Choose a question, define the elements involved and connect them with a named relationship. Use the [type reference](https://github.com/Endeavoury/ArchiYAML/wiki/Type-reference) for templates and the [glossary](https://github.com/Endeavoury/ArchiYAML/wiki/Glossary) for terminology.

## Can one element appear in several diagrams?

Yes. Reference the same filename in each view. Change its title once in the element file. Keep its ID stable so relationships and saved links continue to resolve. See [modeling guidelines](https://github.com/Endeavoury/ArchiYAML/wiki/Modeling-guidelines).

## Why does strict validation reject a diagram that renders?

Drawing an arrow only requires enough information to display it. Strict validation also requires a documented rule for the source kind, relationship kind and target kind. Check [coverage](https://github.com/Endeavoury/ArchiYAML/wiki/ArchiMate-coverage) before changing the model.

## Why can a colleague see a mounted project but not my upload?

A mounted project is readable by clients with access to the service. An upload exists for a single request. To share a project, review the complete folder and publish it to the intended workspace. See [security architecture](https://github.com/Endeavoury/ArchiYAML/wiki/Security-architecture).

## Can an AI assistant edit a model?

The authoring skill can write local YAML when its client has workspace permission. The HTTP MCP server provides read-only access to mounted projects and the optional SQLite workspace. A separate [local MCP editor](https://github.com/Endeavoury/ArchiYAML/wiki/Workspace#edit-through-mcp) can preview and apply a confirmed rename in SQLite. See [AI integration](https://github.com/Endeavoury/ArchiYAML/wiki/AI-integration).

## Can I use ArchiYAML for client work?

The [license](https://github.com/Endeavoury/ArchiYAML/wiki/License#your-work-and-third-party-rights) distinguishes your models and exported diagrams from distributing the software or hosting it for third parties. Review the [permission process](https://github.com/Endeavoury/ArchiYAML/wiki/License#separate-products-and-services) before offering a product or hosted service.

## How do I suggest a change?

Use the [support guide](https://github.com/Endeavoury/ArchiYAML/wiki/Support) to choose a template. Include a small example and a way to check the outcome. For security concerns, use [private reporting](https://github.com/Endeavoury/ArchiYAML/wiki/Security-policy#report-a-vulnerability).

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/FAQ.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
