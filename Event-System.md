# Introduction

The engine comes with an event system which can be used throughout the game or in any other system when required. The event system is tightly coupled with main game loop so as to allow predictable event processing in case multiple threads are emitting events. 

## Instantiation

The event system is instantiated when the CoreGame class is initialized. Once initialized, the event system singleton instance can be accessed by calling `EventSystem::GetInstance()`. The system implementation does not depend on any other engine system and only uses STL internally, this should enable the usage of the event system in other systems easily. 

## Registering an event 

Any event can be registered with the event system by calling the function `void EventSystem::RegisterEventCallback(std::string eventType, void* instance, std::function<void(void*)> callback)` where `eventType` is the name of the event, `instance` is the reference instance from which the event registration is made. The `instance` value is used to map the `callback` internally so that when an event is emitted, the instance can be referred to invoke the callback function. 

For example,
```C++
eventSystem->RegisterEventCallback("OnInitFinish", instancePtr, [&](void*) 
{
	isInit = true;
});
```
The above code will register an event called "OnInitFinish" which can be emitted anytime from any other system if so required. 

### Considerations

All of the events are processed in the main thread although any other thread can queue up an event. Since the main thread also handles the other processing, to keep the impact of an event from stalling the engine, it would be optimal to not run complex logic in event callbacks.

## Emitting an event

To emit an event, the event name and the instance reference is required. There are two emit functions available - `void EventSystem::EmitEventImmediate(std::string eventType, void* args, void* instance)` and `void EventSystem::EmitEventQueued(std::string eventType, EventUpdateType update, void* args, void* instance)`. 

### Immediate event emit

The `EmitEventImmediate` function will invoke the registered event callback immediately with given arguments. This will not queue the event or wait for any other process to finish. 

### Queued event emit

The function `EmitEventQueued` will queue the event emission until the next frame or next cycle depending on the event update type parameter provided. The `EventUpdateType` refers to the time the update will update - `GENERIC` type will process the events before the next frame's update logic, `PHYSICS` will only update the event when the next physics step is performed. 

For example, 
```C++
eventSystem->EmitEventQueued("OnInitFinish", GENERIC, nullptr, instance); //Will queue the event for next frame
```
```C++
events->EmitEventImmediate("OnInitFinish", nullptr, instance); //Will invoke the event callback immediately.
```