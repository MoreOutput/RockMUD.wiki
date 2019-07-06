Think of RockMUD as a set of namespaced functions (the namespaces being the modules found within /src) that take in or manipulate the game objects. Game objects are things like players, areas, mobs, items, generalized ai behaviors, game time, and object templates.

In practical terms the above intends to say you'll encounter 'var item = Character.getItem(player, command)' rather than 'var item = player.getItem(command)'. Just a further example, you will use player.name rather than player.getName().

## Overview of Command Processing 

Every incoming message take the form of a **'message object**' which is then parsed into a **'command object'** on the server. The **command object** is used as a generalized message passing structure for all commands.

To illustrate, lets assume a user enters 'cast detect hidden rok' on the client. When this happens the server will get a **message object** in the following form:

```js 
{msg: 'cast detect hidden rok'}
```

A **command object** is then created on the server, and will look like:

```js
// this object is created, for each incoming websocket 'command',
// in Commands.js, createCommandObject()
{
    cmd: 'cast', 
    msg: 'detect hidden rok',
    arg: 'detect hidden',
    input: 'rok',
    last: 'rok',
    second: 'detect',
    number: 1
};

```

Once we have our command object we match the cmds property directly against functions found in the Commands module or Skills module.

Every usable command takes the following form in the Commands.js module. [You can learn more about command objects by reading the command tutorial.](https://github.com/MoreOutput/RockMUD/wiki/Implementing-A-New-Command)


```js
// the command parameter is our command object
Cmds.prototype.cast = function(player, command) {};
```
