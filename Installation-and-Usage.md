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

3. **Configure the bot** (in `index.js`):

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
node index.js
```

Bot should connect to the server and appear in the game.

---

### Usage

* The bot currently executes **specific tasks on command** or **partial autonomous runs**
* Some specific tasks/functions can be triggered by command
* Other tasks can be only executed as part of a bigger decision-making system -> Profile
* For those you need to:
   * change profile based on the desired group of tasks
   * start bot's BT with the command `start`
* For detailed functions check the page [Bot Functionalities](https://github.com/Tucan4U/Prog.-Ing.-Minecraft-Bot/wiki/Bot-Functionalities)

Example of current commands:

```
"stop"
```
```
"enter nether"
```
```
"tp"
```


---

### Planned Behavior

In future versions, the bot will be able to execute **all** tasks individually via commands and as a part of the autonomous run.

Example of possible final command:

```
"Complete the game"
```
