# Implementation

## Fbx Loader

Implemented in **FBXLoader.cpp**

Overview of data stored - 
* **Joint** - a unit that represents a bone, storing data like a transform, inverse transform, parent index, etc.
* **Transform** - a 4x4 matrix holding data representing the translation, rotation & scale. There is quite a bit of matrix multiplication required for animation.
* **Skeleton** - a collection of Joints that represents the pose of the character in one frame 
* **Animation Time** - used to read transform data from the fbx file to determine which frame in the animation clip should be displayed and also loop once the animation is done.
* **FBX SDK objects** - used to read the fbx file.


Overview of what the functions in this class do - 
* **GetAnimatedMatrixExtra()** - updates the transforms of bones before each draw call to achieve animation. Also loops the animation when it ends and controls the speed of the animation.
* **LoadNodes()** - this is a recursive function that adds bones to the skeleton during initialization, since fbx files store data in tree format, with parent child relationships.
* **InitializeSdkObjects(),DestroySdkObjects(),LoadScene()**  - functions for initializing, reading and deleting objects like FBX Manager which is used to manage the data in an fbx file. 
* **FbxAMatrixToXMFloat4x4()** - this function is used to convert matrix data from the FBX column major format to DirectX row major format.
*  **GetMesh()** - retrieves the mesh vertex data such as position, normals, texture coordinates, bone IDs & weights,etc
* **FindJointIndex(),GetJointGlobalTransform()** - functions to retrieve the data of a single joint 

FBXLoader loads mesh data as well as animation data from fbx files. It also keeps a track of the bones, their heirarchy and data like their transform inverse at bind pose (which is used in the vertex shader to calculate the final position of a vertex during animation). It first initializes FBX SDK and it's numerous data structures. It then reads the file for mesh data (vertices, indices, normals, etc) which it passes on to the Mesh class. For skeletal animation (where there are complex joint hierarchies)vertices require "Bone Ids" and "Bone Weights" for calculating how much a bone will influence the vertex's final position.


**VertexFinalPosition = BindPoseVertexPosition * JointGlobalBindPoseTransformInverse * JointGlobalTransformAtTimeT**


It also computes the transform matrices of bones during the animation clip which is the last component required for animation calculation. This is done in the GetAnimatedMatrixExtra function which is called in the game's draw function.  A lot of matix multiplication is carried out in this class as well as the vertex shader (AnimationVS), where each transform matrix has data on the translation, rotation and scaling of am object. Using these matrices, it is easy to calculate a position of an object with respect to another one, in this case each of the influencing bones. A vertex can only have a maximum of 4 influencing joints (since BoneID is stored in the form of a float4 whose 4 components represent 4 joint ids, similarly for weights). This class selects 4 joints with highest bone weights. This is usually a pretty accurate approximation of the actual animation, in exchange for optimization.

It also has various helper functions to navigate through the array of joints based on their parent-child relationships. Data in fbx files are stored in the form of a tree of nodes. Each node has different types, like a mesh would be eMesh type and a joint would be eSkeleton type. the AnimEvaluator class in the fbx sdk is used to interpolate between keyframes in an animation clip



## Shaders 

Implemented in **AnimationVS.hlsl**, **AnimationPS.hlsl**

The vertex shader (AnimationVS) takes an array of matrices (named 'bones') which stores the transforms of all bones of the character's skeleton. This is essentially one frame in an animation clip. This array gets updated before every draw call. It performs the animation calculation which as mentioned earlier, is


**VertexFinalPosition = BindPoseVertexPosition * JointGlobalBindPoseTransformInverse * JointGlobalTransformAtTimeT**


The shader uses a combination of vertex data Bone ID and Weights to calculate the final position after being influenced by all bones. Bone ID is used to identify which bone in the skeleton is used. Weight is used to determine how strongly a bone influences a vertex. Data like normals & tangents should also be adjusted so that the lighting and texture of the model moves with the deformation of the mesh.


## Animation Blending

Animation blending is interpolating between two or more animation clips to achieve a smooth transitions. In the demo, when the player state changes, for example when 'W' is pressed the character begins walking. The blending weight begins to increase to 1 or decrease to zero when a state transition occurs. This blending weight is passed to the vertex shader and determines the amount of interpolation between two animation clips.


## Asynchronous Animation

As seen in the demo, the bee enemies are animated asynchronously (posing at different times in the animation). This is done by offsetting the current time of the animation and recalculating the animation matrices.


## Weapons System

Implemented in **WeaponEntity.h**, **WeaponVS.hlsl**

Weapons (or any item like shields, pauldrons and others kinds of armor) can be attached to the bone of a **playerEntity**. A vector of weapons (mesh + material) is stored in **weaponEntity** which it uses to change weapons. This is an overview of what this class does - 

* **&playerEntity** - reference to player entity
* **boneIndex** - index of bone that the weapon is attached to (which is the hand bone in this demo) 
* **AttachToEntity(&playerEntity,boneIndex)** - 
* **AddWeapon()** - adds weapon to list
* **SwitchWeapon()** - iterates through list of weapons, one at a time


## Links

http://help.autodesk.com/view/FBX/2015/ENU/?guid=__files_GUID_F5981D3B_CD78_4733_8BFD_1302A870A4B0_htm
https://www.gamedev.net/articles/programming/graphics/how-to-work-with-fbx-sdk-r3582
http://www.codinglabs.net/article_world_view_projection_matrix.aspx


## Credits

Axe (player model) by Dota2

Weapon models by 3dregenerator at free3d.com

Shedinja (enemy model) by poke_master at free3d.com

