Configuring the game elements can be done in gamification manage space

# Concept

Game elements can be imagined as a stack of blocks that creates an application. The upper blocks depend on the blocks below.
<p align="center">
<img src="https://github.com/rwth-acis/Gamification-Framework/blob/master/docs/image/Picture1.png" width="300">
</p>
Example :
Achievement contains the badge and point. Quest has the action and achievement.

# Gameplay

Two main goals in gamification framework:
* Complete the quest(s)
  * Perform an action or some actions
* Increasing the level
  * Getting more point

Point can be given when players:
* Perform an action
* Get an achievement that contains the point


**_Game rules can be created by configuring the game elements)_**

## Create the Game Rules

### Define the game elements

<p align="center">
<img src="https://github.com/rwth-acis/Gamification-Framework/blob/master/docs/image/gamifyingsteps.PNG" width="600">
</p>

### Configure the constraints

* Level
  * reached if player's point is equal or greater than the point threshold of the level

* Achievement
  * Can contain
    * Badge or
    * Point value or
    * Badge and point value or
    * None of them

* Quest
  * has three status : HIDDEN, REVEALED, COMPLETED
  * All quests are shown in visualization widget except for the hidden quest
  * change quest status HIDDEN to REVEALED constraints
    * If the quest is HIDDEN and
      * If player's point reach some threshold or
      * If other quest is COMPLETED or
      * If player's point reach some threshold and other quest is COMPLETED
  * change quest status REVEALED to COMPLETED constraints
    * If the quest is REVEALED and
      * some actions are performed

### Create the game elements and their constraints in gamification manager space

<p align="center">
<img src="https://github.com/rwth-acis/Gamification-Framework/blob/master/docs/image/widgetsdeps.png" width="300">
</p>

* Go to *Gamification Game Widget*
* *Gamification Game Widget* is the center of other widgets
* Click *Start* and you will be authenticated if you logged in with OpenID connect account
* Select a game and manage its game elements

