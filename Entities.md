A Entity is Object in your scene your scene can exist out of three things:
-1. Entities -2. Terrain -3. Skybox

Now Lets create a entity: `BOB = Entity(window,world,(0,0,0),"PRESET CUBE",size=(40,40,40))`
The entity consists of - `(window,word,position,model)`

NOTE: if you want an entity without a physics body it WONT render unless you do `entity.force_draw()`

