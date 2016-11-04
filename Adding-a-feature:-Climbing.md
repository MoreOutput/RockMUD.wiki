This is a tutorial on how we could implement a climbing mechanic into RockMUD.

The wish-list for this feature is as follows:

* The skill is obtained via ai interaction; when someone signs up for 'mud school' in this case. It is not on any default class skill list. The player should be level one, it should not be added to anyone above level 1.
* We need a consistent api to handle all climbing needs.
* Rooms that require climbing can be reached without the skill; however, a 'climb' check needs to be passed. Failure results in a wait state addition (time penalty). 
* In one of our example rooms a 'critical failure' (when the player does not have the climb skill) should result in a fall resulting in death.

Lets jump right in.

###Goal 1: Obtaining a Climb Skill###
A player should get a permanent addition to their skill list when they join the mud school; this happens via a 'say yes' command when in the same room as the Radghar mob found in midgaard_academy area.

Radghar as his own ai behavior; lets open up /ai/radghar.js and go to the function defined for 'onSay'. The onSay event will fire each time something uses the say command in the same room as the passed in mob. The base code is pasted below:

```js
	onSay: function(mob, roomObj, player, command) {
		if (player.isPlayer && command) {
			if (command.msg.toLowerCase().indexOf('yes') !== -1) {
				Cmd.say(mob, {
			            msg: 'Thats great to hear ' + player.displayName  
                                        +  '! Let me get you signed up. Just a second...',
                                    roomObj: roomObj
				});

				this.currentlyTraining = player.name;
				this.currentStep = 1;

				setTimeout(function() {
				    Cmd.say(mob, {
				        msg: 'Alright, move north from here and we\'ll get you some gear.',
					roomObj: roomObj
				    });	
				}, 1000);
			}
		}
	
```



Lets modify it to apply a skill to the joining player.




