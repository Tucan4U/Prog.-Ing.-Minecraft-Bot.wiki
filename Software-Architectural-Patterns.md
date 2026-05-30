# Software Architectural Patterns

## Introduction

A good architectural pattern is important because the Minecraft bot has to handle many different tasks at the same time: navigation, combat, collecting resources, reacting to damage, preparing for the End/Nether, activating portals, and later handling the End fight.

Without a clear structure, this logic would quickly become a large and difficult-to-maintain set of conditions. By using suitable architectural patterns, the project becomes easier to extend, debug, and understand. The patterns help separate decision-making, shared state, and concrete bot actions into smaller and more manageable parts.

The main patterns used in the project are:

- Behavior Tree
- Utility AI / Utility Selector
- Blackboard Pattern

## Behavior Tree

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

## Utility Selector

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

## Blackboard Pattern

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
- Utility AI allows dynamic priority selection.
- Blackboard Pattern allows nodes to share information without being tightly coupled.

## Relation to Course Patterns

From the architectural patterns discussed in the course, our project is most similar to layered architecture. The project is divided into clear responsibility-based layers: sensors collect world information, state stores shared data, score functions decide priorities, profiles combine behaviors, and nodes execute concrete actions.

The Utility Selector also has a small similarity to the master-slave idea, because one central selector chooses which behavior node should execute. However, the project is not a strict master-slave architecture because the nodes are not separate processes or parallel workers; they are modular behavior components executed inside the same bot loop.

## Conclusion

The most important pattern in the project is the Behavior Tree, extended with Utility Selector logic. This architecture allows complex bot behavior to be built from smaller and easier-to-understand parts. It is especially useful for a Minecraft bot because the bot must constantly adapt to the environment and the current mission phase.