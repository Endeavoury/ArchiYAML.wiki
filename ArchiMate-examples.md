# ArchiMate examples

Choose a kind to see its definition, modeling guidance and a worked YAML example. The examples follow an order from purchase through dispatch and delivery.

[Elements](#elements) · [Junctions](#junctions) · [Relationships](#relationships) · [Combined reference](https://github.com/Endeavoury/ArchiYAML/wiki/Type-reference) · [Resource fields](https://github.com/Endeavoury/ArchiYAML/wiki/YAML-resources)

## Elements

### Motivation

| Kind | Modeling question | Example |
| --- | --- | --- |
| [Stakeholder](https://github.com/Endeavoury/ArchiYAML/wiki/Stakeholder) | Whose concerns should guide the change? | [Operations director](https://github.com/Endeavoury/ArchiYAML/wiki/Stakeholder#example) |
| [Driver](https://github.com/Endeavoury/ArchiYAML/wiki/Driver) | What is prompting the organization to act? | [Rising delivery costs](https://github.com/Endeavoury/ArchiYAML/wiki/Driver#example) |
| [Assessment](https://github.com/Endeavoury/ArchiYAML/wiki/Assessment) | What did analysis of the current situation reveal? | [Manual dispatch causes delays](https://github.com/Endeavoury/ArchiYAML/wiki/Assessment#example) |
| [Goal](https://github.com/Endeavoury/ArchiYAML/wiki/Goal) | What should the organization achieve? | [Faster delivery](https://github.com/Endeavoury/ArchiYAML/wiki/Goal#example) |
| [Outcome](https://github.com/Endeavoury/ArchiYAML/wiki/Outcome) | What effect would we expect or observe? | [Orders delivered within two days](https://github.com/Endeavoury/ArchiYAML/wiki/Outcome#example) |
| [Principle](https://github.com/Endeavoury/ArchiYAML/wiki/Principle) | Which rule should guide every design in scope? | [Capture information once](https://github.com/Endeavoury/ArchiYAML/wiki/Principle#example) |
| [Requirement](https://github.com/Endeavoury/ArchiYAML/wiki/Requirement) | What must this system provide or satisfy? | [Send dispatch notifications](https://github.com/Endeavoury/ArchiYAML/wiki/Requirement#example) |
| [Constraint](https://github.com/Endeavoury/ArchiYAML/wiki/Constraint) | Which options or conditions are ruled out? | [No customer data outside the EU](https://github.com/Endeavoury/ArchiYAML/wiki/Constraint#example) |
| [Meaning](https://github.com/Endeavoury/ArchiYAML/wiki/Meaning) | What does this term signify to this audience? | [Shipped means carrier accepted](https://github.com/Endeavoury/ArchiYAML/wiki/Meaning#example) |
| [Value](https://github.com/Endeavoury/ArchiYAML/wiki/Value) | Why is this result valuable to its recipient? | [Peace of mind](https://github.com/Endeavoury/ArchiYAML/wiki/Value#example) |

### Strategy

| Kind | Modeling question | Example |
| --- | --- | --- |
| [Resource](https://github.com/Endeavoury/ArchiYAML/wiki/Resource) | What do we have available to use? | [Carrier fleet](https://github.com/Endeavoury/ArchiYAML/wiki/Resource#example) |
| [Capability](https://github.com/Endeavoury/ArchiYAML/wiki/Capability) | What can this party or system do? | [Order management](https://github.com/Endeavoury/ArchiYAML/wiki/Capability#example) |
| [ValueStream](https://github.com/Endeavoury/ArchiYAML/wiki/ValueStream) | Through which stages is value created for the recipient? | [Order to cash](https://github.com/Endeavoury/ArchiYAML/wiki/ValueStream#example) |
| [CourseOfAction](https://github.com/Endeavoury/ArchiYAML/wiki/CourseOfAction) | How will the organization use its abilities and assets to reach the goal? | [Consolidate shipments](https://github.com/Endeavoury/ArchiYAML/wiki/CourseOfAction#example) |

### Business

| Kind | Modeling question | Example |
| --- | --- | --- |
| [BusinessActor](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessActor) | Who performs the work? | [North depot](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessActor#example) |
| [BusinessRole](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessRole) | In what capacity does the actor participate? | [Dispatcher](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessRole#example) |
| [BusinessCollaboration](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessCollaboration) | Which parties form the working partnership? | [Carrier alliance](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessCollaboration#example) |
| [BusinessInterface](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessInterface) | Where or how does the customer access the service? | [Service desk](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessInterface#example) |
| [BusinessProcess](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessProcess) | What happens in sequence to produce the result? | [Fulfill order](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessProcess#example) |
| [BusinessFunction](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessFunction) | Which work belongs together because it uses the same expertise? | [Logistics planning](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessFunction#example) |
| [BusinessInteraction](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessInteraction) | What do the business participants do together? | [Negotiate delivery slot](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessInteraction#example) |
| [BusinessEvent](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessEvent) | What business fact just became true? | [Order received](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessEvent#example) |
| [BusinessService](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessService) | What business behavior can a consumer request or receive? | [Home delivery](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessService#example) |
| [BusinessObject](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessObject) | Which business concept does the work concern? | [Sales order](https://github.com/Endeavoury/ArchiYAML/wiki/BusinessObject#example) |
| [Contract](https://github.com/Endeavoury/ArchiYAML/wiki/Contract) | What terms govern the offering? | [Carrier agreement](https://github.com/Endeavoury/ArchiYAML/wiki/Contract#example) |
| [Representation](https://github.com/Endeavoury/ArchiYAML/wiki/Representation) | How is the business information presented to someone? | [Printed receipt](https://github.com/Endeavoury/ArchiYAML/wiki/Representation#example) |
| [Product](https://github.com/Endeavoury/ArchiYAML/wiki/Product) | What does the customer obtain as one offering? | [Express delivery subscription](https://github.com/Endeavoury/ArchiYAML/wiki/Product#example) |

### Application

| Kind | Modeling question | Example |
| --- | --- | --- |
| [ApplicationComponent](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationComponent) | Which software unit implements this behavior? | [Tracking backend](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationComponent#example) |
| [ApplicationCollaboration](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationCollaboration) | Which application components work as a unit? | [Dispatch integration](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationCollaboration#example) |
| [ApplicationInterface](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationInterface) | Through which API, screen or endpoint is functionality reached? | [Tracking API](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationInterface#example) |
| [ApplicationFunction](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationFunction) | What does the component do internally? | [Compute arrival time](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationFunction#example) |
| [ApplicationProcess](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationProcess) | Which automated steps produce the result and in what order? | [Synchronize shipments](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationProcess#example) |
| [ApplicationInteraction](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationInteraction) | What exchange or operation do the components perform jointly? | [Exchange manifests](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationInteraction#example) |
| [ApplicationEvent](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationEvent) | What changed in the application? | [Shipment saved](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationEvent#example) |
| [ApplicationService](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationService) | What functionality can a user or another system consume? | [Order tracking](https://github.com/Endeavoury/ArchiYAML/wiki/ApplicationService#example) |
| [DataObject](https://github.com/Endeavoury/ArchiYAML/wiki/DataObject) | Which logical data structure does the software process? | [Tracking record](https://github.com/Endeavoury/ArchiYAML/wiki/DataObject#example) |

### Technology

| Kind | Modeling question | Example |
| --- | --- | --- |
| [Node](https://github.com/Endeavoury/ArchiYAML/wiki/Node) | What resource hosts or handles the deployed workload? | [Depot server](https://github.com/Endeavoury/ArchiYAML/wiki/Node#example) |
| [Device](https://github.com/Endeavoury/ArchiYAML/wiki/Device) | Which tangible IT hardware is involved? | [Handheld scanner](https://github.com/Endeavoury/ArchiYAML/wiki/Device#example) |
| [SystemSoftware](https://github.com/Endeavoury/ArchiYAML/wiki/SystemSoftware) | What software provides the operating or execution environment? | [Linux](https://github.com/Endeavoury/ArchiYAML/wiki/SystemSoftware#example) |
| [TechnologyCollaboration](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyCollaboration) | Which infrastructure resources cooperate as a unit? | [Storage cluster](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyCollaboration#example) |
| [TechnologyInterface](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyInterface) | Where does the consumer connect to the infrastructure service? | [Storage endpoint](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyInterface#example) |
| [Path](https://github.com/Endeavoury/ArchiYAML/wiki/Path) | Which participants are connected for exchange? | [Depot uplink](https://github.com/Endeavoury/ArchiYAML/wiki/Path#example) |
| [CommunicationNetwork](https://github.com/Endeavoury/ArchiYAML/wiki/CommunicationNetwork) | What network transports the data? | [Depot LAN](https://github.com/Endeavoury/ArchiYAML/wiki/CommunicationNetwork#example) |
| [TechnologyFunction](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyFunction) | What operational responsibility does the infrastructure perform? | [Packet filtering](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyFunction#example) |
| [TechnologyProcess](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyProcess) | Which infrastructure steps lead to the operational result? | [Restore backup](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyProcess#example) |
| [TechnologyInteraction](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyInteraction) | What do the infrastructure resources do together? | [Replicate blocks](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyInteraction#example) |
| [TechnologyEvent](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyEvent) | What changed in the infrastructure? | [Disk full](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyEvent#example) |
| [TechnologyService](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyService) | What infrastructure functionality can another participant consume? | [Object storage](https://github.com/Endeavoury/ArchiYAML/wiki/TechnologyService#example) |
| [Artifact](https://github.com/Endeavoury/ArchiYAML/wiki/Artifact) | What file, image or other implementation item is built or deployed? | [Scanner firmware image](https://github.com/Endeavoury/ArchiYAML/wiki/Artifact#example) |

### Physical

| Kind | Modeling question | Example |
| --- | --- | --- |
| [Equipment](https://github.com/Endeavoury/ArchiYAML/wiki/Equipment) | Which machine performs the physical work? | [Sorting belt](https://github.com/Endeavoury/ArchiYAML/wiki/Equipment#example) |
| [Facility](https://github.com/Endeavoury/ArchiYAML/wiki/Facility) | What physical structure accommodates the operation? | [Distribution center](https://github.com/Endeavoury/ArchiYAML/wiki/Facility#example) |
| [DistributionNetwork](https://github.com/Endeavoury/ArchiYAML/wiki/DistributionNetwork) | What carries goods or energy between sites? | [Rail network](https://github.com/Endeavoury/ArchiYAML/wiki/DistributionNetwork#example) |
| [Material](https://github.com/Endeavoury/ArchiYAML/wiki/Material) | What substance or energy is handled? | [Packing paper](https://github.com/Endeavoury/ArchiYAML/wiki/Material#example) |

### Implementation and migration

| Kind | Modeling question | Example |
| --- | --- | --- |
| [WorkPackage](https://github.com/Endeavoury/ArchiYAML/wiki/WorkPackage) | What work is budgeted and scheduled to deliver the change? | [Deploy tracking](https://github.com/Endeavoury/ArchiYAML/wiki/WorkPackage#example) |
| [Deliverable](https://github.com/Endeavoury/ArchiYAML/wiki/Deliverable) | What output can be handed over or accepted? | [Release package](https://github.com/Endeavoury/ArchiYAML/wiki/Deliverable#example) |
| [ImplementationEvent](https://github.com/Endeavoury/ArchiYAML/wiki/ImplementationEvent) | What milestone or transition has occurred in the change program? | [Pilot completed](https://github.com/Endeavoury/ArchiYAML/wiki/ImplementationEvent#example) |
| [Plateau](https://github.com/Endeavoury/ArchiYAML/wiki/Plateau) | Which architecture state holds during this period? | [Automated dispatch baseline](https://github.com/Endeavoury/ArchiYAML/wiki/Plateau#example) |
| [Gap](https://github.com/Endeavoury/ArchiYAML/wiki/Gap) | What differs between the baseline and target states? | [Missing tracking integration](https://github.com/Endeavoury/ArchiYAML/wiki/Gap#example) |

### Composite

| Kind | Modeling question | Example |
| --- | --- | --- |
| [Grouping](https://github.com/Endeavoury/ArchiYAML/wiki/Grouping) | What concepts belong together for this analysis? | [Dispatch domain](https://github.com/Endeavoury/ArchiYAML/wiki/Grouping#example) |
| [Location](https://github.com/Endeavoury/ArchiYAML/wiki/Location) | Where is the concept situated or the activity performed? | [Amsterdam](https://github.com/Endeavoury/ArchiYAML/wiki/Location#example) |

## Junctions

| Kind | Modeling question | Example |
| --- | --- | --- |
| [AndJunction](https://github.com/Endeavoury/ArchiYAML/wiki/AndJunction) | Must all branches participate? | [Parallel checks](https://github.com/Endeavoury/ArchiYAML/wiki/AndJunction#example) |
| [OrJunction](https://github.com/Endeavoury/ArchiYAML/wiki/OrJunction) | Can one or several branches participate? | [Eligible carriers](https://github.com/Endeavoury/ArchiYAML/wiki/OrJunction#example) |

## Relationships

### Structural

| Kind | Modeling question | Example |
| --- | --- | --- |
| [Composition](https://github.com/Endeavoury/ArchiYAML/wiki/Composition) | Which concept forms an integral part of this whole? | [Fulfill order → Pack order](https://github.com/Endeavoury/ArchiYAML/wiki/Composition#example) |
| [Aggregation](https://github.com/Endeavoury/ArchiYAML/wiki/Aggregation) | Which members are collected together? | [Regional operations → North depot](https://github.com/Endeavoury/ArchiYAML/wiki/Aggregation#example) |
| [Assignment](https://github.com/Endeavoury/ArchiYAML/wiki/Assignment) | Who performs the work or what hosts the item? | [North depot → Dispatcher](https://github.com/Endeavoury/ArchiYAML/wiki/Assignment#example) |
| [Realization](https://github.com/Endeavoury/ArchiYAML/wiki/Realization) | What concrete implementation makes this abstraction possible? | [Compute arrival time → Order tracking](https://github.com/Endeavoury/ArchiYAML/wiki/Realization#example) |

### Dependency

| Kind | Modeling question | Example |
| --- | --- | --- |
| [Serving](https://github.com/Endeavoury/ArchiYAML/wiki/Serving) | Which provider supports this consumer? | [Order tracking → Fulfill order](https://github.com/Endeavoury/ArchiYAML/wiki/Serving#example) |
| [Access](https://github.com/Endeavoury/ArchiYAML/wiki/Access) | What does the participant read or write? | [Fulfill order → Sales order](https://github.com/Endeavoury/ArchiYAML/wiki/Access#example) |
| [Influence](https://github.com/Endeavoury/ArchiYAML/wiki/Influence) | What affects the attainment of the target? | [Rising delivery costs → Faster delivery](https://github.com/Endeavoury/ArchiYAML/wiki/Influence#example) |
| [Association](https://github.com/Endeavoury/ArchiYAML/wiki/Association) | Is there a relevant link without a more precise relationship type? | [Dispatcher → Sales order](https://github.com/Endeavoury/ArchiYAML/wiki/Association#example) |

### Dynamic

| Kind | Modeling question | Example |
| --- | --- | --- |
| [Triggering](https://github.com/Endeavoury/ArchiYAML/wiki/Triggering) | What starts or precedes the next behavior? | [Order received → Fulfill order](https://github.com/Endeavoury/ArchiYAML/wiki/Triggering#example) |
| [Flow](https://github.com/Endeavoury/ArchiYAML/wiki/Flow) | What is transferred and between whom? | [Pack order → Ship order](https://github.com/Endeavoury/ArchiYAML/wiki/Flow#example) |

### Other

| Kind | Modeling question | Example |
| --- | --- | --- |
| [Specialization](https://github.com/Endeavoury/ArchiYAML/wiki/Specialization) | Which concept is the more specific case? | [Senior dispatcher → Dispatcher](https://github.com/Endeavoury/ArchiYAML/wiki/Specialization#example) |

---

[View source Markdown](https://github.com/Endeavoury/ArchiYAML/blob/master/docs/kinds/README.md) · [Wiki home](https://github.com/Endeavoury/ArchiYAML/wiki/Home)
