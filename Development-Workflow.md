# Development Workflow

## Current Workflow

Development follows a utility-based Behavior Tree architecture.

### 1. Implement Behavior Nodes

Features are implemented as reusable Behavior Tree nodes.

Examples:

* `FindBlockNode`
* `MoveToBlockNode`
* `AttackNode`
* `PickUpItemNode`
* `LocateStrongholdNode`

Each node performs a single well-defined action.

---

### 2. Create Score Functions

Every high-level behavior is paired with a score function that determines when it should run.

Examples:

* `collectFeathersScore`
* `findFortressScore`
* `destroyEndCrystalScore`
* `getPumpkinHelmetScore`

Score functions evaluate the current world state, inventory, mission progress, and nearby entities.

---

### 3. Assemble Profile Candidates

Nodes are combined into behavior sequences and registered as candidates within a profile.

Examples:

* Overworld Profile
* Nether Profile
* Hostile Combat Profile
* End Profile

Each candidate consists of:

* A behavior tree node
* A utility score function

---

### 4. Utility-Based Decision Making

The active profile evaluates all candidates continuously.

The Utility Selector:

1. Calculates scores for all candidates.
2. Selects the highest-scoring behavior.
3. Executes the corresponding behavior tree.
4. Re-evaluates priorities on every tick.

This allows the bot to dynamically switch tasks based on changing conditions.

---

### 5. Mission-Driven Progression

Long-term objectives are controlled through mission state.

Examples:

* Entering the Nether
* Acquiring Ender Pearls
* Collecting Blaze Rods
* Locating a Stronghold
* Activating the End Portal
* Fighting the Ender Dragon

Mission flags and state variables influence utility scores and behavior selection.

---

## Advantages

### Autonomous Decision Making

The bot can determine what action should be performed next without explicit instructions.

### Dynamic Prioritization

Higher-priority behaviors automatically interrupt lower-priority activities.

Examples:

* Defending against attackers
* Picking up important loot
* Equipping required gear

### Modular Design

New behaviors can be added by:

1. Creating a node or sequence.
2. Implementing a score function.
3. Registering a new profile candidate.

No changes to the core decision-making system are required.

### Profile-Based Specialization

Different profiles can focus on different gameplay stages:

* Overworld
* Nether
* Hostile Combat
* End

Each profile exposes its own set of utility-driven behaviors while sharing common Behavior Tree infrastructure.
