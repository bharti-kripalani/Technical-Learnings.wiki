# Java Heap Space:
1. It is a part of memory allocated to JVM by OS.
1. Its divided into 3 regions/generations: 
> 1. New Generation
> 1. Old/Tenured 
> 1. Perm Space: Collected during full GC 
1. You can increase or change the size of heap space by using the JVM command line option. 
1. To programmatically query the heap size you can use: JConsole, Runtime.maxMemory(), Runtime.totalMemory(), Runtime.freeMemory()
1. Jmap is used to take Heap dump
1. Jhat to analyze the Heap dump
1. GC is responsible for reclaiming memory from dead object and returning to Java Heap Space
1. If you get java.lang.OutOfMemoryError then increase heap size. If you get it often then there could be a memory leak
1. Use Profiler & Heap dump Analyzer tool to understand Java Heap space and memory allocated to each object. 


# Java Threads:
1. To ensure that threads execute one after another we should use the join method. 
1. Lock interface in Java has 2 separate locks for reading and writing. 
1. Wait method releases the lock or monitor, Sleep method doesn’t release it while waiting. 
1. Use start() method then run() creates a new Thread and execute code declared in run(). But not calling start() method means a new Thread is not created. 
1. Some common problems with multithreading are: memory interference, race conditions, deadlock, livelock and starvation. 
1. Synchronized keyword in Java is used to provide mutual exclusive access to a shared resource with multiple threads in Java. 

# Synchronized keyword: 
1. Synchronized keywords can be used on method or block. 
1. Lock is acquired upon entering the thread/block and released while leaving it. 
1. Object level lock is acquired upon entering an instance synchronized method, class level lock is acquired upon entering static method
1. If the instance on which lock is acquired is null then NullPointerException is thrown. 
1. This keyword doesn’t allow concurrent read and it doesn’t allow to access shared objects across different JVMs.
1. It incurs performance costs as it's slow. So use it when it is really needed and not liberally.
1. Synchronized block is better than method as only a certain block is locked and not all. 

# Volatile keyword:
1. Volatile keyword can only be applied to variable but not class & method
1. Value is volatile variable is read from main memory and not from Thread’s local cache
1. Reads and writes to variables are atomic
1. There won’t be any lock to the block/method that holds the volatile variable.
1. Volatile variable can be null.

