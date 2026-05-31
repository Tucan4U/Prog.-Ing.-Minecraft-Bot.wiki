
# Object-Oriented Metrics: `netherProfile.js`

This page documents key **Object-Oriented (OO) and Software Quality Metrics** for the file `netherProfile.js`, which defines a behavior profile for Nether-related activities in a Minecraft bot using a **Behavior Tree** pattern.

## Overview

- **File**: `netherProfile.js`
- **Purpose**: Creates a configurable behavior profile for entering the Nether, resource gathering (gold), bartering, fortress exploration, and Blaze hunting.
- **Paradigm**: Primarily **procedural/functional** with heavy use of the **Composition** pattern (Behavior Trees) rather than classical OOP inheritance.
- **Total Lines of Code (LOC)**: **207**

---

## Metrics Summary

| Metric                    | Value          | Assessment          | Notes |
|--------------------------|----------------|---------------------|-------|
| **Lines of Code (LOC)**  | **207**        | Medium              | Includes comments and whitespace |
| **Maintainability Index**| **68**         | **Good**            | Calculated using standard formula |
| **Cyclomatic Complexity**| **12**         | **Low-Moderate**    | Main complexity from conditional score functions |
| **Depth of Inheritance** | **0**          | **Excellent**       | No class inheritance used |
| **Class Coupling**       | **18**         | **Moderate-High**   | High dependency on external nodes |

---

### 1. Lines of Code (LOC)

- **Physical LOC**: **207**
- **Logical LOC** (excluding comments/whitespace): **~165**
- **Breakdown**:
  - Requires/Imports: **18**
  - Function definition: **1** (`createNetherProfile`)
  - Behavior Tree Sequences: **9**
  - Candidate definitions: **11**
  - Inline score functions: **2** (with nested logic)

---

### 2. Maintainability Index (MI)

**Score: 68/100** → **Good**

The Maintainability Index is calculated using the formula:

```
MI = 171 - 5.2 * ln(Halstead Volume) - 0.23 * Cyclomatic Complexity - 16.2 * ln(LOC)
```

**Interpretation**:
- 20–100: Good maintainability
- This file is reasonably maintainable but could benefit from extracting the large `return` object into smaller factories.

---

### 3. Cyclomatic Complexity

**Total: 12**

#### Complexity Breakdown:

- `createNetherProfile()`: **Base 1**
- `RangedHuntBlazes` score function: **+6** (multiple early returns + conditionals)
- `MeleeHuntBlazes` score function: **+5**
- Total across all inline functions: **12**

**Assessment**: Low to moderate. Most complexity is concentrated in the two hunting score functions. The rest of the file is very linear.

**Recommendation**: Extract the duplicated logic in `RangedHuntBlazes` and `MeleeHuntBlazes` into a shared helper function.

---

### 4. Depth of Inheritance (DIT)

**Value: 0**

This module uses **zero inheritance**. It relies entirely on:
- Constructor composition (`new Sequence([...])`)
- Function composition
- External node classes

**Strength**: Excellent for flexibility and testability. No fragile base class problems.

---

### 5. Class Coupling (CBO - Coupling Between Objects)

**Value: 18**

#### Highly Coupled Modules:

**Imports (18 dependencies)**:

```js
// Core Behavior Tree
Sequence

// Nodes (15+)
CheckNetherDimensionNode, CheckEquipmentNode, EquipArmorNode, 
FindBlockNode, MoveToBlockNode, EnterPortalNode, LocateFortressNode, 
MoveToFortressNode, MoveToBlazeSpawnerNode, IdleNode, FindMobNode, 
MoveToMobNode, AttackNode, RangedAttackNode, PickUpItemNode, 
BreakBlockNode, FindInteractiveBlockPlacementNode, PlaceBlockNode, 
CraftItemUsingTableNode, DropItemNode, ToggleBarteringNode
```

**Other couplings**:
- Utility functions: `findMobs`, `getClosestEntity`, `isTargetFloating`
- Config objects and score functions

**Assessment**: **Moderate to High**. This is expected for a behavior orchestrator but indicates the file acts as a **God Module** for Nether logic.

---

## Visualization

```mermaid
graph TD
    A[createNetherProfile] --> B[enterSeq]
    A --> C[fortressSeq]
    A --> D[goldSeq]
    A --> E[goldCraftingSeq]
    A --> F[moveToPiglinSeq]
    A --> G[barteringSeq]
    A --> H[blazeSpawnerSeq]
    A --> I[lootRodSeq]
    A --> J[RangedHuntBlazes]
    A --> K[MeleeHuntBlazes]
```

---

*Last Updated: May 31, 2026*

---
