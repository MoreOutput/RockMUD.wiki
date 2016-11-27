It's best to think of RockMUD as a set of namespaced functions (the namespaces being the modules found within /src) that take in or manipulate the game objects. Game objects are things like players, areas, mobs, items, generalized ai behaviors, time, and object templates.

In practical terms the above intends to say you'll encounter Character.getItem(player, command) rather than player.getItem(command).

Every incoming message results in a 'message object' which is then parsed into a 'command object'. The **command object** is used as a generalized message passing structure for all commands.

The command object is created on the server, and takes the default form:

```js
{
    cmd: '', // {cast} detect hidden ogre
    msg: '', // cast {detect hidden ogre}
    arg: '', // cast {detect hidden} ogre
    input: '', // cast detect hidden {ogre ...}
    last: '', // cast detect hidden {ogre}
    number: 1 // argument target, cast detect hidden 2.ogre
}

// so the command 'cast detect hidden ogre' 
// gives the following object to the cast command

{
    cmd: 'cast',
    msg: 'detect hidden ogre',
    arg: 'detect hidden',
    input: 'ogre',
    last: 'ogre',
    number: 1
}

```

Once we have our command object we match directly against functions found in the Commands module or Skills module. This allows new commands to have a simple api, stay roughly in one place, be easy to find and have easy access to the entire state of the game. These commands are triggered and given the expected parameters in server.js.

Every usable command takes the following form in the Commands.js module.

```js
    Cmds.prototype.test = function(player, commandObject) {};
```

###Overview of directories and files###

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