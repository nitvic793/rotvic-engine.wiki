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