# Architecture Overview

## Current Architecture (Task-Based)

The bot is currently built as a collection of independent functions.

### Characteristics:
- Executes only the assigned task
- No autonomous decision-making
- No priority handling

### Limitation:
The bot does not react to:
- Hunger
- Danger
- Environmental threats

Example:
> When attacked or something "major" changes the state of the bot, it stops the current task and doesn't _know_ how to proceed

---

## Target Architecture (Behavior Tree-Based AI)

We aim to transition to a **Behavior Tree (BT)** system.

### Benefits:
- Dynamic decision-making
- Priority-based actions
- Environmental awareness
- Autonomous behavior

---

## Idea

The bot should:
- Act as a helper
- Be self-sufficient
- Complete the game when instructed

Example commands:
> "Complete the game" --> For an autonomous game run
> "Mine 64 diamonds" --> For a specific helper task
> "Find nether Fortress" --> For an autonomous game run

The bot will:
- Progress through Overworld → Nether → End
- Gather resources
- Engage combat
- Survive and adapt
- Defeat the Ender Dragon