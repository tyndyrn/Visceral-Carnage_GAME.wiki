The base character is modeled using Autodesk Maya, and rigged for Unreal Engine through Blender. 

**Stylistic notes kept in mind for model:**

-Modular - All enemy characters use the same base model with clothing showing whether the enemy NPC is a _Yakuza_ or _Yankii_ (_clothing doesn't indicate whether an NPC is melee or ranged, however, is it for cosmetic variety at this stage_)

-Stylisation - the characters within the game universe are human in appearance and have 'typical' human proportions, with exception to the head/neck which is a lightbulb 

-The game is planned to run as a VR game, so all assets are low poly (max budget 10 000 per model - inc. clothing)

-In saying that, the style of the game is intentionally low poly and blocky

# Naming Conventions
Iterative save files use [_Number_]-[_description_ (_**optional**_)].mb

_For Example_
* 1.mb
* 16-Jacket.mb

The description tag is just to highlight when an iterative save is 'important' in some way. One such example when a new key feature is being worked on. This is supposed to easily identify what stage each iterative save is up to, rather than just a list of numbers. For the most part this is optional and for my own benefit. 

Version 1 of the NPC model was only nicknamed "BaseModel.fbx". At the moment there isn't a naming convention planned to show any adapted or revised versions, though when it's decided it will be included here.  

***

Assets within each Maya scene follow _**PascalCase**_ formatting. This is applicable to Groups, Subtools, Layers, Materials, and Image Planes (references). Groups, Layers and Reference items include a _GRP, _LYR, _Ref, or _Ref_LYR at the end to identify their purpose. 

_For Example_
* Reference items:
  * YankiiTurnaround_Ref _[an image plane in the scene]_
* Layers:
  * Jacket_LYR
  * BaseModel_LYR
  * YankiiTurnaround_Ref_LYR
* Subtools:
  * BaseModel
* Groups:
  * BaseModel_GRP
  * Turnarounds_Ref_GRP

![MayaOutlinerNamingConvention](https://user-images.githubusercontent.com/102124248/166467389-83554683-baf4-4b24-821a-58cfd0a29d99.png) Groups, references and subtools

![LayerNamingConvention](https://user-images.githubusercontent.com/102124248/166467126-d2ab7409-a9c3-427e-8125-f521babaf778.png) Layers



Proper textures haven't been implimented to the Base Model at this point in time, however any placeholder/test materials receive the tag _Mat.

_For Example_
* StandinGlass_Mat


# 2D Character References
2D Character turnarounds for enemies designed by Jackson. Please see _[2D Character Concept](https://github.com/Accident-Prone/Visceral-Carnage_GAME/wiki/2D-Character-Concepting)_ page for more information on that process. Other references include real-human photos for proportion control, and for the clothing, various references of suits, pants, and jackets.

Base character model
![Base](https://cdn.discordapp.com/attachments/953092025895485460/960732514207563776/Body_Ref_1_2.png)
Enemy NPC design 1 - Yankii
![Yankii](https://cdn.discordapp.com/attachments/953092025895485460/960732513851031592/Clothing_Ref_1_2.png)
Enemy NPC design 2 - Yakuza
![Yakuza](https://cdn.discordapp.com/attachments/953092025895485460/960745486468386856/Clothing_Ref_2_2.png)

# 3D Model

The base model is separated into 3 separate pieces: the main character body (inc. neck piece), lightbulb glass, lightbulb filament. This allows for simple modular changes - such as adding alt shapes for the lightbulb glass, which is a potential "stretch-goal" design for later in the game's polish stages. The glass and filament are separate from themselves to allow for other design decisions that could occur later in development that, as it stands, we haven't specifically planned anything for - such as a broken glass alt-head for when the player kills enemies, for example. 

The main character body and the neck connector piece of the lightbulb are considered one piece for this model as there were no intentions to change the design of the connector piece.

I didn't handle rigging the model when it was completed as I have little skill in that area - it was passed on to Deklan once the base model was completed so he could apply the rig in Blender. As the NPCs don't have proper faces, the bones for the head rig are just to control its positioning and has no need to control things such as facial expressions. 

## Development Work in Progress And Notes

![WIP1](https://cdn.discordapp.com/attachments/960479039733260328/964408893893640262/unknown.png) ![WIP2](https://cdn.discordapp.com/attachments/960479039733260328/964415179368574976/unknown.png)
In the initial stages, the model was split into its core pieces - the torso, arm, leg - which were separate from each other. I first detailed the key shapes of the torso, adding edgeloops under where the armpits, chest and waist would sit and defining musculature for the base body. After these more important vertices were added I started working on defining the pieces of the arm, working in broader shapes and trying to loosely match vertices between the arm/torso for when I would need to combine them.
I then worked on the legs in a similar fashion, defining the key divisions and loosely detailing necessary shapes to give it a 'leg' look.

![WIP3](https://user-images.githubusercontent.com/102124248/166939089-a6f41180-e8bb-43bd-ac60-b54fd849dd8a.png)


The elbows have extra edges inserted to limit deformations caused by the rig moving the character, while still preserving the blocky look of the character. These edges define the shapes of the inner elbow and what would be the elbow bone. So far, at least one design has the model’s elbows visible so the base mesh needed the extra detail to prevent it from deforming. Below is the step-by-step setup guide I used, and how it was implemented to the actual base mesh. The edges are softened around the elbow, with the inner elbow line remaining solid to preserve a distinct separation. 
This detail was skipped for the knees, however, as they will remain covered by pants in all iterations and a similar setup will be added to the knees/back of the knees of any bottoms the models are wearing.

![ModellingTutElbow](https://user-images.githubusercontent.com/102124248/166471605-3d7fda70-0202-4ab7-ab6e-80a89aba9a4a.png)
![ModellingActualElbow](https://user-images.githubusercontent.com/102124248/166933748-9daa8de1-132e-4ac1-85d1-6bc48a307a8b.png)



### Hands

Initially, the model's hands were created with the fingers separate, following the original 2D reference sheet. After some discussion and consideration, the hands were changed to have the middle and ring fingers combined as one connected piece. 

This decision was made for several reasons. The first was a stylistic choice - the models are intended to be low-poly and deliberately block-y. It was challenging to make appealing, 'realistic' hand models without increasing the polycount and being tempted to take it too far detail-wise. Aesthetically, the merged fingers seemed more in line with a low-poly look as opposed to having them as separate, block-y pieces. An advantage for this decision was to streamline how many individual pieces needed to be rigged, and thus animated further down the track. 

It was initially suggested merging all the fingers together and leaving the thumb separate, and as a team we went back and forth discussing versions of this idea and eventually decided on leaving the thumb and index finger separate and merging the middle-ring-pinky fingers together. The thought process behind this was to give the model the ability to hold certain objects (for example, guns) that would require the index finger moving independently to the rest of the hand. After some thought and playing around with the new look for the hands, the pinky was also it's own piece to make the stylised hand appear more deliberate and less mitten-like, and also giving the freedom to move the pinky separately in animations if desired.

Like the elbows, the inner joints of the fingers are given extra polys prevent deformation when they bend. This extra detail was added because in the initial planning, the player's hands were going to reuse the hands from the base model.

## Closeups

Hands:

![Hand](https://cdn.discordapp.com/attachments/953100116724699186/965589444252029038/unknown.png)
![HandWireframe](https://cdn.discordapp.com/attachments/960479039733260328/965634509624213554/unknown.png)
![HandWireframePalm](https://user-images.githubusercontent.com/102124248/166934310-27b6df1e-1746-408c-b056-3723cae752c9.png)



## "Finished" Base 3D Model, ready for rigging:

![FinalBaseModelFront](https://cdn.discordapp.com/attachments/960479039733260328/965840906655793212/unknown.png)
![FinalBaseModelSide](https://user-images.githubusercontent.com/102124248/167293238-f107a094-cc9d-41d1-8d49-3e7e873dd8a2.png)
![FinalBaseModelBack](https://user-images.githubusercontent.com/102124248/167293115-1f6cbb54-fb85-4b4e-8492-ac4f85b2772b.png)

Base Model Tris count: 2612

## Planned Revisions
Version 1 of the character model, which at the time of posting is the one currently in the game, will require somewhat minor adjustments made as we enter the polishing phase. Upon seeing the NPC model interacting in-game with the environment, it's clear the tall lightbulb following the original design turnaround is disproportionate to the environment - most notably with indoor locations and doorways that are built to a typical human scale. This makes the model look disproportionate and somewhat cartoonish. As both pieces of the lightbulb are separate pieces and designed to have replacement designs anyway this is as easy as scaling them down as is appropriate. 

A list of revisions (that will likely grow at some stage):
* Resize bulb/filament 

## NPC Model Clothing _WIP_

At this stage, two outfits have been designed and are ready to be modeled. At the time of writing, I am in progress with the first design, the Yankii.

![YankiiOutfit](https://user-images.githubusercontent.com/102124248/166462418-aef5e64e-0ed3-4758-b22d-f8401f7c2299.png)
_[Please note: at this stage the green material is just to show when the base model is accidentally clipping through the clothing and is just a visual tool]_

So far, a lot of the outfit blockout is following the geometry and vertices already present in the base model and positioning them to create the broader shapes of each outfit piece. Once the blockout is completed, and I'm able to see what budget I'm left to work with, then I'll start adding secondary shapes and stylising the pieces. In the case of the Yankii model, it'll probably be seen in the rolled up sleeves and the baggy pants.

Much of the finer details seen in the 2D concepts will be added in textures (buttons, pockets, etc). The shoes will effectively be the base model's feet and details will be added in textures.

The clothing will be modeled separate to the base model and mostly independent to each other. This is in case any future NPC designs end up becoming variations of the preexisting designs - for example jacket lengths, open shirts under jackets instead of button up, etc. - so it can be as simple as adapting modular pieces.