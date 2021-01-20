# Java Fundamentals
- Summary wiki of geek for geeks
reference : https://www.geeksforgeeks.org/java/

> Java is Object Oriented
> Java codes are first compiled into byte code. Then the byte code is run on Java Virtual Machine(JVM) 
> When compared with C++, Java code are generally more maintainable because Java does not allow many bad/inefficient programming if used incorrectly.
  ex) There is no pointer in Java (free from bad memory address access)
      Non-primitives are always references in Java (Cannot pass large objects to methods) 

###  Java Virtual Machine
Java runs on the top of Java Virtual Machine(JVM). 


### JVM class loader
JVM Classloader
.java -> comepile -> .class  (or ,jar with zipping ) 

### Class and Object
Java determine every thing as "object" 
Object is made by class.
Class can have state and method.
Object made by class have same state and method of class.

### Variable
local - variable inside of {} -> only available in {}
parameter - parameter of method -> based on type of parameter.
instance - outside of method, inside of class -> available in object
class - outside of method, inside of class. use static keyword -> defined when class called. end at Java end.

### Operator
skip

### Condition and loop
skip

### Array
skip

###참조 자료형
참조 자료형  - 기본 자료형을 제외한 나머지
기본 자료형 - new를 사용하지 않고 생성하는 자료형들

생성자 : 자바 clas와 동일한 이름을 가지고, return type이 없는 메소드. new를 이용하여 class 생성 시 실행된다.
method overloading : 동일한 이름을 가진 method를, 넘겨 받는 인자값이 다를경우 각각 다르게 구현 할 수 있다. 
					메소드 호출 시, 넘겨주는 인자값에 따라 구현한 method의 호출이 달라진다.
					
method return type : 각 method의 작업이 종료 된 이후 값을 호출한 영역으로 돌려 줌.					

static method : 객체를 생성하지 않아도 메소드를 사용 할 수 있다.
				class 변수만 사용 할 수 있다. (static이 붙은 변수)
				instance 변수는 사용 할 수 없다.
				** class변수는 해당 class로 생성하는 모든 객체에서 하나의 값을 참조하게 된다.
				