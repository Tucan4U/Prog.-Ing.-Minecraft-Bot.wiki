# Work Breakdown Structure (WBS) & PERT Diagrams

This page presents the **project structure** and **task planning** for the Minecraft Bot project. It combines the **Work Breakdown Structure (WBS)** and **PERT diagrams** to show how the project is organized and how tasks depend on each other.

---

## Work Breakdown Structure (WBS)

The project is divided into three major phases/modules, corresponding to the main dimensions in Minecraft:

### 🌳 1. Overworld
- Gather basic resources (logs, stone, iron)
- Craft essential tools and armor
- Manage food and inventory
- Prepare equipment for entering the Nether

### 🔥 2. Nether
- Locate and enter the Nether
- Find a Nether Fortress
- Defeat Blazes and collect Blaze Rods
- Collect Gold Nuggets and craft Gold Ingots
- Trade with Piglins to obtain Ender Pearls
- Craft Eyes of Ender

### 🐉 3. End
- Locate a Stronghold
- Activate the End Portal
- Prepare for the final battle
- Destroy End Crystals
- Defeat the Ender Dragon

---

## PERT Diagrams

### Overview

PERT diagrams illustrate:
- Task dependencies
- Execution sequence
- Estimated duration of tasks
- Critical paths

We have created **three separate PERT diagrams**, one for each major module:
- Overworld
- Nether
- End
---
## Where to find the diagrams

All PERT diagrams and WBS documents are located in the [`docs/`](https://github.com/Tucan4U/Prog.-Ing.-Minecraft-Bot/tree/master/Docs) folder:

- **[Work Breakdown Structure (WBS)](https://github.com/Tucan4U/Prog.-Ing.-Minecraft-Bot/blob/master/Docs/Final-WBS-1.0.png)**
- **[Overworld PERT](https://github.com/Tucan4U/Prog.-Ing.-Minecraft-Bot/blob/master/Docs/PERT-Overworld.png)**
- **[Nether PERT](https://github.com/Tucan4U/Prog.-Ing.-Minecraft-Bot/blob/master/Docs/PERT-Nether.png)**
- **[End PERT](../Docs/[PERT-End.md](https://github.com/Tucan4U/Prog.-Ing.-Minecraft-Bot/blob/master/Docs/PERT-End.png))**

---

## Relationship Between WBS and PERT

- The **WBS** defines **what** needs to be done (project structure and breakdown).
- The **PERT diagrams** define **when and in what order** tasks should be executed (workflow and dependencies).

Together they provide both the hierarchy and the flow of the project.

---

## Current Implementation Note

The PERT diagrams reflect the sequential approach to resolving the tasks **OF THE PROJECT**! They do not reflect the bot's in-game task execution:
- For the `autonomous bot run` the bot has an order to which he resolves tasks but they are all part of a dynamic decision-making system

In the current version, the Behaviour Tree system introduces dynamic prioritization and autonomous decision-making, moving beyond the previous fixed sequential structure.
