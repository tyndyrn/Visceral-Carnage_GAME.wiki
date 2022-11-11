## Tech Lead Introduction
Hey, Asas621(Deklan) here. Everything going into this tech lead page will be tutorials on to how to make things with workflows I create for the team which I'll try to make as painless as possible. 

This will cover a variety of workflows for substance painter, exporting, importing, etc.

***

## Substance Painter Pixel8r Workflow
Pixel8r tutorial. When you open substance painter you'll get this screen. Follow the settings in the picture to get the right settings to start your project. Make sure you select the right fbx file.
![image](https://user-images.githubusercontent.com/103009996/188338370-f5ac5294-243a-49e9-8863-668b6994d37f.png)
![image](https://user-images.githubusercontent.com/103009996/188338375-aac1b5da-f462-4585-8a55-f25370101db1.png)

To install pixel8r into the project open the github repo and go to the tools section. Drag and drop pixel8r into the bottom bar then a new menu will appear asking you to install pixel8r into susbtance.
Change the settings to match what's on the picture and when its like the picture press ok. What this does is install pixel8r into your susbtance so when you start a new project pixel8r will always be in substance after this.
![image](https://user-images.githubusercontent.com/103009996/188338380-fc2e1874-356e-4526-90e3-d36e297ee70d.png)
![image](https://user-images.githubusercontent.com/103009996/188338387-92848f9d-f33c-4ab4-90d6-eed1e0b3d27f.png)

To find pixel8r go to the filters tab and scroll down. The picture of the blue dog is the pixel8r filter we'll be using for all of our textures so make sure you remember this.
![image](https://user-images.githubusercontent.com/103009996/188338392-87775081-b6c3-4732-83bc-24ecc453a845.png)

Drag four pixel8rs into the layers tab and rename each to the ones in the picture. Diffuse, Normal, Height, and Data. Once renamed go to the properties tab and make sure that each named filter has their corresponding settings.

* Diffuse should only have color enabled.
* Normal should only have NRM enabled.
* Height should only have Height enabled
* Data should only have Rough and Metal enabled

We do this to seperate each of the PBR materials into their own filters to have finer control over how the final texture will look.
To change each setting simply just click on the "pixel8r 2.5" that belongs to each filter. The settings appear in the properties tab.
Once you have the basic setup of pixel8r hierarchy made you can simply copy and paste this setup onto the other parts of the texture set list so you dont have to make it by hand over and over again.

To make the model more compatible with the smart materials and to get a better looking model and material, Go to the texture set settings and scroll down. Bake mesh maps and set the output to 1024, make sure you have use low poly as high poly and then bake selected textures. This will now bake the model and when its done it'll have less problems with smart materials and just look better. 
On a side note in the texture set settings make sure you set "height to normal method" to smooth (sobel) otherwise when apply a material that has a extreme height value your entire material will break and look like a checkerboard.
![image](https://user-images.githubusercontent.com/103009996/188338399-48183dc5-20ae-4589-8b20-d0b5ad37d174.png)

To work with the pixel8r filter simply open the drop down tabs in the properties tab and start changing settings to your liking. I recommend enabling the Bayer dither type and change the value to be a subtle setting. This adds a nice pattern that breaks up the repetitiveness of some textures repeating over and over while also giving the material a nice texture to it.

**NOTE! The following is not necessary to do unless advised. Keep the dimensions to the geometric sequence to retain a common ratio. This means 2 4 8 16 32 64 128 256 512 1024 2048 etc.
Using values outside of these will result in unusual patterns in the textures e.g. unintended stripes, circles and rectangles**

The main part you'll work with is the dimensions>Square pixel count
Changing the value here changes how detailed the material you have is. I recommend setting it to 1024 which is the max with the settings we started the project with and then slowly turn it down to get a better value -- **use only values of the geometric sequence please!**
**If applying to the Diffuse textures, make sure to apply it to both of them**

Keep in mind you can do this on every pixel8r filter so if you change the color filter it will only effect the color so if you want to change the normal, height or roughness you'll need to go to their corresponding filter and change the settings there
![image](https://user-images.githubusercontent.com/103009996/188338407-86ab661b-67b3-4a9d-87ec-71a0ec14a9ff.png)

**Note: Outdated information below, please [Style and Texturing Guide](https://github.com/tyndyrn/Visceral-Carnage_GAME/wiki/Style-and-Texturing-Guide)**

Here i changed all the filters to be 1024 SPC (square pixel count) and then went to the diffuse filter, added the bayer dither type and then changed only the SPC on diffuse filter. This is essentially the work flow and how you'll make the textures for the game.
There is really no set settings that we will apply to every single model texture to ensure it gets the same results on every single model texture so you'll most likely be eyeballing and tweaking here and there to get similar results across the textures you make. It's quite easy to eyeball it with how we set up the project so as long as you have reference material to how dense the SPC you want you'll get it 90% of the time

I'll post some examples of Textures we already have so you get an idea of how dense the SPC should be for the textures you make
A good thing to keep in mind is that based on how big the models and uv's are is whats gonna change how much the SPC value will need to change to get the same result across all models which is why there is no set "copy and paste these settings and done"
![image](https://user-images.githubusercontent.com/103009996/188338447-680b1bc7-6f83-44f2-a74b-80d115f3b182.png)

When working on the buildings you may get a problem where the seams along the buildings are obvious or blatant, similar to this picture
![image](https://user-images.githubusercontent.com/103009996/188338460-6cb7408b-bca3-4058-861a-649f69d0827e.png)

To fix that just change the projection from UV projection to Tri planar projection in the projection settings
![image](https://user-images.githubusercontent.com/103009996/188338467-9397c3ee-1edf-4591-8838-9a2d674d31ab.png)

***

Also if there are specific areas you want to texture only but are having issues this tutorial should give you a way to fix that

https://www.youtube.com/watch?v=n-hDakDNklc

Also if you want more info on what everything in pixel8r does heres the user guide where the creator goes over every setting. Don't use the workflow he describes but take the information that he tells you and you can apply it to the current work flow. This video is for more information on dither types, quantizing, etc

https://www.youtube.com/watch?v=7klql0-VVIw

***

## Exporting from Substance Painter Pixel8r Tutorial
Exporting from Substance Painter is very simple but there are certain things we need to enable to get the best quality as well as to make sure we actually export all our textures in a format we can actually use.

So first things first is Save your project before you export. This is so if you need to make altercations to your textures or feel like changing them later on then all you need to do is open the saved file and then start from where you left off.

Once you have saved and are now fully ready to export your textures in the top left of Substance Painter click file>Export Textures or you can just press ctrl+shift+E to export.
![1](https://user-images.githubusercontent.com/103009996/188339075-62ab6456-4a94-4a14-83dc-b8ed96b7b7fb.PNG)

After opening the export textures menu you'll be prompted with a barrage of options. Don't worry theres only a couple settings you'll need to change which I'll go over.
There are a few important settings that you MUST make sure is right otherwise the textures will be unusable for what we're trying to do.
![2](https://user-images.githubusercontent.com/103009996/188339229-a7708591-c030-4bbf-916c-613b94351302.PNG)

***

These are the main settings you need to make sure is correct:
* make sure "Padding" is set to "No padding (passthrough)".
* "Size" is set to 1024.
* "File type" is set to "png" and is in "8 bits".
* "Output template" is set to 'PBR Metallic Roughness".
* Make sure your "Output directory" is set to an area that you know. The last thing you want is textures dumped randomly onto your pc.

***

While the list is a quick rundown on what needs to be set to get the right settings this part is up to you entirely.
The global settings on the left control what parts of the models actually get exported; For example the gun is broken down into 6 parts, with all of them ticked it will export all 6 parts textures which is 36 textures but if I were to untick 3 of the 6 parts then it will only export the 3 parts worth of textures.

There are some reasons why you would untick certain parts of the model such as if you only made a minor change to a specific part so to save time you only re export that specific parts textures but that's rather advanced so if you are unsure I would recommend just re-exporting the entire models worth of textures.

_TLDR - Textures will only be exported for parts of the gun if the the actual part of the gun is ticked in the global settings._

***

## How to boot project at uni

I don't recommend doing this since it'll take forever to compile all the shaders but if necessary follow the guide.

* To do that access the Visceral Carnage GAME repository which can be accessed by copying the URL and adding a repo from URl.
* Once done access the project builds folder, select the latest build and download from the link provided.
* Once downloaded extract the zip so you have all the contents in its own folder and then double click the file ending in .uproject.
* It'll open up a unreal engine boot window and then you'll have to select the version of Unreal Engine to use, At university just use unreal engine 5.0 or some variation of that.
* Once done just leave it alone and it'll compile all the shaders. Once done open the content drawer and access the maps folder and open the file called Level1_REMAKE.
* Leave it alone and it'll eventually boot into the level and then compile the shaders for that level.
* Once done and to play simply change the play mode from windowed to VR play by clicking the symbol next to the play button and selecting VR play.
* Simply press VR play and then put the headset on and it'll work.

IN ORDER FOR VR TO WORK BOTH OCULUS AND STEAMVR MUST BE RUNNING.

***

## How to get VR working at university

* This is fairly simple but can be confusing for the first time.
* Sign into a PC that has a VR headset attached and then boot up the Oculus app.
* Sign into Oculus and after that the first part is done.
* The second part is now signing into steam and booting steamVR.
* You'll know it worked when steamVR boots and shows a headset and two controllers as symbols on the little window of steamVR.


