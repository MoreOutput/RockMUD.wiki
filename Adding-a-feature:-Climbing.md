This is a tutorial on how we could implement a climbing mechanic into RockMUD.

The wish-list for this feature is as follows:

* The skill is obtained via quest; when someone signs up for 'mud school' in this case. It is not on any default class skill list.
* We need a consistent api to handle all climbing needs.
* Rooms that require climbing can be reached without the skill; however, a 'climb' check needs to be passed. Failure results in a wait state addition (time penalty). 
* In one of our example rooms s 'critical failure' (when the player does not have the climb skill) should result in a fall resulting in death.

Lets jump right in.

###Obtaining a Climb Skill###


