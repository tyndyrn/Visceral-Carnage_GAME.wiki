This is just a quick run down on my process for making the environments, the techniques I speak about here is how I create my building models and can be applied to many different workflows.

After working on the top down concept of the level with Phoebe; I start thinking about how these would look in 3D, for this I would look at reference material such as photos of buildings and the environment which Kris had already compiled.

I start with a block out which gets the main features of the level in just for reference, this would be the roads and buildings from the concept. Everything should have no real detail besides the shape, this is done so that Kris can more easily work on the designs of the buildings.

Once I receive the draw over of the buildings which is essentially what I'm trying to recreate in 3D I make sure that I work on each building individually just so each building gets time for their details, and to avoid any modeling mistakes such as Ngons, etc.

After deciding on what building to make I then need to make sure whether or not the building I'm working on is meant to be enterable, if so then I use Method A, If not I use method B


***


Method A:
I start with a plane and size it up to be the desired width, length and size. 

I then loop cut along the plane to create the rooms I need, once I've made the rooms I want i then select the faces of the rooms and then inset by the desired thickness of the wall.

After that I use the knife tool to cut a straight line between two vertexes that cant be inset.

After that I then extrude the entire plane on the Z axis to create the thickness of the floor

I also then select all the wall faces and extrude along the Z axis to then have a wall at any height I want.

To make it easier to add door holes and to unwrap I then select the faces of the wall and split them from the floor so we then have two objects.

I then create a single cube at the height I would like for doors and then duplicate and slide them through the wall in places where I need so I can boolean them and create a cut in the wall.

After the boolean operation I make sure to clean the mesh to remove any ngons and any mistakes that may of been made.

After this process you are left with the first floor to the building you want, just repeat the process if you want to add multiple floors.


***


Method B: