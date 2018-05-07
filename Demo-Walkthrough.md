# Engine Demo

All of the demo code can be seen in the Game.Core project. The following are the features implemented in this demo:

## Loading Screen

The loading screen consists of a "Loading.." text on screen along with a green grid drawn on-screen. This scene is interactive while resource loading takes place. The scene has an active "free camera" which can we moved with W,A,S and D keys. The camera can also be rotated by holding down the left button and moving the mouse. The following are the systems which majorly play a role in this:
- *Async Resource Loading*: ResourceManager loads the level asynchronously while allowing other operations.
- *DebugDraw*: The grid being drawn uses the debug draw system.
- *UI Canvas*: The canvas system is used to write "Loading..." on-screen.

## Player Movement

Use W,A,D for navigation of the player (human character). On pressing 'W' the player moves forward and begins the walking animation. On pressing 'A' or 'D' the player is rotated as well as it's movement direction.  \
**Systems**
- *Animation* : Animation of main character and blending. 
- *Input*: Keyboard input. 
- *Camera*: Third person camera attached to the player entity moves around with it. 

## Weapons System

Press 'Z' to switch between weapons. There are 3 weapon models in this demo. These weapons also move with the bone they are attached to (hand bone in this demo), as well as with the player as a whole. More info on skeletal animation page

## Asynchronous Animation

In the demo, 3 insect enemies can be seen in front of the player. These enemies are asynchronously animated (posing at different timepoints of the animation clip).

## Tree: Asynchronous entity loading

Move the main character to the left from the initial position and keep walking. You should notice a tree pop in and out of existence depending on the distance of the characters from the entity itself. This is to show case the asynchronous resource loading capability of the engine.   \

**Systems**
- *Async Resource Loading*: The mesh file and the textures are loaded to memory when the player is close by and then it is unloaded from memory when the player is farther away.
- *Event System*: The entity is notified when the resources are loaded/unloaded. by the entity system.

## Terrain

The scene contains a flat terrain with which the physics objects can interact with. The physics middleware issue of colliding with the terrain mesh which is anything other than flat persists. Hence, had to make the terrain flat.  

## Debug Draw samples

Open the console using the tilde(~) key and type in "SwitchCam". This should switch to the "FreeCam" mode. Move the camera around using the W,A,S and D keys and hold the left mouse button to rotate the camera. Above the terrain you should be able to see debug draw sample draw calls being drawn. 

## Interactive physics objects

There is a sphere and cube in the middle of the terrain entity. These objects are interactable. Move the player towards the objects and try colliding with them. The player characters collision box should collide with these objects and the physics middleware should move the objects around. 

## Console

Use the tilde(~) key to open the console. Type in 'list' to list all available commands. For help, type in 'help commandName' to get help for the particular command. 
