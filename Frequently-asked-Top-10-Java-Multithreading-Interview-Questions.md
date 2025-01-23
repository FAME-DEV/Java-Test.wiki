1. What is multithreading in Java?
Answer: Multithreading allows multiple threads to run concurrently within a program, improving performance by utilizing CPU resources efficiently.

2. How is a thread created in Java?
Answer:
 • By extending the Thread class and overriding the run() method.
 • By implementing the Runnable interface and passing it to a Thread object.

3. What is the difference between Runnable and Callable?
Answer:
 • Runnable does not return a result and cannot throw checked exceptions.
 • Callable returns a result via Future and can throw checked exceptions.

4. What is the Executor Framework?
Answer: The Executor Framework provides a higher-level API for managing threads, replacing manual thread creation. It includes classes like ExecutorService, ScheduledExecutorService, and thread pools.

5. How does ExecutorService improve thread management?
Answer:
 • It manages a pool of threads to reuse them efficiently.
 • Provides methods like submit(), invokeAll(), and shutdown() for better control over task execution.

6. What are the different thread pools provided by Executors?
Answer:
 • newFixedThreadPool(int n): Fixed number of threads.
 • newCachedThreadPool(): Dynamically reusable threads.
 • newSingleThreadExecutor(): Single thread execution.
 • newScheduledThreadPool(int n): Scheduled task execution.

7. What is a deadlock, and how can it be avoided?
Answer: A deadlock occurs when two or more threads are blocked forever, waiting for each other.
Avoidance:
 • Use a consistent locking order.
 • Avoid nested locks.
 • Use tryLock() from ReentrantLock.

8. What is thread-safe, and how can you achieve it?
Answer: A thread-safe class ensures consistent behavior when accessed by multiple threads.
Techniques:
 • Synchronization (synchronized keyword).
 • Using concurrent utilities (ConcurrentHashMap, CopyOnWriteArrayList).
 • Atomic classes (AtomicInteger, AtomicReference).

9. What is the difference between synchronized and Lock?
Answer:
 • synchronized is simpler and automatically releases the lock.
 • Lock (from java.util.concurrent.locks) provides more flexibility, like tryLock() and interruptible locks.

10. How does Future work in Java?
Answer:
 • Future represents the result of an asynchronous computation.
 • It provides methods like get(), isDone(), and cancel() to manage the result.