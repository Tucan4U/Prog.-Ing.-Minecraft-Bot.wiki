## Installation & Usage

### Prerequisites

* Node.js (v24 or higher)
* npm (comes with Node.js)
* Minecraft Java Edition
* Running local server on port 25565 (or other based on config file) or a running Minecraft server

---

### Setup & Run

1. Clone the repository and navigate into it:

```bash
git clone https://github.com/Tucan4U/Prog.-Ing.-Minecraft-Bot.git
cd Prog.-Ing.-Minecraft-Bot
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

* The bot currently executes **specific tasks on command**
* Each function (gathering, crafting, exploring) must be triggered manually with chat command
* For detailed functions check the page [Bot Functionalities](Bot-Functionalities)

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

Example of possible final command:

```
"Complete the game"
```
