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

## Emitting an event

To emit an event, the event name and the instance reference is required. There are two emit functions available - `void EventSystem::EmitEventImmediate(std::string eventType, void* args, void* instance)` and `void EventSystem::EmitEventQueued(std::string eventType, EventUpdateType update, void* args, void* instance)`. 

### Immediate event emit

The `EmitEventImmediate` function will invoke the registered event callback immediately with given arguments. This will not queue the event or wait for any other process to finish. 