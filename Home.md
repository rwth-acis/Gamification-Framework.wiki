# Gamification-Framework
This wiki describes the specification of game elements and how to use them.

## Game elements specification
Here are the game elements that are used in Gamification-Framework. From the implementation point of view, they are divided into two categories, implicit implementation and explicit implementation. 
### Explicit
* Quest
	- Members need to configure the [[quest|Game-Element-Quest]] in Gamification Manager
* Action
	- Members need to configure the [[achievement|Game-Element-Achievement]] in Gamification Manager
* Badge
	- Members need to configure the [[badge|Game-Element-Badge]] in Gamification Manager
* Achievement
	- Members need to configure the [[achievement|Game-Element-Achievement]] in Gamification Manager
* Level 
	- Members need to configure the [[level|Game-Element-Level]] in Gamification Manager
* Point
	- Members need to configure the [[point|Game-Element-Point]] unit name in Gamification Manager
* Leaderboard
	- Leaderboard is automatically calculated. Members do not have to configure the game element

### Implicit
* Notification 
	- Notification will appear after the member perform an action, gain achievement or badge or new level, and complete the quest. Game elements that support notification will have *use_notification* and *notification_message* column in Gamification Manager. *use_notification* has a boolean type, if it is false, *notification_message* will not appear
* Progress
	- Progress is automatically calculated. Members do not have to configure the game element


