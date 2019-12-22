# What is thread?
Execute code with parallel way. JVM keep track each thread by giving each thread its own method-call stack. When multiple thread execute byte-code instruction sequences in the same program, that action is known as multithreading. 

Java accomplishes multithreading through java.lang.Thread class. Each Thread object describes a single thread of execution. The execution occurs in Thread's run() method. There is no executable code in default run() method, thus developer must implement execution logic by extending thread class or implementing runnable interface.

(Implementing runnable is recommanded. https://www.geeksforgeeks.org/implement-runnable-vs-extend-thread-in-java/)
check sample code : ReviewWiki/src/main/java/Thread/threadTestRunner.extendVsimpelments()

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

