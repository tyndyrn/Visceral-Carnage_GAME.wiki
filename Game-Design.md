# The First 5 Minutes #

You, the player, are deposited at the start of the level in front of a side street bordered by two large buildings. On your left is the front of a convenience store. On your right is a pillar with an short underpass; smaller store fronts are located past it on the main street. It's late night and most stores have closed for the night, but the side street has wall signs that are illuminated, enticing you to follow them down the side street where the light is strongest. As you continue, your eyes are pulled to the enclosed area on your right where there are lights shining over bins against the wall. There is an empty bottle sitting on top of one of them, and you are compelled to pick it up as it's glowing yellow. Throwing it against the wall doesn't change its colour or seem to do anything, so you take it with you. There is nothing new in this area, so you continue down the side street.

There's a building, with stairs leading downwards. There is a light above the door way, and you want to walk down. At the same time, there is another door that's open on the left opposite the stairway. You choose to go to the door way, because it is closest. But walking in, you see a door way across from the entrance and a man walks in, with an abnormally big head shaped like a long light bulb. He notices you and the green light around him turns red, and then he runs towards you. Thinking quick (or in a panic), you yeet the object in your hand in his direction, taking impact on the chest. His light bulb head shatters, a score rewards you and his body crumples to the floor. The bottle that made impact with him also falls to the ground and it's illumination has turned red. You can no longer pick the bottle up but looking around you see you are in what appears to be a living space - you see a couch and a table with other glowing objects you can pick up. You head forward to explore but another man walks around the corner, sees you and rushes forward. You have no objects on hand and before you can reach nearest bottle, the man stops before you and the game ends. 

What are they hiding in that building and how many are there? What kind of score can you get if you manage to knock out all the lightbulb men? Restart to find out.

# Gameplay Mechanics

**One hit one kill** 
Everyone has one life so if anyone takes any damage they die instantly.

**Slow Mo** 
The player is equipped with the ability to slow down time, this lets the player get the advantage in those intense situations especially if they need to dodge bullets.

**X-Ray** 
The player is equipped with the ability to see enemies through walls for a set amount of time. This lets the player know where they need to go and gives them the advantage when they enter a fight.

**Everything is a weapon**
Anything that is intractable by the player can be used as a weapon just by picking it up and swinging or throwing it with enough force.

**Conventional weapons**
On top of having everything as a weapon there are conventional weapons such as guns which have a set amount of ammo and can also be used as a melee weapon if needed.

**Weapon break mechanic** 
While everything is a weapon, those weapons will break if used, This forces the player to constantly be on the move using what ever they can find as a weapon rather than sticking with the single weapon. When the object makes contact with the enemy, a particle animation will occur on impact and remain for a few sections while the object is removed from the scene. This will discourage players from trying to spend time attempting to interact with used weapons and reduce lag from multiple objects.

**Scoring system** 
Killing enemies with specific weapons all gives a different score, combine this with a timer that counts how long its taken you to beat the level which will when combined give the player a grade for the level.

# How do levels work

Every level will start with the player near their vehicle, and their only job is to kill everyone in the level by any way that they want. Once every enemy is killed they are then prompted to return to the car and leave the level. Once at the car they can see their score, time and eventually their grade, after a couple seconds they will be moved to the next level.

NOTE: Multiple levels will not be implemented at this stage

# Enemy Bulb Behaviours

_As of 07/11/22_

The lightbulb heads of the enemies change colours depending on their actions. 
* **Green glow** Currently investigating their assigned routes. Player has not been noticed.
* **Red Glow** Player has been noticed and enemy is actively chasing.
* **Purple Glow** Enemy is within close range of the player and initiating an attack. Players have a few seconds to act before they are "dead" and transferred to the death screen. 