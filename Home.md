# Engine


## Introduction

DirectX11 based Game engine. This document aims to provide an overall idea of how the game is implemented.
This engine uses ReactPhysics3D for physics and collisions. ReactPhysics3D is written and maintained by Daniel Chappuis. GitHub: https://github.com/DanielChappuis/reactphysics3d

## Solution Structure

- *Engine* - Contains the game engine framework. Consists of a rendering system with DirectX underneath and other interfaces which can be extended for a game. 
- *Game.Core* - Implements engine interfaces and the game logic. 
- *Game* - The main application project. Initializes the game.
- *Engine.Tests* - Contains all engine related tests. (Currently there are no tests)
- *Game.Core.Tests* - Contains all game logic related tests. (Currently there are no tests)

## Engine Demo

Once you're done building the game solution, you can run the "Game" project to run Engine demo. For more on the engine demo go to [Demo Walkthrough](Demo-Walkthrough) page.

## Engine Structure

The engine interfaces and class structure will be defined here along with other required details to understand the architecture of the engine. 

### Core Game and System Core

The Core Game class loads and initializes required resources, windows and binds DirectX to the main render target. Once initialization is complete, it enters into the main game loop. The CoreGame class is responsible for running the the game loop and keeping track of the state of the game. 

The game loop runs and updates the logic in the following order:
- Update Timer. Ensure all timing related data is updated.
- Clear the screen of any rendering artifacts.
- If console is enabled, call the internal tick function of the console. 
- Process all queued events.
- Update the game instance's current camera. Calls the tick function of the camera. 
- Update and call the tick function the game instance itself.
- Update all game entities bound to the game instance. 
- Render all entities on screen. 

### Rendering 

The following are the primitives used by the rendering pipeline. 

- Meshes: Each entity can have a mesh associated with it. This mesh represents the 3D model of the entity.
- Materials: Each entity can also have a material associated with it. It uses the default shaders and textures if custom textures and shaders are not provided. A material can be applied to any number of entities
- Lights: Currently only Point Light and Directional Light are supported. 
- Skybox: Uses a cubemap to represent a sky and uses it's own shaders to render the skybox. 

#### Rendering Order

The rendering order is explicit in the implementation of `void CoreGame::Draw()` function. The order is as follows
- Draw entities (along with wireframe if debug draw is enabled)
- Skybox
- Render queued debug draw shapes
- UI Canvas
- If enabled, render console text on screen. 

### IGame Interface

An abstract class which represents the game instance. This interface will contain require an concrete implementation of the game logic as an instance of a concrete IGame class binds with the Core Game instance. So, a typical game implementation will look like

```C++
auto game = new CoreGame("config.json");
game->Initialize(hInstance, nCmdShow);
auto gInstance = Game::CreateInstance(); //Where "Game" is an implementation of IGame
game->Bind(gInstance);
gInstance->Initialize();
game->Run();
```

### Entity (Game Object)
An entity represents any object that will be part of the game instance or game "scene". Any game instance will contain a map of entities referred to by strings. So, `entities["myEntity"]` will represent an object in the game instance with the name "myEntity". The entity object can have multiple properties which can be mutated or transformed throughout the lifetime of the game instance. 

For example, `entities["myEntity"]->SetPosition(Vector3(1,1,1))` sets the position of the object in the game world. The entity class can be inherited and tweaked to define more custom behavior if required. 

Each entity has a rigidBody that contains its physics properties (velocities, positions, colliders, etc.).    
There are a variety of colliders available for use:
```C++
CreateSphereCollider(rp3d::decimal radius, std::string collisionGroupName = "default"); // Sphere
CreateBoxCollider(rp3d::Vector3 halfwidths, rp3d::Vector3 offset = rp3d::Vector3(0, 0, 0), std::string collisionGroupName = "default"); // AABB
CreateCapsuleCollider(rp3d::decimal radius, rp3d::decimal height); // Capsule
CreateCylinderCollider(rp3d::decimal radius, rp3d::decimal height); // Cylinder
// Example:
auto wEntity = new WeaponEntity(resource->GetMesh("mace"), resource->GetMaterial("mace"), rp3d::Vector3(0, 0, 5), dynamicsWorld); // An entity, complete with mesh, material, orientation, and physics world reference
entity->CreateBoxCollider(rp3d::Vector3(.5, .5, .5)); // Add a box collider;
```
For more reference on the physics, see http://www.reactphysics3d.com/usermanual.html

### UI
Screen space UI elements (UIComponent) come in two forms: UIText and UIImage. All UIComponents are kept track of in a <std::string, UIComponent*> map inside IGame's instance of UICanvas. To easily create a HUD, use the HUD Editor (see: https://github.com/nitvic793/rotvic-engine/wiki/Console), and call the LoadHUDFile(std::string) method in your Game's Initialize method.    
UI elements can also be created through code.
Ex. 
```C++
new UIText(XMFLOAT3 position, std::wstring text, float size, SpriteFont* font, XMFLOAT4 color); // Constructor for UIText new UIImage(XMFLOAT3 position, XMFLOAT4 tint, std::string imageFilePath, SystemCore* core, XMFLOAT2 scale); // Constructor for UIImage
uiCanvas->AddComponent(UIComponent* element, std::string key); // Add an element to the UI element map
uiCanvas->mUIElements[std::string key]; // Get a component from the map
uiCanvas->RemoveComponent(std::string key); // Add an element to the UI element map
```

### "Scripting"
There is an extendable Script class for "scripting" purposes. Simply create a new class in your Game.Core project and extend Script. Code away, and when you're done, create an instance in a vector of Script* objects in Game.cpp using the "new" keyword and pass that into the constructor for an entity. The entity will the run the Start method on startup and the Update every frame. You can also use <dynamic_cast> in Game to access any specialty functions you wrote in the script.
ex. In the demo we have a script "Flocker"
```C++
auto entity = new Entity(resource->GetMesh("bee"), resource->GetMaterial("bee"), rp3d::Vector3(0, -5, 25), dynamicsWorld, { new Flocker() }); // Initialize a bee with the flocker script attached
...
dynamic_cast<Flocker*>(entities["bee1"]->scripts[0])->Init(entities["bee1"], pEntity, &centroidForward, &centroidPosition, &entities); // Grab the flocker script and call its specialized initialization function
```

### Input

#### Mouse

The engine provides basic mouse input capabilities. The Mouse class is a singleton instance which can be retrieved by calling `Mouse::GetInstance()`. The class also provides a callback registration for mouse events such as MouseUp(), MouseDown(), MouseWheel() and MouseMove(). An example registration would look like

```C++
mouse->RegisterOnMouseMoveCallback([&](WPARAM param, int x, int y)
{
	//Do logic here...
});
```

#### Keyboard

The engine provides basic keyboard input capabilities. The Keyboard class is a singleton instance which can be retrieved by calling `Keyboard::GetInstance()`. It also exposes functions to check if a key is pressed or not and also allows action binding with multiple keys. A sample action binding would look like

```C++
keyboard->AddAction("up", { Up,W }); //Where Up and W are enum values
```
Hence, the it can be checked if an action is pressed by calling `keyboard->IsActionPressed("up")` which will return true if the keys *W* or the Up arrow are pressed. Calling `keyboard->AddAction()` again with the same action name will replace the existing keys with the given keys. 

*Note: Combo keys are not supported yet.* 

### Resource Manager

The resource manager is initialized by the Core Game class. The resource manager loads all needed resources up front. All resources such as Meshes, Materials, Shaders, Textures, Samplers etc are managed by the resource manager class. All resources are stored in key-value pairs using STL maps. Hence, retrieving a resource becomes as trivial as `resource->GetMesh("cube")`. 

Currently, the resources are not loaded from an external file. It will be implemented in the next iteration. 

### Terrain

Derived from entity class, represents a terrain in-game. Loads a heightmap from BMP file and loads the height values from the file. A terrain object can be treated as any other entity. Hence, A terrain object can be added to the Game's entity lists by calling `AddEntity(terrainObject)`. Unfortunately, due to known issues with the physics middleware, heightmap collisions are wildly inaccurate on anything but a flat surface. In a future update, we will likely program our own terrain physics.

### DebugDraw 

[Check out the wiki page for Debug Draw.](https://github.com/nitvic793/rotvic-engine/wiki/Debug-Draw)

#### In-Game Console

[Check out the wiki page for console.](https://github.com/nitvic793/rotvic-engine/wiki/Console)

