# Architecture Overview

## Current Architecture (Behavior Tree-Based AI)

We transitioned to a **Behavior Tree (BT)** system.
The bot doesn't rely on a **sequential task flow**, but instead makes dynamic decision-making based on the active environment situation.

### Benefits:
- Dynamic decision-making
- Priority-based actions
- Environmental awareness
- Autonomous behavior

### Current Characteristics:
- Can execute only the assigned task
- Can execute partial autonomous runs
- Has autonomous decision-making in all currently implemented individual tasks and autonomous runs
- Has priority handling (e.g health > combat)

### Limitation:
The bot now reacts to:
- Hunger
- Danger
- Environmental threats

...but:
- the reactions are not perfect (chances of failure in harsh conditions)
- not in every situation (YET!)

Example:
> When fighting a large number of Blazes, chances of _slowing down the decision-making process_ are likely -> multiple plugins fighting over control (combat, healing, pathfinding)

---

## Target Architecture (Behavior Tree-Based AI)

We aim to:
 - implement more individual tasks for the players/users to use as auxiliary functionalities in their Minecraft gameplay
 - connect seamlessly those individual tasks in an autonomous and self-sufficient run from collecting wood to defeating the Ender Dragon

---

## Idea

The bot:
- Act as a helper
- Is self-sufficient

The bot should:
- Complete the game when instructed

Example commands:
> "Complete the game" --> For an autonomous game run 

> "Mine 64 diamonds" --> For a specific helper task

> "Find Nether Fortress" --> For a specific helper task

The bot will:
- Progress through Overworld → Nether → End
- Gather resources
- Engage combat
- Survive and adapt
- Defeat the Ender Dragon