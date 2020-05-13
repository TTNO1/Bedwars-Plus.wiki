A "game" in Bedwars Plus is an instance of Bedwars that has its own world, teams, generators, etc. Each game must have its own world where players will play Bedwars, this world cannot be your main world, so [Multiverse-Core](https://dev.bukkit.org/projects/multiverse-core) is required for Bedwars Plus to work.

**Note:** All Bedwars Plus commands begin with `/bedwars`, or `/bw` for short

Once you have a world for your Bedwars game, make sure that you are in that world and use the `newgame` command. This command takes 3 arguments: the name of the game, the number of players per team in that game, and the duration of that game.<br>
`/bedwars newgame [Game Name] [# of PLayers Per Team] [Game Duration]`<br>

The game duration is a decimal where the whole numbers are the minutes and the decimals are the seconds. Example: 17.3 = 17:30 (min:sec)<br>

In our example we will make a game called "mygame" with 4 players per team and that lasts for 20 minutes and 15 seconds.<br>
`/bedwars newgame mygame 4 20.15`