The base character is modeled using Autodesk Maya, and rigged for Unreal Engine through Blender. 

Stylistic decisions kept in mind for model:

-Modular - All enemy characters use the same base model with clothing showing whether the enemy NPC is a Yakuza or Yankii (clothing doesn't indicate whether an NPC is melee or ranged, however)

-The game is aiming to run as a VR game, so all assets are low poly (max budget 10 000 per model - inc. clothing)

-In saying that, the style of the game is deliberately low poly and blocky

# Naming Conventions
Iterative save files use [_Number_]-[_description_ (_**optional**_)].mb

_For Example_
* 1.mb
* 16-Jacket.mb

The description tag is just to highlight when an iterative save is 'imporant'. For example, when a new key feature is being worked on. This is supposed to easily identify what stage each iterative save is up to, rather than just a list of numbers.

***

Assets within each Maya scene follow **_PascalCase _** formatting. Layers and Reference items include a _LYR, _Ref, or _Ref_LYR at the end to identify their purpose. 
_For Example_
* Reference items:
  * YankiiTurnaround_Ref
* Layers:
  * Jacket_LYR
  * BaseModel_LYR
  * YankiiTurnaround_Ref_LYR
* Subtools:
  * BaseModel


# 2D Character References
2D Character turnarounds for enemies designed by Jackson. Other references include real-human photos for proportion control.

Base character model
![Base](https://cdn.discordapp.com/attachments/953092025895485460/960732514207563776/Body_Ref_1_2.png)
Enemy NPC design 1 - Yankii
![Yankii](https://cdn.discordapp.com/attachments/953092025895485460/960732513851031592/Clothing_Ref_1_2.png)
Enemy NPC design 2 - Yakuza
![Yakuza](https://cdn.discordapp.com/attachments/953092025895485460/960745486468386856/Clothing_Ref_2_2.png)

# 3D Model

The base model is separated into 3 separate pieces: the main character body (inc. neck piece), lightbulb glass, lightbulb filament. This allows for simple modular changes - such as adding alt shapes for the lightbulb glass, which is a potential "stretch-goal" design for later in the game's polish stages. The glass and filament are separate from themselves to allow for other design decisions that could occur later in development - such as a broken glass-alt model for when the player kills enemies, for example. 

## Development Work in Progress, And Justifications
![WIP1](https://cdn.discordapp.com/attachments/960479039733260328/964408893893640262/unknown.png) ![WIP2](https://cdn.discordapp.com/attachments/960479039733260328/964415179368574976/unknown.png)

### Hands

Initially, the model's hands were created with the fingers separate, following the original 2D reference sheet. After some discussion and consideration, the hands were changed to have the middle and ring fingers combined as one connected piece. 

This decision was made for several reasons. The first was a stylistic choice - the models are intended to be low-poly and deliberately block-y. It was challenging to make appealing, 'realistic' hand models without increasing the polycount and being tempted to take it too far detail-wise. Aesthetically, the merged fingers seemed more in line with a low-poly look as opposed to having them as separate, block-y pieces. An advantage for this decision was to streamline how many individual pieces needed to be rigged, and thus animated further down the track. 

It was initially suggested merging all the fingers together and leaving the thumb separate, and as a team we went back and forth discussing versions of this idea and eventually decided on leaving the thumb and index finger separate and merging the middle-ring-pinky fingers together. The thought process behind this was to give the model the ability to hold certain objects (for example, guns) that would require the index finger moving independently to the rest of the hand. After some thought and playing around with the new look for the hands, the pinky was also it's own piece to make the stylised hand appear more deliberate and less mitten-like, and also giving the freedom to move the pinky separately in animations if desired.

## Closeups

Hands:

![Hand](https://cdn.discordapp.com/attachments/953100116724699186/965589444252029038/unknown.png)
![HandWireframe](https://cdn.discordapp.com/attachments/960479039733260328/965634509624213554/unknown.png)
![HandWireframePalm](https://cdn.discordapp.com/attachments/960479039733260328/965792312464666674/unknown.png)

"Finished" Base 3D Model, ready for rigging:

![](https://cdn.discordapp.com/attachments/960479039733260328/965840906655793212/unknown.png)
Base Model Tris count: 2612
