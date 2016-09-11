It's best to think of RockMUD as a set of namespaced functions (the namespaces being the modules found within /src) that take in or manipulate the game objects. Generally speaking there are four 'game objects': Entities, Items, Rooms, and Areas. This simplification does omit the notion of the overall 'world/game state', classes/races, ai behaviors and both players and mobs are represented by 'Entities'.

In practical terms the above intends to say you'll encounter Character.getItem(player, command) rather than player.getItem(command).

##Overview of directories and files##

####/server.js####
Server startup, command parsing, and public file access.

####/config.js####
Game configuration. Port, name, etc.

####/package.json####
Standard npm package file to ease dependency installation (enabling 'npm install').

##/src/##
All game code is found in this directory.

####/world.js####
Initial world setup, container for connected players and areas. Convince functions for broadly grabbing game objects.


####/commands.js####
Initial world setup, container for connected players and areas. Convince functions for broadly grabbing game objects.


####/character.js####
Initial world setup, container for connected players and areas. Convince functions for broadly grabbing game objects.


####/dice.js####
Initial world setup, container for connected players and areas. Convince functions for broadly grabbing game objects.


####/rooms.js####
Initial world setup, container for connected players and areas. Convince functions for broadly grabbing game objects.


####/skills.js####
Initial world setup, container for connected players and areas. Convince functions for broadly grabbing game objects.


####/spells.js####
Initial world setup, container for connected players and areas. Convince functions for broadly grabbing game objects.


####/ticks.js####
Initial world setup, container for connected players and areas. Convince functions for broadly grabbing game objects.