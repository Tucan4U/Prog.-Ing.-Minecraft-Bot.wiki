# Bot Functionalities

This page provides a detailed overview of the bot's currently implemented functionality, including command behavior, integration with the Behavior Tree system, and known limitations.

---

# Core Control Commands

## `start`

Starts the autonomous Behavior Tree execution loop.

Once enabled, the bot continuously:

1. Updates sensor information
2. Evaluates utility scores
3. Selects the highest-priority behavior
4. Executes the corresponding Behavior Tree sequence

The active profile determines which behaviors are available.

---

## `stop`

Immediately stops all autonomous behavior.

The command:

- Stops pathfinding
- Clears active goals
- Resets mission state
- Clears active targets
- Disables current Behavior Tree execution

Useful for interrupting combat, navigation, or progression tasks.

---

## `profile overworld`

Switches the active Behavior Tree profile to **Overworld**.

Typical behaviors include:

- Resource gathering
- Exploration
- Crafting
- Survival management

---

## `profile hostile`

Switches the active profile to **Hostile Combat**.

Prioritizes:

- Hostile mob detection
- Combat engagement
- Threat elimination

---

## `profile nether`

Switches the active profile to **Nether**.

Prioritizes Nether-specific progression behaviors such as:

- Entering the Nether
- Fortress discovery
- Blaze farming
- Rod collection

---

# Utility AI Mission Commands

Unlike older implementations, these commands do not directly execute gameplay logic.

Instead, they update mission state inside the shared blackboard, which affects utility scores. The Utility Selector then determines when the behavior should execute.

---

## `nether`

Starts the complete Nether progression workflow.

The bot will autonomously attempt to:

1. Enter the Nether
2. Locate a Nether Fortress
3. Locate a Blaze Spawner
4. Hunt Blazes
5. Collect Blaze Rods

The exact behavior depends on current mission progress and utility scores.

---

## `enter nether`

Requests Nether entry.

The bot:

1. Verifies required equipment
2. Equips armor
3. Searches for a Nether portal
4. Navigates to the portal
5. Enters the Nether

### Current Limitations

- Assumes a portal already exists.
- Portal search can be slow in large areas.
- Limited recovery if the portal becomes inaccessible.

---

## `find fortress`

Requests Nether Fortress discovery.

The bot:

1. Verifies it is currently in the Nether.
2. Uses structure-location logic to determine fortress coordinates.
3. Travels toward the fortress using pathfinding.

### Current Limitations

- Requires Nether access.
- Long-distance travel can still encounter pathfinding issues.
- Lava terrain may occasionally interfere with movement.

---

## `find blaze spawner`

Requests Blaze Spawner discovery inside a fortress.

The bot:

1. Searches fortress interior sections.
2. Attempts to locate a Blaze Spawner.
3. Stores the spawner location in shared state.
4. Navigates toward the discovered spawner.

### Current Limitations

- Depends on fortress accessibility.
- May struggle with extremely complex fortress layouts.

---

## `collect rods <amount>`

Requests Blaze Rod collection.

Example:

```text
collect rods 5
```

The bot:

1. Moves to the Blaze Spawner area.
2. Detects nearby Blazes.
3. Selects combat targets.
4. Engages Blazes using combat behaviors.
5. Collects dropped Blaze Rods.
6. Stops once the requested amount has been collected.

### Current Limitations

- Blaze detection depends on sensor updates.
- Dangerous terrain can occasionally interrupt combat.
- Lava remains one of the primary environmental threats.
- Combat effectiveness depends on equipment quality.

---

# Nether Utilities

## `prep`

Development/testing command.

Provides the bot with preconfigured Nether equipment.

Typically includes:

- Armor
- Weapons
- Tools
- Food

Used to skip early-game preparation during testing.

---

# Information Commands

## `inventory`

Displays the bot's current inventory contents.

Useful for:

- Debugging
- Resource verification
- Equipment inspection

### Current Limitations

- Displays raw inventory contents.
- Equipment slots are not displayed separately.

---

## `entities`

Displays information about nearby detected entities.

Useful for debugging:

- Mob detection
- Sensor updates
- Target acquisition logic

Outputs:

- Matching entities
- Nearest entity
- Entity type information

---

# Movement Commands

## `tp`

Teleports the bot to the player who issued the command.

Internally executes:

```text
/tp @s <player>
```

### Requirements

- Cheats enabled
- Operator permissions

### Intended Usage

Development and testing only.

---

# Autonomous Systems

The following systems run continuously while the Behavior Tree is active.

---

## Auto-Eat System

The bot continuously monitors:

- Hunger
- Health

When food is required:

1. Pathfinding is interrupted.
2. Appropriate food is selected.
3. The bot eats automatically.
4. Previous behavior can resume afterward.

Unsafe foods are excluded.

Examples:

- Rotten Flesh
- Spider Eye
- Pufferfish

---

## Combat System

The combat system integrates:

- Mineflayer-PvP
- Utility AI scoring
- Behavior Tree actions

Capabilities include:

- Target selection
- Melee combat
- Threat prioritization
- Weapon management

Current combat logic is heavily used during Blaze farming.

---

## Sensor System

Sensors continuously update the shared blackboard.

Tracked information includes:

- Nearby entities
- Nearby items
- Potential targets
- World state

This avoids expensive world scans every Behavior Tree tick.

---

# Current Architecture

The bot no longer relies on large sequential command chains.

Instead:

```text
Player Command
       ↓
 Mission State
       ↓
 Utility Scores
       ↓
 Utility Selector
       ↓
 Behavior Tree
       ↓
 Action Execution
```

This architecture allows the bot to react dynamically to:

- Combat situations
- Resource needs
- Mission progress
- Environmental changes

without requiring hardcoded execution paths.

---

# Future Functionality

Planned additions include:

- End dimension profile
- Stronghold discovery
- Ender Dragon encounter logic
- Advanced combat behaviors
- Improved lava avoidance
- Smarter path safety analysis
- Resource economy management
- Long-term progression planning# Bot Functionalities

This page provides a detailed overview of the bot's currently implemented functionality, including command behavior, integration with the Behavior Tree system, and known limitations.

---

# Core Control Commands

## `start`

Starts the autonomous Behavior Tree execution loop.

Once enabled, the bot continuously:

1. Updates sensor information
2. Evaluates utility scores
3. Selects the highest-priority behavior
4. Executes the corresponding Behavior Tree sequence

The active profile determines which behaviors are available.

---

## `stop`

Immediately stops all autonomous behavior.

The command:

- Stops pathfinding
- Clears active goals
- Resets mission state
- Clears active targets
- Disables current Behavior Tree execution

Useful for interrupting combat, navigation, or progression tasks.

---

## `profile overworld`

Switches the active Behavior Tree profile to **Overworld**.

Typical behaviors include:

- Resource gathering
- Exploration
- Crafting
- Survival management

---

## `profile hostile`

Switches the active profile to **Hostile Combat**.

Prioritizes:

- Hostile mob detection
- Combat engagement
- Threat elimination

---

## `profile nether`

Switches the active profile to **Nether**.

Prioritizes Nether-specific progression behaviors such as:

- Entering the Nether
- Fortress discovery
- Blaze farming
- Rod collection

---

# Utility AI Mission Commands

Unlike older implementations, these commands do not directly execute gameplay logic.

Instead, they update mission state inside the shared blackboard, which affects utility scores. The Utility Selector then determines when the behavior should execute.

---

## `nether`

Starts the complete Nether progression workflow.

The bot will autonomously attempt to:

1. Enter the Nether
2. Locate a Nether Fortress
3. Locate a Blaze Spawner
4. Hunt Blazes
5. Collect Blaze Rods

The exact behavior depends on current mission progress and utility scores.

---

## `enter nether`

Requests Nether entry.

The bot:

1. Verifies required equipment
2. Equips armor
3. Searches for a Nether portal
4. Navigates to the portal
5. Enters the Nether

### Current Limitations

- Assumes a portal already exists.
- Portal search can be slow in large areas.
- Limited recovery if the portal becomes inaccessible.

---

## `find fortress`

Requests Nether Fortress discovery.

The bot:

1. Verifies it is currently in the Nether.
2. Uses structure-location logic to determine fortress coordinates.
3. Travels toward the fortress using pathfinding.

### Current Limitations

- Requires Nether access.
- Long-distance travel can still encounter pathfinding issues.
- Lava terrain may occasionally interfere with movement.

---

## `find blaze spawner`

Requests Blaze Spawner discovery inside a fortress.

The bot:

1. Searches fortress interior sections.
2. Attempts to locate a Blaze Spawner.
3. Stores the spawner location in shared state.
4. Navigates toward the discovered spawner.

### Current Limitations

- Depends on fortress accessibility.
- May struggle with extremely complex fortress layouts.

---

## `collect rods <amount>`

Requests Blaze Rod collection.

Example:

```text
collect rods 5
```

The bot:

1. Moves to the Blaze Spawner area.
2. Detects nearby Blazes.
3. Selects combat targets.
4. Engages Blazes using combat behaviors.
5. Collects dropped Blaze Rods.
6. Stops once the requested amount has been collected.

### Current Limitations

- Blaze detection depends on sensor updates.
- Dangerous terrain can occasionally interrupt combat.
- Lava remains one of the primary environmental threats.
- Combat effectiveness depends on equipment quality.

---

# Nether Utilities

## `prep`

Development/testing command.

Provides the bot with preconfigured Nether equipment.

Typically includes:

- Armor
- Weapons
- Tools
- Food

Used to skip early-game preparation during testing.

---

# Information Commands

## `inventory`

Displays the bot's current inventory contents.

Useful for:

- Debugging
- Resource verification
- Equipment inspection

### Current Limitations

- Displays raw inventory contents.
- Equipment slots are not displayed separately.

---

## `entities`

Displays information about nearby detected entities.

Useful for debugging:

- Mob detection
- Sensor updates
- Target acquisition logic

Outputs:

- Matching entities
- Nearest entity
- Entity type information

---

# Movement Commands

## `tp`

Teleports the bot to the player who issued the command.

Internally executes:

```text
/tp @s <player>
```

### Requirements

- Cheats enabled
- Operator permissions

### Intended Usage

Development and testing only.

---

# Autonomous Systems

The following systems run continuously while the Behavior Tree is active.

---

## Auto-Eat System

The bot continuously monitors:

- Hunger
- Health

When food is required:

1. Pathfinding is interrupted.
2. Appropriate food is selected.
3. The bot eats automatically.
4. Previous behavior can resume afterward.

Unsafe foods are excluded.

Examples:

- Rotten Flesh
- Spider Eye
- Pufferfish

---

## Combat System

The combat system integrates:

- Mineflayer-PvP
- Utility AI scoring
- Behavior Tree actions

Capabilities include:

- Target selection
- Melee combat
- Threat prioritization
- Weapon management

Current combat logic is heavily used during Blaze farming.

---

# Future Functionality

Planned additions include:
- Ender Dragon encounter logic
- Advanced combat behaviors
- Smarter path safety analysis
- Resource economy management
- Long-term progression planning