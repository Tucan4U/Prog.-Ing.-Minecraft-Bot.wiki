# Software Architectural Patterns

## Introduction

A good architectural pattern is important because the Minecraft bot has to handle many different tasks at the same time: navigation, combat, collecting resources, reacting to damage, preparing for the End/Nether, activating portals, and later handling the End fight.

Without a clear structure, this logic would quickly become a large and difficult-to-maintain set of conditions. By using suitable architectural patterns, the project becomes easier to extend, debug, and understand. The patterns help separate decision-making, shared state, and concrete bot actions into smaller and more manageable parts.


## Main Patterns Used in the Project

- Layered Architecture
- Behavior Tree
- Utility Selector
- Blackboard Pattern


### Layered Architecture

Our project does not strictly follow one specific architectural pattern, but it is most similar to layered architecture. Related responsibilities are grouped into separate parts of the project.

The project can be viewed through the following layers:

- `sensors/` collect information from the Minecraft world
- `state.js` stores shared data used by different parts of the bot
- `bt/scores/` decides which behavior has the highest priority
- `bt/profiles/` combines smaller behaviors into larger mission flows
- `bt/nodes/` executes concrete bot actions
- `utils/` and `behaviors/` contain reusable helper logic
- `index.js` initializes the bot, handles events, and runs the main loop

This fits layered architecture because each layer has a clearer responsibility and higher-level behavior depends on lower-level functionality.


### Layered View of the Bot Architecture


```mermaid
flowchart TD
    A["Minecraft World"] --> B["Sensors<br/>worldSensors.js"]
    B --> C["Shared State<br/>state.js"]
    C --> D["Score Functions<br/>bt/scores"]
    D --> E["Utility Selector<br/>utilitySelectorNode.js"]
    E --> F["Behavior Profiles<br/>bt/profiles"]
    F --> G["Behavior Nodes<br/>bt/nodes"]
    G --> H["Mineflayer Actions<br/>move, dig, attack, equip, activate"]
    H --> A
```

### Behavior Tree

The main architectural pattern in the project is the Behavior Tree. Instead of implementing the bot logic as one large chain of `if/else` statements, the behavior is split into smaller reusable nodes.

Examples of behavior nodes in the project:

- `FindBlockNode`
- `MoveToBlockNode`
- `FindMobNode`
- `MoveToMobNode`
- `AttackNode`
- `PickUpItemNode`
- `LocateStrongholdNode`
- `FillEndPortalFramesNode`

The base behavior tree structure is implemented in `bt/behaviorTree.js`, where the project defines `Node`, `Sequence`, and `Selector`.

For example, the pumpkin helmet behavior is built as a sequence/selector of smaller actions. The bot first checks if it already has a carved pumpkin, then tries to pick one up, then tries to mine an existing carved pumpkin, and only then tries to shear a normal pumpkin.


### Utility Selector

The project also uses a Utility Selector. Each possible behavior has a score function, and the bot selects the behavior with the highest score.

Examples of score functions:

- `pickUpEndPrepLootScore`
- `collectFeathersScore`
- `collectStringScore`
- `getPumpkinHelmetScore`
- `locateStrongholdScore`
- `activateEndPortalScore`
- `destroyEndCrystalScore`
- `defendSelfScore`

This is useful because the bot can have multiple possible goals at the same time. For example, it may need to collect string, equip armor, locate the stronghold, activate the portal, or defend itself. Utility scores allow the bot to choose the most important action at that moment.


### Blackboard Pattern

The project uses a shared `state.js` object, which acts as a blackboard. Different parts of the system read from and write to this shared state.

Examples of data stored in the blackboard:

- current attack target
- current block target
- loot target
- active mission profile
- mission phase
- stronghold search data
- End portal frame target

This allows one node to find information and another node to use it. For example, `FindBlockNode` can store a found block in `state.blockTarget`, and `MoveToBlockNode` can then use that same target to move toward it.


## Why These Patterns Fit the Project

A Minecraft bot works in a constantly changing environment. Mobs can appear, items can drop, the bot can take damage, paths can become blocked, and the current objective can change.

The selected patterns are suitable because:

- Behavior Tree keeps actions modular and reusable.
- Utility Selector allows dynamic priority selection.
- Blackboard Pattern allows nodes to share information without being tightly coupled.
- Layered Architecture separates responsibilities into clearer parts of the system.


## Relation to Course Patterns


Besides the overall project structure, some individual parts of the project also have similarities to other architectural patterns.

The Behavior Tree has a partial similarity to microservices only in the sense that complex behavior is split into smaller independent modules. However, it is not a real microservice architecture because the nodes are not separately deployed services and do not communicate over a network.

The Utility Selector has a partial similarity to the master-slave idea. The selector acts as a central coordinator that chooses which behavior node should run, while the nodes act as smaller task units. However, it is not a strict master-slave architecture because the nodes are executed inside the same bot loop and are not parallel workers.

The shared `state.js` object is closest to the Blackboard Pattern. It is also related to the Data Repository style, because different parts of the bot communicate through shared stored data.