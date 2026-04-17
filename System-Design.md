# System Design

## Modular Structure

The project is divided into:

- **Overworld**
- **Nether**
- **End**

Each module:
- Contains its own logic and tasks
- Is currently independent
- Will be integrated into the Behavior Tree

---

## Behavior Tree Transition

Current functions will be refactored into:

### Node Types:
- **Action Nodes** → Perform tasks (mine, craft, attack)
- **Condition Nodes** → Check state (low health, danger nearby)

---

## Priority System

The Behavior Tree will prioritize:

1. Survival (eat, escape danger)
2. Defense (fight or flee)
3. Resource gathering
4. Progression

---