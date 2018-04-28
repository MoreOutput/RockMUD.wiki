It's best to think of RockMUD as a set of namespaced functions (the namespaces being the modules found within /src) that take in or manipulate the game objects. Game objects are things like players, areas, mobs, items, generalized ai behaviors, game time, and object templates.

In practical terms the above intends to say you'll encounter 'var item = Character.getItem(player, command)' rather than 'var item = player.getItem(command)'.

## Overview of Command Processing 

Every incoming message take the form of a **'message object**' which is then parsed into a **'command object'** on the server. The **command object** is used as a generalized message passing structure for all commands.

To illustrate, lets assume a user enters _'cast detect hidden'_ on the client -- hoping to trigger the cast command. When this happens the server will get a **message object** in the following form:

```js
// emit must always be 'cmd' to pick up the rockmud websocket parser
// you could override this if you need a custom event
{msg: 'cast detect hidden', emit: 'cmd'}
```

A **command object** is then created on the server, and will look like:

```js
// this object is created in Commands.js, createCommandObject()
{
    cmd: 'cast',
    msg: 'detect hidden',
    arg: 'detect hidden',
    input: 'hidden',
    last: 'hidden',
    second: 'hidden',
    number: 1,
    // as a convenience when a player sends over a command the server will attach the current room
    // all base commands will grab the room from the calling entity if it is not given on this object
    roomObj: {}
}

```

Once we have our command object we match the cmds property directly against functions found in the Commands module or Skills module. This allows new commands to have a simple api, stay roughly in one place, be easy to find and have easy access to the entire state of the game. These commands are triggered and given the expected parameters in server.js.

Every usable command takes the following form in the Commands.js module. [You can learn more about command objects by reading the command tutorial.](https://github.com/MoreOutput/RockMUD/wiki/Implementing-A-New-Command)


```js
// the command parameter is our command object
Cmds.prototype.cast = function(player, command) {};
```

### Overview of directories and files ###

#### /server.js ####
Server startup, command parsing, and public file access.

#### /config.js ####
Game configuration. Port, name, etc.

#### /package.json ####
Standard npm package file to ease dependency installation (enabling 'npm install').

## /src/ ##
All game code is found in this directory.

#### /world.js ####
Initial world setup, container for connected players and areas. Helper functions for broadly grabbing game objects.
Core message sending functions.

#### /commands.js ####
All in-game commands.

#### /character.js ####
World entity functions; along with character creation supplements.

#### /dice.js ####
Dice rolling utility with various helper functions; for example: getStrMod, calExp, getMods

#### /rooms.js ####
Functions related to parsing room data. Examples: getMerchants, getWaterSources, addItem.

#### /skills.js ####
Class skills

#### /spells.js ####
Class Spells. Much like skills.js -- but triggered through a command -- generally 'cast'.

#### /ticks.js ####
Game timers. Things like decay time, in-game time, respawn, random save and a generic AI 'heartbeat' via the onAlive event.

## /templates/ ##
Skeletons for various game objects. Any properties found on the template can be expected to be on the in-game object. Templates are merged into related game objects upon boot via a custom extend method.

#### /entity.json ####
The template for all game creatures, including players.

#### /area.json ####
Object template for areas.

#### /room.json ####
Object template for rooms.

#### /exit.json ####
Object template for room exits.

#### /item.json ####
Object template for game items.

#### /time.json ####
Template for the time tracking object attached to World.time.