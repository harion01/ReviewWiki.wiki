While thread is working, the operation of JVM is as follows :

> Preparing all of the state for a Java thread such as thread-local storage, allocation buffers, synchronization objects, stacks and the program counter, the native thread is created. (start() method phase )
> Invokes the run() method in the Java thread
> When the run() method returns, uncaught exceptions are handled.
> The thread terminates all resources for both the native and Java thread are released.


JVM system threads
There are several system threads run in addition to the main thread, which is created as part of invoking "public static void main(String args[])". These threads are created by the main thread.

 VM thread : This thread waits for operations to appear that require the JVM to reach a safe-point. 
			The type of operations performed by this thread are "stop-the-world" garbage collections, 
			thread stack dumps, thread suspension and biased locking revocation.
			
 Periodic task thread : This thread is responsible for timer events (i.e. interrupts) that are used to schedule execution of periodic operations
 GC threads : These threads support the different types of garbage collection activities that occur in the JVM
 Compiler threads : These threads compile byte code to native code at runtime
 Signal dispatcher thread : This thread receives signals sent to the JVM process and handle them inside the JVM by calling the appropriate JVM methods.


Per Thread 
Each thread of execution has the following components:

 Program Counter (PC) : The JVM uses the PC to keep track of where it is executing instructions, the PC will in fact be pointing at a memory address in the Method Area.
 Stack : Each thread has its own stack that holds a frame for each method executing on that thread.
 Native Stack : JVM typically create a per thread native method stack. 
                - A native method can typically (depending on the JVM implementation) call back into the JVM and invoke a Java method. 
				Such a native to Java invocation will occur on the stack (normal Java stack); the thread will leave the native stack and create a new frame on the stack (normal Java stack).
 Stack Restrictions : If a thread requires a larger stack than allowed a StackOverflowError is thrown. If a thread requires a new frame and there isn’t enough memory to allocate it then an OutOfMemoryError is thrown.
 Frame : A new frame is created and added (pushed) to the top of stack for every method invocation. The frame is removed (popped) when the method returns normally or if an uncaught exception is thrown during the method invocation. 
         - Each frame contains: 
			Local variable array > The array of local variables contains all the variables used during the execution of the method, 
			Return value 
			Operand stack > The operand stack is used during the execution of byte code instructions in a similar way that general-purpose registers are used in a native CPU. 
			Dynamic linking > Reference to runtime constant pool for class of the current method 


Shared Between Threads


 Heap : The Heap is used to allocate class instances and arrays at runtime. 
        Arrays and objects can never be stored on the stack because a frame is not designed to change in size after it has been created. 
		The frame only stores references that point to objects or arrays on the heap. 
		Unlike primitive variables and references in the local variable array (in each frame) objects are always stored on the heap so they are not removed when a method ends. 
		Instead objects are only removed by the garbage collector.

		Young Generation
		Old Generation (also called Tenured Generation)
		Permanent Generation (change to meta space since java 8)
		
			Memory management : 
			
			1) New objects and arrays are created into the young generation
			2) Minor garbage collection will operate in the young generation. Objects, that are still alive, will be moved from the eden space to the survivor space.
			3) Major garbage collection, which typically causes the application threads to pause, will move objects between generations. Objects, that are still alive, will be moved from the young generation to the old (tenured) generation.
			4) The permanent generation is collected every time the old generation is collected. They are both collected when either becomes full.


  Non-Heap memory  : Objects that are logically considered as part of the JVM mechanics are not created on the Heap.
			
			Permanent Generation : containt the method area , interned strings 
			Code Cache : used for compilation and storage of methods that have been compiled to native code by the JIT compiler


			Just In Time (JIT) Compilation : To improve performance the Oracle Hotspot VM looks for “hot” areas of byte code that are executed regularly and compiles these to native code.
                                   The native code is then stored in the code cache in non-heap memory. 


  Method area :  The method area stores per-class information such as:
			Classloader Reference
			Run Time Constant Pool  :  Numeric constants, Field reference, Method References, Attributes
			Field data : Per field - name, type, modifier, attributes
			Method data : Per method - Name, return type, Parameter type, Modifier, Attributes
			Method code : Bytecode, Operand stack size, Local variable size, Local variable table, Exception table
		
			All threads share the same method area, so access to the method area data and the process of dynamic linking must be thread safe.  
			
			
  class files -> in the method area

  Class loader  :  load classes 
  


 




