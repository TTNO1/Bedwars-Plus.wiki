A "game" in Bedwars Plus is an instance of Bedwars that has its own world, teams, generators, etc. Each game must have its own world where players will play Bedwars, this world cannot be your main world, so [Multiverse-Core](https://dev.bukkit.org/projects/multiverse-core) is required for Bedwars Plus to work.

**Note:** All Bedwars Plus commands begin with `/bedwars`, or `/bw` for short

### New Game

Once you have a world for your Bedwars game, make sure that you are in that world and use the `newgame` command. This command takes 3 arguments: the name of the game, the number of players per team in that game, and the duration of that game.<br>
`/bedwars newgame [Game Name] [# of Players Per Team] [Game Duration]`<br>

The game duration is a decimal where the whole numbers are the minutes and the decimals are the seconds. Example: 17.3 = 17:30 (min:sec)<br>

In our example we will make a game called "mygame" with 4 players per team and that lasts for 20 minutes and 15 seconds.<br>
`/bedwars newgame mygame 4 20.15`

### Lobby

The next step in setting up a game is the "lobby" and "lobby entity". The lobby is the place that players are teleported to after the game is over or if they leave a game. The lobby entity is a villager that players can click on to join the game. To set the lobby, stand where you want it to be and use the `setlobby` command.

`/bw setlobby [Game Name]`

Example:<br>
`/bw setlobby mygame`

To set the lobby entity the process is almost the same, stand where you want the villager to be and use the `setlobbyentity` command.

`/bw setlobbyentity [Game Name] [Villager Name]`

Example:<br>
`/bw setlobbyentity mygame Bedwars-4v4v4v4`<br>
The villager will have a custom name of "Bedwars-4v4v4v4". The villager is invulnerable, does not have gravity, will not walk away, and has collisions disabled, however as you may know in order for no collisions to work both entities must have collisions disabled.

### Queue

The queue location is where players are teleported when they join the game. Here they will wait for the queue to be full, at which point the game will start after 10 seconds. To set the queue location, stand where you want it to be and use the `setqueue` command.

`/bw setqueue [Game Name]`

Example:<br>
`/bw setqueue mygame`

### Teams

To add a team to your Bedwars game use the `addteam` command. This command takes 3 arguments, the game name, the team name, this is the name that will display on the scoreboard and chat messages, and the team color, this is a wool color that will be used for blocks, armor, nametags, etc.

`/bw addteam [Game Name] [Team Name] [Team Color]`

Example:<br>
`/bw addteam mygame Blue light_blue`<br>
**Note:** Spaces in color names should be an underscore.

Each team has its own spawn, generator, bed, and upgrade shop. To set each of these use the following commands.<br>
**Note:** All of these commands use the location you are at when you use them.

* #### Spawn

`/bw setspawn [Game Name] [Team Name]`

Example:<br>
`/bw setspawn mygame Blue`

* #### Generator

`/bw setteamgenerator [Game Name] [Team Name]`

Example:<br>
`/bw setteamgenerator mygame Blue`

* #### Bed

`/bw setbed [Game Name] [Team Name]`

Example:<br>
`/bw setbed mygame Blue`<br>
**Note:** The bed foot is where you are standing and the head is placed in the direction you are facing.

* #### Upgrade Shop
The Upgrade Shop is a villager that players can click on to open a GUI shop where they can buy upgrades for their team. This villager is invulnerable and will not walk away, however it can be pushed around by players.

`/bw setteamupgrade [Game Name] [Team Name]`

Example:<br>
`/bw setteamupgrade mygame Blue`

### Generators

Generators will spawn either diamonds or emeralds throughout the map. To create a generator, use the `setgenerator` command. Again the generator will be created at your location when you use this command.

`/bw setgenerator [Game Name] [Generator Name] [Generator Type - Diamond/Emerald]`

Example:<br>
`/bw setgenerator mygame myDiamondGen1 diamond`<br>
The name of the generator does not matter, it will not display anywhere, it is only so that you can reference the generator if you wish to remove it in the future.

### Shops

Shops are villagers that players can click on to open a GUI shop where they can buy items. Shops are not specific to teams however they are usually found in a team's island. The villager is invulnerable and will not walk away, however it can be pushed around by players. To create a shop use the `setshop` command. The shop will be created at your location when you execute this command.

`/bedwars setshop [Game Name] [Shop Name]`

Example:<br>
`/bedwars setshop mygame blueShop`<br>
The name of the shop does not matter, it will not display anywhere, it is only so that you can reference the shop if you wish to remove it in the future.