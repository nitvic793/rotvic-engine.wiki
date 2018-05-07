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

## Steps to build

This project requires the Windows 10 SDK to be installed. 

- Open project in Visual Studio 2017
- Set project to build in x64 platform.
- Set "Game" as startup project.
- Build and run.

For more on the engine demo go to the [Demo Walkthrough](Demo-Walkthrough) page.

## Known issues

- The physics middleware (ReactPhysics3D) throws up a few warnings when building. Can be safely ignored. 
- There is a slight change the physics middleware might throw an assert exception. This is a known 3rd party issue.  