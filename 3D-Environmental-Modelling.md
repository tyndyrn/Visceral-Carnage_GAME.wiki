# Introduction
This is just a quick run down on my process for making the environments, the techniques I speak about here is how I create my building models and can be applied to many different workflows.

After working on the top down concept of the level with Phoebe; I start thinking about how these would look in 3D, for this I would look at reference material such as photos of buildings and the environment which Kris had already compiled.

I start with a block out which gets the main features of the level in just for reference, this would be the roads and buildings from the concept. Everything should have no real detail besides the shape, this is done so that Kris can more easily work on the designs of the buildings.

Once I receive the draw over of the buildings which is essentially what I'm trying to recreate in 3D I make sure that I work on each building individually just so each building gets time for their details, and to avoid any modeling mistakes such as Ngons, etc.

After deciding on what building to make I then need to make sure whether or not the building I'm working on is meant to be enterable, if so then I use Method A, If not I use method B


***


# Method A: Interiors
_This Method is used to create buildings that have interiors, once I have made the interior I would then use Method B to do the exterior._

I start with a plane and size it up to be the desired width, length and size. I then loop cut along the plane to create the rooms I need, once I've made the rooms I want I then select the faces of the rooms and then inset by the desired thickness of the wall.
![1](https://user-images.githubusercontent.com/103009996/167280593-77058e28-770d-4b08-b91f-3b082c392e98.PNG)


After that I use the knife tool to cut a straight line between two vertexes that cant be inset, Clean the mesh up to be easier to work on since we want to avoid any geometry that will cause issues later such as the corners closest to the area we just had to use the knife tool on.
![2](https://user-images.githubusercontent.com/103009996/167280599-1373c6e1-adae-490d-9ba5-555d0fba75db.PNG)


After that I then extrude the entire plane on the Z axis to create the thickness of the floor. I also then select all the wall faces and extrude along the Z axis to then have a wall at any height I want. To make it easier to add door holes and to unwrap I then select the faces of the wall and split them from the floor so we then have two objects.
![3](https://user-images.githubusercontent.com/103009996/167280601-2ec438ca-4897-4b9e-8852-f5dea9335b3c.PNG)


I then create a single cube at the height I would like for doors and then duplicate and slide them through the wall in places where I need so I can boolean difference them and create a cut in the wall. After the boolean operation I make sure to clean the mesh to remove any ngons and any mistakes that may of been made.
![4](https://user-images.githubusercontent.com/103009996/167280605-8ab4faea-657f-4dfc-a591-aa59415e4be9.PNG)


After this process you are left with the first floor to the building you want, just repeat the process if you want to add multiple floors. This process is mainly how I do interiors but I tend to alter and slightly deviate from this method if I'm going up against something unique like cave interiors where i would mainly work with individual objects rather than entire meshes like this.


***


# Method B: Exteriors
_This Method is used to create buildings that only have exteriors but these techniques also applies to just creating exterior features to buildings._

I start with a cube and stretch it out to the length, width and height I would want the first floor to be. Because this is meant to be a store front with a door to the right and a window to the left I add a single loop cut and move it to move more to the right.
![2](https://user-images.githubusercontent.com/103009996/167280220-9b90c4a4-c719-49ee-8ed4-d86271196360.PNG)


I then would inset the bigger part of the meshes face to size it down and create the height and length of the window. I then add two loop cuts to the window and position them where I want the supports to be. I then select each loop cut and bevel to give them thickness.
![4](https://user-images.githubusercontent.com/103009996/167280234-e5001854-e720-4ea7-9f10-3ea59bf26404.PNG)


Select each face and then extrude into the building.
![4](https://user-images.githubusercontent.com/103009996/167280240-8299ac52-7f31-40c7-93c2-3b2b18ae797f.PNG)


Then for the door, I would make a cube that is the height and width of what I want and then boolean difference into the building to create the door hole and make sure to clean the mesh afterwards.
![5](https://user-images.githubusercontent.com/103009996/167280245-fe9a7430-e48c-40b4-8797-e884108246f0.PNG)


Then after that I would make doors, add clutter props to the building such as vents, fans, rubbish, etc.

The entire process is making sure you work on each face of the building and adding clean geometry as you go, Really it's just looping, extruding and, beveling. I also make sure to have each floor be their own object purely to make them modular so if you decide to change one feature you don't have to delete and work around other geometry.

# "Finished" work with these methods
All the work here are Alpha version / early versions of what these buildings are meant to look like, every building made has been made with the following methods above. Other than just modeling the base buildings it's important to add visual clutter and variety to make your model more interesting and appealing than something with just copy paste details. I've made multiple versions of the same object from the single object, Added bits and pieces hanging off parts of the building all in the name of visual clutter. While these pieces are still Work in Progress its important to see the base of the work before getting to the super polished and detailed version.

![1](https://user-images.githubusercontent.com/103009996/167280900-173f563e-c4f1-4f4a-903e-19381deb06f7.PNG)


![2](https://user-images.githubusercontent.com/103009996/167280904-c7dcdef8-f5ed-47b2-971e-1957bcbee4e5.PNG)


![3](https://user-images.githubusercontent.com/103009996/167280906-c69c5a7b-7840-4e2e-9002-6385ee446aa8.PNG)

