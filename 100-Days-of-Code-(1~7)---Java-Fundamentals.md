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
참조 자료형 : 기본 자료형을 제외한 나머지
기본 자료형 : new를 사용하지 않고 생성하는 자료형들
생성자 : 자바 clas와 동일한 이름을 가지고, return type이 없는 메소드. new를 이용하여 class 생성 시 실행된다.

method overloading 
> 동일한 이름을 가진 method를, 넘겨 받는 인자값이 다를경우 각각 다르게 구현 할 수 있다. 
> 메소드 호출 시, 넘겨주는 인자값에 따라 구현한 method의 호출이 달라진다.
					
method return type 
> 각 method의 작업이 종료 된 이후 값을 호출한 영역으로 돌려 줌.					

static method  
> 객체를 생성하지 않아도 메소드를 사용 할 수 있다.
> class 변수만 사용 할 수 있다. (static이 붙은 변수)
> instance 변수는 사용 할 수 없다.
> ** class변수는 해당 class로 생성하는 모든 객체에서 하나의 값을 참조하게 된다.
				
pass by value
> 기본 자료형을 인자로 넘겨줄 떄 사용. 값을 복사하여 전달 함.
> 값의 정보를 바꾸려 해도 원본 값이 변하지 않음.

pass by reference 
> 참조 자료형을 인자로 넘겨줄 떄 사용. 값을 참조하는 객체를 전달 함.
> 참조 객체의 정보를 바꿀 경우 메소드 종료 이후에도 참조된 객체의 정보가 변함.
> 참조하는 객체 자체를 변경 후 메소드에서 사용 할 셩우 기존에 참조했던 객체는 값이 변하지 않음.


# 패키지 및 접근 제어자.

- package 
> 자바 컴파일 시 컴파일러가 각 class의 위치를 인식 할 수 있도록 폴더를 구조화 하는 정리 방법

import 
> 다른 package에 존재하는 class를 사용하고 싶을 떄 선언한다.
> 동일한 static변수나 static 메소드가 존재 할 경우, 현재 class의 메소드나 메소드가 import된 class보다 먼저 사용된다.


# 접근 제어자
> 클래스, 메소드, 인스턴스 및 클래스 변수를 선언할 떄 사용됨.

public 
> 누구나 접근할 수 있도록 허용

protected
> 같은 패키지나 상속받은 경우에 허용

package-private
> 접근 제어자를 적어주지 않을 떄. 같은 패키지 내에서만 접근 가능

private 
> 해당 클래스 내에서만 접근 허용

# 상속

> extend 예약어를 class 선언 뒤에 적어서 사용 ex)class A extend B
> B는 A의 클래스dml public과 protedted로 선언된 모든 메소드와 변수를 사용 할 수 있다.

상속 클래스의 생성자

> 부모 클래스에 기본 생성자가 없을 경우 (인자값을 주는 생성자만 존재 할 경우) 자식 클래스에서 명시적으로 생성자를 호출하지 않으면
 기본 생성자를 찾을 수 없다는 컴파일 오류가 발생한다.
 
method overriding

> 특정 클래스를 상속받은 자식 클래스에서, 부모클래스가 선언한 메소드와 접근제어자, 리턴타입, 메소드이름, 매개 변수가 동일한 메소드(동일한 시그니처를 가진다)를 생성하면  자식 클래스 객체에서 사용하는 해당 메소드는 부모 클래스의 메소드가 아니라 자식 클래스의 메소드를 호출하게된다.
  
참조 자료형의 형 변환

> 자식 타입의 객체를 부모 타입으로 변환 할 때는 별도의 캐스팅이 필요 없다.
> 부모 타입의 객체를 자식 타입으로 형 변환 할 때에는 명시적으로 변환 해줘야 된다. 이때, 실제 할당된 객체는 캐스팅된 자식 객체여야 한다.
> instanceof 예약어를 이용해 객체의 타입이 일치하는지 확인 가능하다.

다형성 (Polymorphism)

> 형 변환을 하더라도, 실제 호출은 원본 객체의 메소드가 변수를 호출한다.

### Object class

> 모든 자바 클래스의 부모 클래스. 모든 클래스는 Object의 메소드를 사용 할 수 있다.

toString 

> 변수의 정보를 출력한다. DTO(Data Transfer Object)클래스는 Overriding 해서 구현하면 편함.

equal

> 객체의 정보를 비교한다. DTO에서 Overriding 하면 서로 내부 변수를 비교한다. (IDE 자동생성으로 구현 할 경우)

hashcode

> 객체 고유값을 나타낸다. equal 자동생성 시 IDE에서 추가로 자동 생성해준다 (Java 규약)


### Interface와 Abstract


> 설계 시 선언하면 개발 시 구현에만 집중 가능
> 개발자의 역량에 따라 다른 메소드 이름 생성 및 변수 선언하는 현상을 줄일 수 있다.

Interface

> 메소드의 선언만 존재함 내용은 interface를 implement한 class에서 구현
> Interface를 implement한 class는 반드시 interface에 선언한 모든 method를 구현해야 함 (안하면 컴파일 에러)
> 하위 class개발 가이드 용도로 사용됨
> Interface 로 생성한 참조 변수에 interface를 implement한 class들을 할당해서 사용 가능하다. 이경우 상속과 동일하게 실제 할당된 객체의 메소드를 사용하게된다.

abstract 

> abstract 클래스에는 abstract 메소드가 0개 이상 존재해야 한다.
> abstract로 선언된 method가 있다면, 해당 클래스는 반드시 abstract여야 한다.

final

> 클래스에 사용 : 접근제어자와 class 예약어 사이에 추가. 클래스가 상속 불가능해짐.
> 메소드에 사용 : 접근제어자와 반환 타입 사이에 추가. 메소드의 override가 불가능해짐.
> 변수에 사용 : 변수 타입 앞에 추가. 변수에 최조 할당한 값을 바꿀 수 없게 된다.
> 참조 변수에 사용 : 변수 타입 앞에 추가. 참조 객체의 주소값을 바꿀 수 없다. 참조 객체 내부의 변수등은 final 선언이 없는경우 보통과 동일하게 사용가능.

enum

> 열거형 클래스. 상수들을 순서대로 나열해놓는다.
> enum의 부모는 java.lang.enum으로 고정된다.

## 예외처리

### try - catch

> try 블록 내부에서 발생한 exception을 catch 블록에서 처리한다.
> finally 블록을 추가해서, exception의 발생 여부와 별개로 항상 해당 블록을 실행 할 수 있다.
> 여러개의 catch 블록을 선언해서, 특정한 exception이 발생 했을 때 조건에 맞는 catch 블록을 실행 할 수 있다.

error type 에러

> 프로그램 외부에서 발생한 예외. 프로세스에 영향을 줘서 프로그램에 영향을 준다.

runtime exception 

> 컴파일 시점에는 에러를 체크 할 수 없다. 

checked exception 

> error, runtime exception이 아닌 모든 예외

### Throwable

> 모든 예외클래스의 부모 클래스. 모든 exception, error는 Throwable의 메소드를 사용 할 수 있다.

getMessage()

> 예외 메세지를 String으로 리턴

toString()

> 예외 메세지 및 클래스 이름을 리턴

pritnStackTrace()

> console에 메소드들의 호출 관계(스택 트레이스)를 출력

throw

> 메소드 선언 시 throws 예약어를 선언하면, 해당 메소드는 선언된 예외 발생 시 자신을 호출한 메소드로 예외를 전달한다.

### Nested Class

> 자바 클래스 내부에 선언된 클래스.
> 소스의 가독성과 유지보수성을 향상시키는 용도

Static nested class

> 한곳에서만 사용되는 로직을 논리적으로 묶어서 처리하는 용도 
> 겉으로 볼떄는 유사하지만, 실제로는 구현이 다른 클래스들


Inner class , Anonymouse class
> 캡슐화를 이용해서 내부 구현을 감추는 용도
> Inner는 재사용가능. Anonymouse는 호출시에만 구현한 클래스가 생성됨

