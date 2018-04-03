# Build Instructions

If the NuGet Manager isn't installing DirectX, then follow these steps 
* Open the solution in Visual Studio. Select the "Project" tab in the taskbar, and from the dropdown menu select "Manage NuGet Packages"
* In the top right corner there is a "Restore" option. Click it. (It should say that the NuGet package "directxtk_desktop_2015" is already installed, but some files are missing on the top)

Note: There is one error that occurs occasionally "Access violation reading location 0x000001991540E000" at line 34 of Mesh.cpp. If you press restart or re-run the program a couple times, it should run. Its another issue with DirectX.

# Implementation

## Fbx Loader

This is in the separate demo for skeletal animation and not in the main engine.

Most of the work for skeletal animation is done in the "FBXLoader" class, as well as some matrix multiplication in the vertex shader (The formula below). The rest of them demo is based on the DirectX engine I made during the beginning of the class.

FBXLoader loads mesh data as well as animation data from fbx files. It also keeps a track of the bones, their heirarchy and data like their transform inverse at bind pose (which is used in the vertex shader to calculate the final position of a vertex during animation). It first initializes FBX SDK and it's numerous data structures. It then reads the file for mesh data (vertices, indices, normals, etc) which it passes on to the Mesh class. For skeletal animation (where there are complex joint hierarchies)vertices require "Bone Ids" and "Bone Weights" for calculating how much a bone will influence the vertex's final position.



VertexFinalPosition = BindPoseVertexPosition * JointGlobalBindPoseTransformInverse * JointGlobalTransformAtTimeT



It also computes the transform matrices of bones during the animation clip which is the last component required for animation calculation. This is done in the GetAnimatedMatrixExtra function (used instead of GetAnimatedMatrix which was an attempt at another way to read animation data) which is called in the game's draw function.  A lot of matix multiplication is carried out in this class as well as the vertex shader, where each transform matrix has data on the translation, rotation and scaling of am object. Using these matrices, it is easy to calculate a position of an object with respect to another one, in this case each of the influencing bones. A vertex can only have a maximum of 4 influencing joints (since BoneID is stored in the form of a float4 whose 4 components represent 4 joint ids, similarly for weights). This class selects 4 joints with highest bone weights. This is usually a pretty accurate approximation of the actual animation, in exchange for optimization.

It also has various helper functions to navigate through the array of joints based on their parent-child relationships. Data in fbx files are stored in the form of a tree of nodes. Each node has different types, like a mesh would be eMesh type and a joint would be eSkeleton type. the AnimEvaluator class in the fbx sdk is used to interpolate between keyframes in an animation clip
