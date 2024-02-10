# Creating and using threads

> Detaching a thread that is still running doesn't affect the thread in any way - it just informs the system that the thread's resources can be reclaimed when the thread eventually terminates.

Although "thread evaporation" is sometimes useful, most of the time your process will outlive the individual threads you create. To be sure that resources used by terminated threads are available to the process, you should always detach each thread you create when you're finished with it. Threads that have terminated but are not detached may retain virtual memory, including their stacks, as well as other system resources. Detaching a thread tells the system that you no longer need that thread, and allows the system to reclaim the resources it has allocated to the thread.

If you need to know a thread's return value, or if you need to know when a thread has completed, call `pthread_join`. The `pthread_join` function will block the caller until the thread you specify has terminated, and then, optionally, store the terminated thread's return value. Calling `thread_join` detaches the specified thread automatically.

When the call to `pthread_join` returns, the joinee has been deatached and you can't join with it again. In the rare cases where more than one thread might need to know when some particular thread has terminated, the threads should wait on a condition variable instead of calling `pthread_join`. The terminating thread would store its return value (or any other information) in some known location, and broadcast the condition variable to wake all threads that might be interested.

# The life of a thread

|Basic State |Meaning|
|------------|-------|
|Ready       |The thread is able to run, but is waiting for a processor. It may have just started, or just been unblocked, or preempted by another thread|
|Running     |The thread is currently running; on a multiprocessor there may be more than one running thread in the process|
|Blocked     |The thread is not able to run because it is waiting for something; for example, it may be waiting for a condition variable, or waiting  to lock a mutex, or waiting for an I/O operation to complete|
|Terminated  |The thread has terminated by returning from its start function, calling `pthread_exit`, or having been canceled and completing all cleanup handlers. It was not detached, and has not yet been joined. Once it is detached or joined, it will be recycled|

There are also might be "substates" or additional states:
* "terminated" might be divided into "exited" and "canceled"
* "blocked" might be broken up into "blocked on conditional variable", "blocked on mutex", "blocked on read"

![](https://github.com/VMironiuk/learning-pthreads/blob/e8e70ab9eae771cdd3ed0d5f66791b3cbfb4b77b/wiki-resources/Screenshot%202024-02-10%20at%2007.02.40.png)