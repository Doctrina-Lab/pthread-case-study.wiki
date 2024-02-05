# Definitions and terminology

## Asynchronous

_Asynchronous_ means that things happens independently (concurrently) unless there's some enforced dependency.

## Concurrency

_Concurrency_ is used to refer to things that appear to happen at the same time, but which may occur serially.
Concurrency describes the behavior of threads or processes on a uniprocessor system. The definition of concurrent execution in POSIX
requires that "functions that suspend the execution of the calling thread shall not cause the execution of other threads to be indefinitely
suspended".

## Parallelism

Parallelism refers to things proceeding in the same direction independently (without intersection).

True parallelism can occur only on a multiprocessor system, but concurrency can occur on both uniprocessor and multiprocessor systems.

## Thread safety and reentrancy

"Thread-safe" means that the code can be called from multiple threads without destructive results. It does not require that the code run
_efficiently_ in multiple threads, only that it can operate _safely_ in multiple threads. Most existing functions can be made thread-safe
using tools provided by Pthreads - mutexes, condition variables, and thread-specific data. Functions that don't require persistent context
can be made thread-safe by serializing the entire function, for example, by locking a mutex on entry to the function, and unlocking the mutex 
before returning. Functions made thread-safe by serializing the entire function can be called in multiple threads - but only one thread can truly perform the function at a time.

More usefully, thread-safe functions can be broken down into smaller critical sections. That allows more that one thread to execute within
the function, although not within the same part. Even better, the code can be redesigned to protect critical data rather than critical code,
which may allow fully parallel execution of the code, when the threads don't need to use the same data at the same time.

The therm "reentrant" is sometimes used to mean "efficiently thread-safe". Reentrant code should avoid relying on static data and, ideally,
should avoid reliance on any form of synchronization between threads.

Often, a function can avoid internal synchronization by saving state in a "context structure" that is controlled by the caller.

## Concurrency control functions

Here are three essential facilities, or aspects, of any concurrent system:

1. _Execution context_
2. _Scheduling_ 
3. _Synchronization_

|                 |Execution context|Scheduling              |Synchronization                |
|-----------------|-----------------|------------------------|-------------------------------|
|Real traffic     |automobile       |traffic lights and signs|turn signals and break lights  |
|Pthreads         |thread           |policy, priority        |condition variables and mutexes|

## Benefits of threading

1. Exploitation of program parallelism on multiprocessor hardware.
2. More efficient exploitation on a program's natural concurrency, by allowing the program to perform computations while waiting for slow
I/O operations to complete
3. A modular programming model that clearly expresses relationships between independent "events" within the program

## Programming model

Even if you never write a threaded program, you may benefit from understanding the threaded programming model of independent functions with explicit dependencies. These are "mental models" that are more or less independent of the specific code sequences you write. Cleanly isolating functionally independent code may even make sequential programs easier to understand and maintain.

## Costs of threading

* computing overhead because of thread synchronization and scheduling overhead
* programming discipline
* harder to debug

## To thread or not to thread

The most obvious candidates for threaded coding are new applications that accomplish the following:
* Perform extensive computation that can be parallelized
* Perform substantial I/O which can be overlapped to improve throughput — many threads can wait for different I/O requests at the same time.

# POSIX thread concepts

## Architectural overview

With Pthreads you create an execution context (thread) by calling `pthread_create`.
Creating a thread also schedules the thread for execution, and it will begin by calling a "thread start function" that you specified.
Pthreads allows you to specify scheduling parameters either at the time you create the thread, or later on while the thread is running.
A thread normally terminates when it calls `pthread_exit`, or returns from the thread start function, although we will encounter a few other possibilities later.

The primary Pthreads synchronization model uses _mutexes_ for protection and _condition variables_ for communication.
You can also use other synchronization mechanisms such as semaphores, pipes, and message queues.
A mutex allows one thread to lock shared data while using it so that other threads cannot accidentally interfere.
A condition variable allows a thread to wait for shared data to reach some desired state (such as "queue not empty" or "resource available").
