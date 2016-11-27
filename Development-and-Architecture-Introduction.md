It's best to think of RockMUD as a set of namespaced functions (the namespaces being the modules found within /src) that take in or manipulate the game objects. Game objects are things like players, areas, mobs, items, generalized ai behaviors, time, and object templates.

In practical terms the above intends to say you'll encounter Character.getItem(player, command) rather than player.getItem(command).

###Overview of Command Processing###

Every incoming message results in a **'message object**' which is then parsed into a **'command object'**. The **command object** is used as a generalized message passing structure for all commands. Messages from the front end and the corresponding responses must be **'message objects**'.

To illustrate, lets assume a user enters 'say hello' on the client -- hoping to trigger the say command. When this happens the server will get a **message object** in the following form:

```js
    // emit must always be 'cmd' to pick up the rockmud websocket parser
   // you could override this if you need a custom event
    {msg: 'say hello', emit: 'cmd'}
```

A **command object** is then created on the server, and will look like:

```js
// this object is created in Commands.js, createCommandObject()
{
    cmd: 'say',
    msg: 'hello',
    arg: 'hello',
    input: 'hello',
    last: 'hello',
    number: 1
}

```

Once we have our command object we match the cmds property directly against functions found in the Commands module or Skills module. This allows new commands to have a simple api, stay roughly in one place, be easy to find and have easy access to the entire state of the game. These commands are triggered and given the expected parameters in server.js.

Every usable command takes the following form in the Commands.js module.

```js
    // command is our command object
    Cmds.prototype.say = function(player, command) {};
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