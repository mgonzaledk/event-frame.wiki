# Semaphore

> In computer science, a semaphore is a variable or abstract data type used to control access to a common resource by multiple processes in a concurrent system such as a multitasking operating system. A semaphore is simply a variable. This variable is used to solve critical section problems and to achieve process synchronization in the multi processing environment. A trivial semaphore is a plain variable that is changed (for example, incremented or decremented, or toggled) depending on programmer-defined conditions.
>
> -- <cite>[Semaphore (programming). (2018, December 7). In Wikipedia, The Free Encyclopedia. Retrieved 21:20, December 11, 2018][1]</cite>

[1]:https://en.wikipedia.org/wiki/Semaphore_(programming)

## Methods
A semaphore uses basically two methods for blocking mechanic:

* Wait: decrement semaphore value, blocking it or wait until it's available.
* Signal: increment semaphore value, release it.

## Example
Create binary semaphore:
```
// N is initial value of semaphore.
Semaphore semaphore();
```

Critical section:
```
semaphore->Wait();
/* CRITICAL SECTION. */
semaphore->Signal();
```
