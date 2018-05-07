# Worker threads

The engine comes with an implementation of the worker-thread model which can be leveraged to perform asynchronous tasks in-game if so required. 

## Initialization

The worker threads are purely implemented using STL and does not depend on any other engine system. The CoreGame instance has one instance of the worker thread always running with `workerCount = 1`. The number of workers can be set before starting the worker instance by setting the worker count in the start function itself - `asyncWorker.Start(2)` where 2 is the number of worker threads that will be spawned. 

## Queuing up a job

A job or task can be queued in the worker thread by calling the `void WorkerThread::EnqueueJob(Job job)` function where `Job` is a struct which encapsulates the job callback and the args to be passed to it. For example, 

```C++
auto taskFn = [&](void* args)
{
   //Do asynchronous task here. 
}

Job jobDesc; //Define the job 
jobDesc.job = taskFn;
jobDesc.args = (void*)args;

asyncWorker.EnqueueJob(jobDesc); //Enqueue the job to be performed in another thread asynchronously.
```

### Implementation suggestions

If you foresee a lot of asynchronous tasks, it might help to increase the worker count. Otherwise a worker count of 1 is more than enough for normal applications. 

# Asynchronous Resource Loading

The CoreGame instance now loads all the initial resources asynchronously before initializing the main game instance. This allows the game instance to show a loading screen or perform other tasks while the resources are being loaded from the file system. 

## Deferred contexts

When loading resources asynchronously, the resource manager uses D3D11 deferred contexts to store any GPU bound commands in a separate thread and once the resource loading is done, the command list is passed to the main thread where the main context executes it. 

Since the main context cannot be shared in multiple threads without proper synchronization, deferred contexts are used to ensure the main context is not corrupted all the while allowing multithreaded applications.

## Initialization order

The order of initialization has now changed because of asynchronous resource loading:
- CoreGame Initialization
- Bind game instance.
- Call `gameInstance->PreInitialize()` to run any pre-initialization logic. 
- Load resources asynchronously.
- Enter game loop; Calls 1gameInstance->Update()1. (Mind you, gameInstance->Initialize() hasn't been called. Hence, this won't cause an issue)
- On Resource loading finish, `gameInstance->Initialize()` is called to run any game initialization logic which are dependent on resources. 

The event "ResourceLoadComplete" is emitted by the resource manager, signalling the main thread to 

Hence, ensure any logic which requires any resources being loaded by the `ResourceManager` class is called in `Game::Initialize()` or equivalent. 

# Asynchronous resource loading during game runtime

The `ResourceManager` allows the loading of "obj" file meshes with "mtl" file material data to be loaded asynchronously right now. Resources can be loaded or unloaded at any time using the following two functions:

```C++
void ResourceManager::LoadMeshAsync(std::string meshName, std::string eventType, void* instance);
void ResourceManager::UnloadMeshAsync(std::string meshName, std::string eventType, void* instance)
```

## Usage

`LoadMeshAsync` can be used to load "obj" files with "mtl" file material data as mentioned above. The "mtl" file usually contains the material data which can also be loaded asynchronously. The textures should be stored in the folder `Assets\Textures` and the models should be stored in `Assets\Models` folder for now. 

The function also expects an `eventType` i.e. the name of the event to emit when the resources are loaded along with the `instance` with which to refer the event by. For example,

```C++
eventSystem->RegisterCallback("OnFinishLoad", this, [&](void* args){
    //This event will be invoked when the mesh is finished loading along with it's material data. 
    IsMeshLoaded = true; 
    //Perform other logic.
});
resourceManager->LoadMeshAsync("myMesh.obj", "OnFinishLoad", this); //Load myMesh.obj and call event OnFinishLoad with this instance when done loading.
```

Similarly, `UnloadMeshAsync` can be used to unload the mesh object. This method will not unload the resources if there are other entities referring to the same mesh. 

*Note: `UnloadMeshAsync` should not be used to unload a mesh which was not loaded using `LoadMeshAsync`.*

The code for unloading mesh is also similar to what it is to load a mesh. 

```C++
eventSystem->RegisterCallback("UnloadFinished", this, [&](void* args){
    //This event will be invoked when the mesh is finished unloading along with it's material data. 
    IsMeshLoaded = false; 
    //Perform other logic.
});
resourceManager->LoadMeshAsync("myMesh.obj", "UnloadFinished", this); //unLoad myMesh.obj and call event UnloadFinished with this instance when finished unloading. 
```

## Async Entities

`AsyncEntities` is a sample implementation which loads and unloads itself depending on it's distance from the "proximity target". The rendering system does not attempt to render a static entity if it's mesh or material is empty. This can be taken advantage of in more advanced implementations where large chunks of data can be loaded and only set as a mesh to the entity when required. 

A sample `AsyncEntity` can be seen in Game.cpp with the following instantiation:
```C++
auto asyncEntity = new AsyncEntity("palm_tree.obj", rp3d::Vector3(-20, -8.65f, 1), dynamicsWorld);
```


