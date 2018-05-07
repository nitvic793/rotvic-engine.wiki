Solution is already pre-built, these instructions are for a clean solution

**FBX SDK**

* Additional Include Directories - $(SolutionDir)\FBXSDK\include\
* Preprocessor Definitions - FBXSDK_SHARED
* Additional Library Directories - $(SolutionDir)\FBXSDK\lib\
* Additional Dependencies - libfbxsdk.lib
* DLL - libfbxsdk.dll (Available in FBXSDK folder)

Set these properties for _Engine , Game, Game.Core_ projects