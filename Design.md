- Analysis of each level: difficulty, items/power-ups/enemies/bosses. Collision layout.
- Gameplay: Describe the mechanics of how the player plays the game. What rules
does the game implement? What objects need to be defined, what events need to be
raised, and what actions are fired for each event? It may be helpful to break the
objects into subcategories: player characters, non-player characters, room objects
(walls, doors), scoring/health objects (treasure, fuel pellets, first aid kits), controller
objects, etc.
- Controls: Describe the user controls and how these relate to user actions (keyboard/mouse/gamepad)

# Narrative structure

The Galaga Legions have returned as expected, and are using more strategic methods this time, they've taken every planet in their galaxy and are using them as bases, on top of that, they're using special tech called Icems to enhance their fighters and warp to locations at quick speeds. The UGSF prepared fighters and pilots for war, but kept all at base to wait for the Legions to make their move. And they did, they attacked a UGSF outpost, all fighters from the Lunar Command Center were launched and ordered to attack any Galaxian fighters upon sight.

We take the role of the Blast Fighter, a starship aimed to destroy the hostile Galaga forces and their home planet.

# Level Analysis

In Galaga '88, the enemies always spawn from a side of the screen, make a loop and then make it into a general formation. Depending on the enemy, changes the behaviour that the enemies have after getting into formation.

## Stage 1

- The first wave consists of 8 Zako enemies that appear from both sides of the screen, make a loop, and form into a line, shooting you.<br>
- The second wave has 4 Goei and 4 Bon enemies that appear from the lower left side of the screen, making a loop and then getting in the formation.<br>
- The third wave is similar to the second one, but it has Boos type enemies and appears from the lower right side.<br>
- The fourth wave is composed by an Opening Chick enemy followed by 4 Goei and 4 Zako that appear from the upper left side of the screen and make a loop before entering the general lineup.<br>
- The last wave has the same behaviour as the fourth, but its composed by 8 Bons and appear from the upper right side.

This is the final formation of the enemies in this stage.

![Stage1_Final](https://github.com/JanCorredor/ProyectoGalaga-88/blob/main/resources/Wiki/Design/Stage1_Final.png)

## Stage 2

- The first wave consists of a Chick enemy followed by 4 Zako enemies coming from both sides of the screen and make the initial formation.<br>
- The second wave has 2 Chick,4 Goei and 4 Bon enemies that appear from the lower left side of the screen, making a loop and then getting in the formation.<br>
- The third wave is similar to the second one, but it has Boos type enemies instead of Bons and appears from the lower right side.<br>
- The fourth wave is also composed of 2 Chicks, this time followed by 4 Zakos and 4 Goei.The come from the top left side of the screen.<br>
- The fifth wave is fully made of Bon enemies that appear from the top right side of the screen, make a loop and get into the formation.

This is the final formation of the enemies in this stage before the boss appears.

![Stage2_Final](https://github.com/JanCorredor/ProyectoGalaga-88/blob/main/resources/Wiki/Design/Stage2_Final.png)

## Boss

After the enemies of the second stage are all in position a boss appears from the farthest corner of the screen. The Boss moves around the screen in an horizontal zigzag movement and shoots repeatedly to the player.

![StageBoss](https://github.com/JanCorredor/ProyectoGalaga-88/blob/main/resources/Wiki/Design/StageBoss.png)

# Gameplay

Galaga has a very simple gameplay, the player can move to the sides of the screen and shoot upward. The enemies have various behaviours depending on their type. They can shoot at you, ram at you and catch you with their lasers to make you lose a life. The player has 3 lives, if all of them are lost, the game is over.

Whem the player destroys an enemy, they get points that sum on the total points counter.

# Controls
In the arcade version of Galaga 88' you use:
* **The Joystick**: to move the ship to the left or to the right, you cannot move up or down. The ship can't pass beyond the side of screen.
* **A & B Buttons**: You use these buttons to shoot.
* **1 Player Button**: to start the game.

