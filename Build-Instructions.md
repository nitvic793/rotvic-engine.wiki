Solution is already pre-built, these instructions are for a clean solution

**Restore Nuget packages**

* Right click on the solution and select "Restore Nuget packages" to ensure DirectXTK is installed. 

**FBX SDK**

* Additional Include Directories - $(SolutionDir)\FBXSDK\include\
* Preprocessor Definitions - FBXSDK_SHARED
* Additional Library Directories - $(SolutionDir)\FBXSDK\lib\
* Additional Dependencies - libfbxsdk.lib
* DLL - libfbxsdk.dll (Available in FBXSDK folder)

**ReactPhysics3D**
* Additional Dependencies - reactphysics3d.lib
* Additional Library Directories - $(SolutionDir)\Physics\
* Include Directories - $(SolutionDir)\Physics\src
* Library Directories - $(SolutionDir)\Physics

Set these properties for _Engine , Game, Game.Core_ projects