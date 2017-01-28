##Mutex and semaphore

One difference between a mutex and a semaphore is that , mutex allows only one thread to access the Critical section whereas a semaphore with the exception of a binary semaphore allows multiple access to shared resources. That being said, it arises the next natural question, what is the difference between a binary semaphore and a mutex? The subtle thing people dont usually know about a mutex is that, mutex has a "ownership" property. That is, only the thread that locks a mutex can unlock it whereas for a semaphore, it is possible for a thread A to acquire the semaphore and some other thread B to release the semaphore.

From <https://www.quora.com/What-is-the-difference-between-a-mutex-and-a-semaphore> 

The practically important difference between semaphore and mutex is that a mutex will always have a known owner

From <https://www.quora.com/What-is-the-difference-between-a-mutex-and-a-semaphore> 

When sleeping on a semaphore, we can't know which thread we are blocking on. This makes using semaphores difficult to debug and   more prone to priority inversion problems
For more details 
check this out  " Real-World Concurrency ", the section "Don’t use a semaphore where a mutex would suffice." will give some insights

From <https://www.quora.com/What-is-the-difference-between-a-mutex-and-a-semaphore> 


The main difference between a Mutex and a Semaphore is the ownership. Mutex provide the ownership to the thread. It means that a thread which has locked mutex will allowed to release it. No other thread can release it. On the other hand the Semaphore has no such ownership concept. It can be other process or thread just by incrementing the count. One more prominent difference is that CPU scheduler doesn't play any role in the implementation of the Mutex where as the CPU scheduler plays a role in the implementation of the Sempahore as it can be released by any other process/thread so CPU scheduler needs to act upon after the counter has increased.
For detailed fantastic a

From <https://www.quora.com/What-is-the-difference-between-a-mutex-and-a-semaphore> 


Your answer is true, assuming that they were talking about semaphores in general. But in questions like these, most people mean Binary Semaphores.

Both binary semaphores and mutexes seem alike, as both allows only one thread to access a resource at a time. So both acts a lock-and-key mechanism. Once a thread accesses a resource, its locked. The difference between binary semaphores and mutexes lies in the fact who has the key to open the lock

In mutexes, only the thread that took the lock has the key. Only that thread alone can release the lock. So it has an ownership property. Binary semaphores doesn't have an ownership property, as any thread can take the key to open the lock.

From <https://www.quora.com/What-is-the-difference-between-a-mutex-and-a-semaphore> 

1.8k Views
Mutex can only be released by thread which had acquired it. A semaphore can be signalled  from any other thread (or process).
This means that semaphores are way more suitable for some synchronization problems like producer-consumer etc.
Note that in Windows, binary semaphores behave much like an event objects rather than mutexes.

A toilet-Example provides an easy to grasp analogy.

Mutex:
Is a key to a toilet. One person can have the key - occupy the toilet - at the time. When finished, the person gives (frees) the key to the next person in the queue.
Officially: "Mutexes are typically used to serialise access to a section of re-entrant code that cannot be executed concurrently by more than one thread. A mutex object only allows one thread into a controlled section, forcing other threads which attempt to gain access to that section to wait until the first thread has exited from that section." Ref: Symbian Developer Library
(A mutex is really a semaphore with value 1.)
Semaphore:
Is the number of free identical toilet keys. Example, say we have four toilets with identical locks and keys. The semaphore count - the count of keys - is set to 4 at beginning (all four toilets are free), then the count value is decremented as people are coming in. If all toilets are full, ie. there are no free keys left, the semaphore count is 0. Now, when eq. one person leaves the toilet, semaphore is increased to 1 (one free key), and given to the next person in the queue.
Officially: "A semaphore restricts the number of simultaneous users of a shared resource up to a maximum number. Threads can request access to the resource (decrementing the semaphore), and can signal that they have finished using the resource (incrementing the semaphore)." 
Reference: Symbian Developer Library

From <https://www.quora.com/What-is-the-difference-between-a-mutex-and-a-semaphore> 


