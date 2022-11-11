## _Last update: 06/10/22, revisions made to dithering and stamps, and art_
When making the stamps, click off all materials except color. Use height, roughness and metalness if desired. Height, roughness and metalness can be adjusted on the eraser as well if you don't like the effect.

If using flat colours for textures, duplicate the Pixel8r diffuse layer, paste and then change the dithering type on the copy from Bayer to Blue Noise.

Some gradient in the shadows is now an option 

# Style Guide
This is predominately for all the illustrations and art produced for in game assets and marketing. It's been split into Art and Texturing.

# Art Guide

This is gonna be edited but this is what I have at the moment for a general idea of the art style to be used in marketing materials - though I am open to constructive feedback if people feel the style doesn't match. Thus these are subject to change dependant on the feedback received. 

General summary is:
* Dark shadows containing gradient shading
* Linework of varying thickness, tapering off to sharp points
* Bright neons for rim lights or highlights - think of it as colours bouncing off the neon lighting from the surrounds or other bulb men but there's no sense to it. Colour them by gradient
* Angular strokes and shapes are more pronounced than curves (most noticeable on the bulb heads)

![](https://cdn.discordapp.com/attachments/1014117577351495750/1021059280163582042/ArtStyleGuide.png)

**note this is out of date!**[Character art from 07/10/22](https://cdn.discordapp.com/attachments/1010783334294630460/1027610878746570783/CharacterARt.png) featuring Yankii and Yakuza 

[Current Character art featuring the Yankii - this is the style we are going with for the game's artwork!](https://cdn.discordapp.com/attachments/953092025895485460/1036991280699408394/unknown.png)

## Layer Guide for the Artwork
Notes:
* colours are flats or have minor gradients.
* Use a Hard Round Pressure Brush at 100% opacity for the lineart
* The lineart of the lightbulb is of the bulb colour
* Use an Air Brush or equivalent for the glow around the lightbulbs
* Shade layer contains both the hard line black shadows and screentone dots. I used Photoshop's Kyle's Screentones 38 at texture scale of 300%, though I adjust according to the size of the image resolution. Opacity reduction for the edges of the hard shadows and screentone can be done but only minimally. 
* Highlight line layer should ideally have bright colours at full saturation, and be a gradient of analogus colours. 
* Shading can be used for the lightbulb with higher opacity at the edges. 
![](https://cdn.discordapp.com/attachments/1010151831684534272/1038059036119138324/Layer_Guide.png)

# Modelling information 

* Keep to a range of 200 - 2000 tris
* Small props between 200 - 700
* Large props between 200 - 2000
* Minimize tri count where possible, but keep rounded objects round

**Current known ranges of tris on objects**
* Bottles : 656 - 864
* Nambu m60 : 4388 **

**_note: exception made for Nambu m60 as it is one of the first objects modelled before a tri-count was established. No others objects to be anywhere near this tri count!_

Enemy characters (tri count exempted since they are special models)
* Yakuza : 5596
* Yankii : 5510

# Unwrapping information

* Always check that the textile density (using the checker pattern) is consistent across the entire model
* No stretching textiles - this will show poorly with pixilation
* No overlapping UVs
* Maximum of 2 materials where necessary, otherwise keep to one; if clear distinct lines are absolutely necessary these are easier achieved using 2 materials. 

# Texturing Guide

**We are going for realism or as realistic as possible with pixelated textures**. Finer details are expected to be lost, but we want to suggest that there are finer details. 

## Colour Schemes

stuff to go here

## Detailing on Props
The game aesthetics is dirt and grim - we are set in 1980s crime-filled streets. **New and clean furniture and props are absent unless its for an area intended to impress such as the VIP Bar and the Boss Room.** Damage, staining and graffiti is expected on almost everything else. Keep it realistic and not over the top. An image below shows typical wear and tear:
![](https://cdn.discordapp.com/attachments/640545529582977055/1039133783221342218/PropsFilth.png)

## Pixel8r
see [Deklan's Pixel9r tutorial](https://github.com/tyndyrn/Visceral-Carnage_GAME/wiki/Tech-Lead---How-to's#substance-painter-pixel8r-workflow). 
**Note Please review the next step on Pixel Consistency**

## Pixel Consistency
* We aren't going for _exact_ pixel dimensions across all models but we want them to pass as similar as possible.
* Many of the props have had their UVs checked against a base - in this case it was the urinal prop, so ideally there shouldn't be any need to adjust the pixel dimensions in pixel8r. 
* Easiest way to visually compare and check is to drag-drop the props to test against (e.g. the urinal) into Unity/Maya/Blender and apply the **Diffuse** textures to the corresponding props.  
* Pixels should be 1:1 ratio - no rectangles. 

Example in image below - the urinal and can display the desired pixel density while the other objects are too small (ignore the bucket, it shows ok in game) These objects were all unwrapped in Maya in the same scene to ensure similar textile density. 

![](https://cdn.discordapp.com/attachments/640545529582977055/1039150037487337492/image.png)

If changes to Pixel Dimensions are necessary i.e. pixel density is obviously too big or too small, this can be completed here:
**Properties - Filter > Parameters > Dimensions**
![](https://cdn.discordapp.com/attachments/640545529582977055/1040576144564559872/image.png)
* Leave "Separate XY Pixel Count" as False since we want the pixels to be 1:1 in size.
* **NOTE! Keep the dimensions to the geometric sequence to retain a common ratio.** This means 128, 256, 512, 1024 and 2048. Using values outside of these will result in unusual patterns in the textures e.g. unintended stripes, circles and rectangles which we do not want. 
* **NOTE! Applicable only to Buildings** If you want higher textile density values e.g 2048, 4096 to obtain smaller pixels, change size in the General Properties:

![](https://cdn.discordapp.com/attachments/640545529582977055/1040576185463218206/image.png)

## Dithering

Dithering is used to add variation and visual interest in the textures. This option is found on the Pixel8r 2.5 filter layer under **Properties - Filter -> Parameters -> Dithering**

* **Only change the dithering in the Pixel8r 2.5 Diffuse** filter layer, as we only want to apply dithering to the colour material. Do not change it in any of the other layers.
* Dithering type to use is **Bayer** in all textures
* If using flat colours for textures, duplicate the Diffuse layer and place the copy under the original Diffuse layer. Then change the dithering type from Bayer into **Blue Noise**. The two dithering types will combine and create more visual interest.
* For both dithering types ensure the blend mode is Soft Light
* For both dithering types, keep the blend strength between 0.2 and 0.4 - adjust within this range to your taste.

Also change **Pixelated Style -> Downscale Mode : Nearest Softer**

Change it in the Diffuse Layer of Pixel8r, located under Dithering, as well as change the Pixelated Style to Nearest Softer (it looks nicer imo)
![](https://cdn.discordapp.com/attachments/1014117577351495750/1020980417786019860/DitherDetails_highlights.png)

Texture Flow Chart featuring Tahlia's Ramen A-Frame
![](https://cdn.discordapp.com/attachments/640545529582977055/1027575483648450622/textureFlowChart.png)

## The Stamps
This is predominately for Thalia, but anyone can create stamps if they so desire.

**Important to note:**
* stamp ratio is 1:1 so make sure you use a square canvas - a different ratio will cause stretching.
* png is used for the colour image
* jpg is used for the alpha (black background, white silhouette)
* If not providing an alpha for a stamp and the stamp should have distinct outlines all round, give some buffer between the image and the edges of the canvas to avoid the extreme edges of the image fading out due to the brush. 
* Keep the stamps brightly coloured and on the lighter end of the spectrum. We've yet to test how they will appear with the in-game lighting. Information will be updated after testing!
* Retain all files used for creating the stamps, save as psd. files (Kris uses PaintTool Sai at home, which is limited in what file types it can open ): )

**Reference images**

Designs are to be based on realism - i.e. anything that would realistically be used for marketing in Japan and internationally during the 1980s. Granted some Japanese advertisements from the 1980s were bizarre so feel free to incorporate that.
I've set a up a pinterest board with some posters, bottles, cans and vending machines from around that time period here:
[VC Reference Material](https://pin.it/1175yjT)

Also found this neat article about Japanese whiskey from 1980s for label reference, but avoid replicating entirely. Some of the bottle shapes we have in game don't match any of these anyhow
[Forgotten Japanese Whiskies of the 1980s and 90s](https://aarongilbreath.medium.com/forgotten-japanese-whiskies-of-the-1980s-and-90s-20bc3dea3d13)

**Fonts on Posters etc**

Writing will only be visible on large signs and advertisements - the majority of times, lines for paragraphs is sufficient due to pixelating. The majority of posters, magazines etc have text printed on. Use a version of Mincho for Japanese characters (Shippori Mincho is on Google Fonts), for English anything that is free to use. We aren't planning to sell this game, but lets pretend we are and only use fonts that won't (theoretically) get us into legal trouble. Avoid font that looks handwritten or handwriting signs, unless it is logical for that particular design. 

**Manga, Magazines, Posters and Newspapers**

* If the image is something that would be drawn, it is acceptable for it to have lineart present. 
* If the image is meant to represent photography, lineart should not be noticeable.

**Textures mimicking objects**

Since we pretending they are real objects, they should not have a discernable outline e.g. objects in vending machine, filling inaccessible shelves.
Also we want them as front facing objects or top facing objects depending on what is it and where it will be located. 
e.g. if creating a stamp as a stand in for a can in the vending machine, use a rectangle shape.

## Applying the Stamps

Useful videos to watch on the method are here:
* [Substance Painter - Importing images by jofftect @ youtube](https://www.youtube.com/watch?v=HVw5EuegHlg)
* [Decals and Alphas in Substance Painter by jofftect @ youtube](https://www.youtube.com/watch?v=rB1flXDHIxE)
* [Substance Painter, Adobe Photoshop - How To Stamp On Logos by Travis Davids @ youtube](https://www.youtube.com/watch?v=F4b287nwjYY)

Quick Summary:
* Open File Explorer to the location of the stamps. Click, drag and drop into the Assets Library. The following window will open:

![](https://cdn.discordapp.com/attachments/1014117577351495750/1020980007000100934/imPortResources.PNG)

PNG Images should be recorded as texture, while JPG alphas (white silhouette, black background) are recorded as alpha. 
It's not necessary to import to your library, it just means it will be in the asset list the next time you open the project.

* Once imported the images will appear in your assets library. Go to Property - Paint. Click, drag and drop the alpha into the Alpha slot, and the image into the Base Color Slot, like the image below.
* Under **materials** check off all options aside from color
* If you do want height, metalness and roughness applied to a stamp, select and adjust accordingly. 

![](https://cdn.discordapp.com/attachments/1014117577351495750/1020980007922839562/imPortResources_properties.PNG)

* If everything is in place properly the end results should look like this:

![](https://cdn.discordapp.com/attachments/1014117577351495750/1020980007528579162/imPortResources_paintOrStamp.PNG)

Use the mouse to stamp the image in place. CLick-drag or using the stylus will drag the image as though it's a paintbrush.
* If you have multiple images with the same alpha map, you only need to drag the images into the Base Color to change them. Not having an alpha map doesn't prevent the stamps from being used, but they will be restricted by the standard brush alpha (circular with fading outer edges)
