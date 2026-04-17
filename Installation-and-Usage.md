## Installation & Usage

### Prerequisites

* Node.js (v24 or higher)
* npm (comes with Node.js)
* Minecraft Java Edition
* A running Minecraft server

---

### Setup & Run

1. Clone the repository and navigate into it:

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

2. Install dependencies:

```bash
npm install
```

3. Configure the bot (in `main.js` or your config file):

```js
const bot = mineflayer.createBot({
  host: 'localhost', // server IP
  port: 25565,       // server port
  username: 'Bot'    // bot name
})
```

3,5. If you plan to play on local you must make sure the server is open to LAN.

4. Start the bot:

```bash
node main.js
```

---

### Usage

* The bot currently executes **specific tasks on demand**
* Each function (gathering, crafting, exploring) must be triggered manually with chat command
* For detailed functions check the page [Bot's functionalitites](Bot's-funcionalities)

Example of current command:

```
"break logs"
```
```
"enter nether"
```
```
"come here"
```


---

### Planned Behavior

In future versions, the bot will use a **Behavior Tree (BT)** to:

* Make decisions autonomously
* Prioritize survival (eating, escaping danger)
* Assist the player intelligently

Example future command:

```
"Complete the game"
```
