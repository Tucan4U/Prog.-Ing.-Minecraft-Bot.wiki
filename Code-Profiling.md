# Code Profiling Report

## Objective
The purpose of this profiling was to identify performance bottlenecks in the Mineflayer bot, particularly in the Behaviour Tree system and world sensors.

## Tools Used
- **Clinic.js Flame** – Flamegraph analysis
- **Manual timing** with `console.time()` / `console.timeEnd()`


## Key Findings

### 1. Flamegraph Analysis
![Flamegraph](./assets/flamegraph.png)

The flamegraph clearly shows **`updateWorldSensors`** as the most prominent function. However, this is mainly due to **high call frequency** rather than slow execution per call.

### 2. Manual Timing Results

**`behaviourTreeTick` duration range:**

- **Minimum**: 0.592 ms  
- **Standard deviation**: 0.8 – 1.8 ms  
- **Maximum (spikes)**: **550.541 ms**

**`updateWorldSensors` duration range:**
- **Minimum:** 0.296 ms
- **Standard deviation:** 0.5 – 0.7 ms
- **Maximum:** 1.159 ms

### 3. Analysis

- **`updateWorldSensors`** is **fast per call** (usually under 0.5ms), but gets called very frequently (every 500ms), which causes it to dominate the flamegraph.
- The core AI logic (`behaviourTreeTick`) is generally **very efficient** while some general spikes were noticed during pathfinding (`MoveToMob`), equpping items, and entity targeting (`FindMob`).
- **Major performance spikes** (~500ms) occured during `pickupItemNode` because it uses the `setTimeout` promise used for loading items. This intentional delay causes the behaviour tree tick to wait, significantly **increasing the measured execution time**.


## Critical Code Sections

### World Sensors
```js
function updateWorldSensors(bot, state) {
  const entities = Object.values(bot.entities);
  const items = entities.filter((entity) => entity && entity.name === 'item');
  
  if (!state.sensors) state.sensors = {};
  
  state.sensors.entities = entities;
  state.sensors.items = items;
  state.sensors.lastUpdatedAt = Date.now();
}
```
### Pickup Item Node
```js
  async tick(bot, state, config) {
    await new Promise((r) => setTimeout(r, 500));
    
    const itemsCache = state.sensors?.items;
    const items = Array.isArray(this.configKeyOrItems)
      ? this.configKeyOrItems
      : config?.[this.configKeyOrItems];
    //...
  }
```

## Conclusion
The core AI logic is well optimized for normal operation. However, **major performance spikes (~500ms)** occur during `PickUpItemNode` because it uses the `setTimeout` promise used for loading items. Additional smaller spikes appear during block breaking due to synchronous operations like **inventory checking** and **pathfinding** both using the **Mineflayer API** which are already as optimized as possible.