# Gamification-Framework
This wiki describes the specification of game elements and how to use them.

## Game elements
Here are the game elements that are used in Gamification-Framework. From the implementation point of view, they are divided into two categories, implicit implementation and explicit implementation. 
### Explicit
* Quest
* Action
* Badge
* Achievement
* Level 
* Point
* Leaderboard

### Implicit
* Notification 
	- Notification will appear after the member perform an action, gain achievement or badge or new level, and complete the quest. Game elements that support notification will have *use_notification* and *notification_message* column in Gamification Manager. *use_notification* has a boolean type, if it is false, *notification_message* will not appear
* Progress
	- Progress is automatically calculated. Members do not have to configure the game element


