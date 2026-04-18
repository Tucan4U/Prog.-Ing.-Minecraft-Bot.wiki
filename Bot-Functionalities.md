## Bot's Functionalities

This page provides **detailed descriptions** of the bot’s commands, including their behavior, logic, and current limitations.

For a quick overview of all commands, please refer to the [README.md](../README.md#available-commands).

---

### Currently Available Commands

#### `stop`
Immediately stops the bot’s current action or movement. Works with both the old FSM and the new Behaviour Tree system.

---

#### `come here`

The bot instantly teleports to the player who sent the command by executing `/tp @s <username>`.

**Important:**  
This command **requires cheats to be enabled** on the server (or operator permissions for the bot).

---

#### `start hunting`
The bot automatically searches the area for nearby animals (pigs, cows, sheep, and chickens). It identifies the closest valid animal and equips the best available weapon from its inventory if one is present. The bot then navigates to within 3 blocks of the target animal using pathfinding and attacks it continuously until the animal is defeated.
If the target animal moves out of range or disappears during the hunt, the bot abandons the current target and searches for a new one.

The hunt functionality is implemented using a Behavior Tree (BT) structure, where the root is a [Selector] node that evaluates its children in priority order: first attempting to loot dropped food items [LootNode], then executing the hunt sequence if looting fails, and finally falling back to idle behavior [IdleNode] if both fail. The hunt sequence itself is a [Sequence] node that ensures steps are performed in order: finding a nearby animal [FindAnimalNode], moving to it [MoveToAnimalNode], and attacking [AttackNode]. This allows the bot to continuously hunt while prioritizing opportunistic looting.

(BT):

Selector <br> 
├── LootNode                    (high priority) <br> 
├── Sequence (Hunt Sequence)           |        <br> 
│   ├── FindAnimalNode                 |        <br> 
│   ├── MoveToAnimalNode               |        <br> 
│   └── AttackNode                     |        <br> 
└── IdleNode                     (low priority) <br> 
 
Current limitations:

Only targets specific passive animals (pigs, cows, sheep, chickens)
Hunting is limited to animals within the bot's render distance; no expanding search radius
Can sometimes get stuck due to pathfinding issues, especially in complex terrain or after taking damage
Requires manual activation via chat command ("start hunting") and continues indefinitely until stopped ("stop")

---

#### `enter nether`

The bot checks if it has the required equipment (golden helmet, iron armor, sword, and pickaxe). If something is missing, it tells the player what is needed and stops.  

If it has everything, it equips the armor and searches for a Nether portal (starting with 128 blocks radius and doubling up to 512). Once it finds a portal, it walks to it and enters the Nether.

**Current limitations:**
- Expects that a Nether portal has already been built.
- Portal search can take a long time in large areas.
- Limited handling if the portal is obstructed or broken.

---


#### `find fortress`

The bot uses the `/locate structure minecraft:fortress` command to find the nearest Nether Fortress.  

After receiving the coordinates from the server, it travels there using incremental steps of 400 blocks to avoid pathfinding issues over long distances.

**Current limitations:**
- Only works when the bot is already in the Nether.
- Can fail if the `/locate` command doesn't return a result within 10 seconds.
- Long-distance travel may still get stuck due to terrain or lava.

---

#### `get gold nether`

The bot mines Nether Gold Ore in the Nether dimension collecting every dropped nugget and if it has 9 nuggets it automatically crafts **Golden Ingots** by placing down a crafting table and picking it back up. If it is successful in crafting ingots, it tells us how many ingots it has.

It continues this process until it has crafted the target amount of gold ingots.



**Current limitations:**
- Can sometimes mine into lava.
- May stop moving or get stuck after taking damage.
- Crafting table placement can fail in tight or uneven terrain.
- Depends on `collectBlock`, which can be unreliable after knockback.

---


#### `barter`

The bot finds adult piglins nearby, approaches them, and drops one gold ingot at a time to barter.  

It repeats this process until it has collected at least 12 Ender Pearls or runs out of gold ingots.

**Current limitations:**
- Baby piglins are sometimes not filtered out correctly.
- The bot may have trouble following piglins in difficult Nether terrain.
- Dropping gold can cause piglins to move away.
- Bartering logic is still experimental and can fail if the piglin is attacked or disappears.

---

#### `break logs`
The bot automatically searches the area for oak logs. It equips the best available axe if any is found in the inventory. It then breaks the logs and collects the dropped items.  

The bot continues this process until it has gathered **at least 10 logs**. Once the goal is reached, it announces “I have enough logs!” in chat.  

If no logs are found nearby, the bot gradually increases its search radius (starting from 64 blocks, doubling each time). If it still cannot find any logs within **512 blocks**, it gives up and informs the player.

**Current limitations:**
- Works best with oak logs
- Can sometimes get stuck due to pathfinding issues after taking damage
- Search can be slow in sparsely wooded areas

---

#### `craft wooden pickaxe`
The bot crafts a wooden pickaxe using the crafting table. It automatically:
- Places the crafting table 
- Crafts the pickaxe
- Picks the crafting table back up into the inventory

**Current limitations:**
- Requires sufficient planks and sticks in the inventory
- Placement logic can fail in tight spaces

---

#### `find pumpkin`
The bot first checks if it already has a carved pumpkin in its inventory. If it does, it stops and informs the player.
If not, it searches for either a carved pumpkin block or a regular pumpkin block. It prioritises carved pumpkins. Once found, it navigates to the target and announces its arrival.


**Current limitations:**
- Only searches within 128 blocks — pumpkins further away will not be detected
- The bot only navigates to the pumpkin — shearing or breaking must be triggered separately

---

#### `shear the pumpkin`
The bot searches for a regular (unsheard) pumpkin. It then checks if it has shears in its inventory, equips them, looks at the pumpkin and uses them on it — converting it into a carved pumpkin block in place.

**Current limitations:**
- Requires shears to be in the bot's inventory beforehand
- The bot must already be close enough — if the pumpkin is far, it may fail to interact with it correctly
---

#### `break the pumpkin`
The bot searches for a carved pumpkin block, navigates to it, and digs it — causing it to drop as an item which the bot then picks up automatically by walking over it.

**Current limitations:**
- If the dropped item lands too far away, the bot may fail to pick it up automatically
- Depends on chunk loading — carved pumpkins in unloaded chunks will not be detected
---

#### `put the pumpkin on`
The bot checks its inventory for a carved pumpkin. If it finds one, it checks whether it is already wearing something on its head — if so, it unequips it first. It then equips the carved pumpkin as a helmet and looks straight ahead.

**Current limitations:**
- Requires a carved pumpkin to already be in the bot's inventory — run find pumpkin and break the pumpkin first if needed
- Whatever was previously worn on the head is simply unequipped into inventory, not discarded
---

#### `gather blocks`

The bot searches for nearby dirt blocks that are reachable and exposed (either having air on at least one side or being on the surface under a grass block). It then navigates to each block using pathfinding, mines it, and collects the dropped items. This process repeats until the bot has gathered the target amount of dirt blocks (default: 64) or until the task is manually stopped.

**Current limitations:**
- Only works with dirt blocks (cannot gather other materials yet).
- May ignore buried or fully enclosed dirt blocks.
- Requires valid pathfinding access to the block (cannot dig through obstacles automatically).

---

#### `inventory`

The bot scans its entire inventory and lists all items it is currently carrying in chat. Each item is displayed with its internal name and quantity.

**Current limitations:**
- Displays items as multiple chat messages (can be spammy if inventory is large).
- Does not group similar items into a single formatted line.
- Does not show equipment slots (helmet, chestplate, etc.), only inventory contents.

---

### General Notes

- Most commands are still executed **sequentially**.
- The bot has limited error recovery and survival intelligence at this stage.
- Full autonomous behaviour using **Behaviour Tree** is planned for future versions.

---

