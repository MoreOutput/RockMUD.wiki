The primary goal when RockMUD development started was to create a mud server that allowed someone to quickly write MUDs. Effort has been put into making the core model as simple as possible --- RockMUD does not try to be overly modular. You will not find each command in its own file (they're all defined in commands.js). It's best to think of RockMUD as a set of namespaced functions (the namespaces being the modules found within /src) that take in or manipulate the game objects. Generally speaking there are four 'game objects': Entities, Items, Rooms, and Areas. This simplification does omit the notion of the overall 'world/game state', classes/races, ai behaviors and both players and mobs are represented by 'Entities'.

In practical terms the above intends to say you'll encounter Character.getItem(player, command) rather than player.getItem(command).

### Implementing a new command
This is a quick run through of implementing a new command. This command should send a players hp to everyone in the current room.

All incoming commands are parsed into a 'command object' It takes the following form:

```js
{
    cmd: '', // {cast} spark boar
    msg: '', // cast {spark boar}
    arg: '', // cast {spark} boar
    input: '', // cast spark {boar ...}
    number: 1, // augment target -- cast spark 2.boar
    roomObj: roomObj // optional -- allows for commands to skip redundant room lookup
}
```

This command object's cmd property (command.cmd) is matched against the functions on the Commands module. If it's found the player object and the command object are passed in. All commands work this way. There is no command white-list. 

So to implement our 'report' command we add the following in src/Commands.js

```js
Commands.prototype.report = function(player, command) {
    var roomObj = World.getRoomObject(player.area, player.roomid);
   
    World.msgPlayer(player, {msg: 'You report your status to everyone in the room'});

    World.msgRoom(roomObj, {
        msg: player.displayName ' has ' +  player.chp + ' remaining hps.',
        // if this property is found the passed in names do not get the message
        playerName: player.name 
    });
};
```

Now a player can type report and the following output can be expected:

**The player gets:**

> You report your status to everyone in the room

**Everyone else in the room receives:**

> Ghar has 55 remaining hps.
 

This should give you an idea of how RockMUD development generally works; every game command is implemented in this way. Ideally they should be written in a way that allows mobs and players to use them, so they can be used in AI.

While game entities do not actually receive messages everyone else in the room would. For example if we wanted to fire this command from a mobs perspective (giving the room the mobs hps) we would do the following in the AI:

```js
Cmd.report(mob);
// if we had a roomObj we would pass it in as a second parameter formatted like a commnad object
// for example: Cmd.report(mob, {roomObj: roomObj});
```
