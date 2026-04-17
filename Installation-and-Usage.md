## Installation & Usage

### Prerequisites

* Node.js (v24 or higher)
* Minecraft Java Edition **1.21.11**
* Running Minecraft server (LAN or dedicated) on port **25565**

---

### Setup & Run

1. **Clone the repository**

```bash
git clone https://github.com/Tucan4U/Prog.-Ing.-Minecraft-Bot.git
cd Prog.-Ing.-Minecraft-Bot
```

2. **Install dependencies:**

```bash
npm install
```

3. **Configure the bot** (in `main.js`):

```js
const bot = mineflayer.createBot({
  host: 'localhost', // server IP
  port: 25565,       // server port
  username: 'Bot'    // bot name
})
```

4. **Start Minecraft server**
* Start your Minecraft server and **open it to LAN**, or 
* Run a dedicated server on `localhost:25565`

5. **Start the bot**

```bash
node main.js
```

Bot should connect to the server and appear in the game.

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
