### Project Conventions 

#### Room Layers 
Using any number of layers to determine depth. The baseline is 1000000, where foreground decrements 100000. So from deepest to nearest, layers would look like:

- Behind map `11000000`
- Map Ground `1000000`
- Collision Objects `900000`
- Above Player `800000`

All objects that the player can be either in front of or behind, needs a script to set it's depth to the negative y-value. This includes any moving objects and NPCs. As the player moves above the object, their layer will be under the object that should cover them, and vice versa.

#### Logging
There's a custom function called log that will stringify X number of args:

`log("Player Health: ", obj_player.health, ...)`

