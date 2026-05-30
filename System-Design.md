# System Design

## Architecture Overview

The bot is built around a **Behavior Tree (BT)** architecture combined with a **Utility AI scoring system**.

Instead of executing large procedural functions, the bot continuously evaluates its environment and selects the most appropriate behavior based on priorities and world state.

The system is designed to be modular, extensible, and capable of supporting multiple game progression stages.

---

## Profiles

The bot is divided into 3 main behavioral profiles:

- **Overworld** Profile
- **Nether** Profile
- **End** Profile

Each profile contains its own set of behaviors, priorities, and utility candidates.

Only one profile is active at a time, allowing the bot to switch between completely different decision-making systems depending on its current objective.

Examples:
- Overworld → gathering resources, crafting, exploration
- Nether → portal navigation, Blaze farming, Piglin bartering
- End → final fight preparation, stronghold activation

---

## Behavior Tree Structure

The bot's behavior is composed of reusable Behavior Tree nodes.

### Action Nodes

Perform an action in the world.

Examples:
- FindMobNode
- AttackNode
- RangedAttackNode
- MoveToBlockNode
- PickUpItemNode
- EnterPortalNode

### Condition Nodes

Evaluate world or internal state before allowing execution.

Examples:
- CheckNetherDimensionNode
- CheckEquipmentNode
- Health checks
- Inventory checks

### Decorators

Modify the behavior of child nodes by adding conditions or additional logic.

Example:
- ConditionNode

### Sequences

Sequences execute child nodes in order.
A sequence succeeds only if all child nodes succeed.

Example - **Find Blaze Spawner Sequence**:
> Check equipment
-> Equip armor
-> Find blaze spawner
-> Move to blaze spawner

---

## Utility-Based Decision System

At the top level, the bot uses a **Utility Selector**.
Each possible behavior provides a score through a dedicated scoring function.

Examples:
- enterNetherScore()
- findFortressScore()
- findBlazeSpawnerScore()
- huntBlazeScore()
- lootBlazeRodsScore()

The Utility Selector evaluates all available candidates and executes the "**highest-scoring** behavior.

This allows the bot to _dynamically adapt_ to changing situations in the environment without relying on _hardcoded_ sequential execution chains.

---

## State System (Blackboard)

A centralized shared state object acts as the Behavior Tree blackboard.

The state stores:

### Targets
- `currentTarget`
- `lootTarget`
- `blockTarget`
- `blazeSpawnerBlock`

### Mission Data
- `activeProfile`
- `enterNetherRequested`
- `findFortressRequested`
- `findBlazeSpawnerRequested`
- `blazeHuntingRequested`
- `targetBlazeRods`

### Runtime Information
- `isEating`
- sensor data
- cached entities
- cached items

All nodes read and modify this shared state when making decisions.

---

## Sensors

Sensors continuously collect information from the game world and update the blackboard.

Examples:
- Nearby entities
- Dropped items
- World state
- Mob detection

This avoids expensive world scans every Behavior Tree tick and provides a centralized source of information for all nodes.

---

## Commands

Player chat commands act as high-level mission triggers.

Examples:

- `start`
- `stop`
- `nether`
- `enter nether`
- `find fortress`
- `find blaze spawner`
- `collect rods <amount>`

Commands do not directly execute gameplay logic.
Instead, they modify mission state, which influences utility scores and Behavior Tree decisions.

This keeps command handling separate from autonomous behavior execution.

For more info on available commands check Page [Bot functionalities](https://github.com/Tucan4U/Prog.-Ing.-Minecraft-Bot/wiki/Bot-Functionalities)

---

## Utility and Helper Systems

Several utility modules support the Behavior Tree.
> Combat Utilities

> Inventory utilities

> Nether Utilities

These utilities provide reusable functionality while keeping Behavior Tree nodes focused on decision-making.

---

## Decision Flow

The bot continuously performs the following cycle:

1. Sensors update world information
2. State is updated
3. Active profile is selected
4. Utility scores are evaluated
5. Highest-scoring behavior is chosen
6. Corresponding Behavior Tree sequence executes
7. State changes trigger new decisions

This creates a reactive AI capable of adapting to combat, survival needs, exploration, and progression objectives in real time.

--- 

## Future Expansion

Planned additions include:

- Boss encounters
- Smarter path safety evaluation
- Resource economy management
- Multi-stage progression planning

The current architecture is designed so new behaviors can be added by creating new nodes, sequences, profiles, and scoring functions without modifying the core decision-making framework.

---