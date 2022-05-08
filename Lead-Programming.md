# Introduction
This project was created with the Unreal Engine (version 4.27.2, although any version of 4.27 will work). All of the code has been done in Unreal's visual scripting language called Blueprints.

Below is an example of a simple blueprint used in Visceral Carnage. This blueprint is used in the FirstPersonCharacter blueprint when the player gets hit by either a melee attack from an enemy or an enemy projectile.
![image](https://user-images.githubusercontent.com/48279457/167301716-4903cb98-6417-4c40-b5ee-22539c2313d9.png)
How it works is when the event Game Over is called, the game is paused, then a Widget (UI element) called FPSGame Over Menu is created for the player, adds it to the player screen then shows the mouse cursor.

