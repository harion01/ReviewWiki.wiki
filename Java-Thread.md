# What is thread?
Execute code with parallel way. JVM keep track each thread by giving each thread its own method-call stack. When multiple thread execute byte-code instruction sequences in the same program, that action is known as multi-threading. 

Java accomplishes multi-threading through java.lang.Thread class. Each Thread object describes a single thread of execution. The execution occurs in Thread's run() method. There is no executable code in default run() method, thus developer must implement execution logic by extending thread class or implementing runnable interface.

(Implementing runnable is recommanded. https://www.geeksforgeeks.org/implement-runnable-vs-extend-thread-in-java/)
check sample code : ReviewWiki/src/main/java/Thread/threadTestRunner.extendVsimpelments()

While thread is working, the operation of JVM is as follows :
* Preparing all of the state for a Java thread such as thread-local storage, allocation buffers, synchronization objects, stacks and the program counter, the native thread is created. (start() method phase )
* Invokes the run() method in the Java thread
* When the run() method returns, uncaught exceptions are handled.
* The thread terminates all resources for both the native and Java thread are released.

# Java system thread
There are several system threads run in addition to the main thread, which is created as part of invoking "public static void main(String args[])". These threads are created by the main thread.

* VM thread
 



# Thread constructors

Thread has multiple constructors.
### Thread()
create thread object with default name
### Thread(String name) 
create thread with specific name
### Thread(Runnable target)
Identify objects outside thread that provide run() methods.
### Thread(ThreadGroup group, Runnable target, String name)
You can handle multiple thread with threadgroup. 
### Thread(ThreadGroup group, Runnable target, String name, long stackSize)
You can also specify the size of method-call stack.

# Starting thread



# Canceling thread





### References
- JVM internal : http://blog.jamesdbloom.com/JVMInternals.html#jvm_system_threads
