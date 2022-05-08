# Introduction
This project was created with the Unreal Engine (version 4.27.2, although any version of 4.27 will work). All of the code has been done in Unreal's visual scripting language called Blueprints.

Below is an example of a simple blueprint used in Visceral Carnage. This blueprint is used in the FirstPersonCharacter blueprint when the player gets hit by either a melee attack from an enemy or an enemy projectile.
![image](https://user-images.githubusercontent.com/48279457/167301716-4903cb98-6417-4c40-b5ee-22539c2313d9.png)
How it works is when the event Game Over is called, the game is paused, then a Widget (UI element) called FPSGame Over Menu is created for the player, adds it to the player screen then shows the mouse cursor.

## Widgets
Widgets are Unreal's version of Unity's Canvas. However, a separate window is created for you to be able to edit the widget. Below is what the VR Game Over Menu widget looks like in the designer view. Below that is the 'graph' (blueprint) view. 
![image](https://user-images.githubusercontent.com/48279457/167301970-199db6b7-48af-4ccc-b7d3-209f9f3c8126.png)
![image](https://user-images.githubusercontent.com/48279457/167302037-dd58aea6-5d30-4457-b50b-2bcb26750c5c.png)

# More on the Blueprints
A large majority of the blueprints implemented in the game have comments in them describing what they do. This is so future users know what each event does. Functions that are not clear on what they do will typically have a comment paired with it. Below is an example of the MeleeItem Blueprint.
![image](https://user-images.githubusercontent.com/48279457/167303219-21c11c51-8ec7-4c08-bae0-2559e854ede0.png)
This is the reason why there is not much on what each blueprint does in this wiki here (unless it is a very complicated blueprint, in which case it will have its own separate section here).

