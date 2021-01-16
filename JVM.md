# JVM
JVM에 관한 article들을 번역 및 취합한 글입니다.
(출처 : https://www.geeksforgeeks.org/jvm-works-jvm-architecture/ )


JVM은 자바 어플리케이션을 실행하기 위해 런타임 엔진으로 작동한다. JVM은 main 메소드를 수행해서 Java 코드를 수행한다. JVM은 JRE의 일부이다.

<img src = "https://user-images.githubusercontent.com/9984967/104798179-a61f0c00-5807-11eb-9b75-39cd34b41e2d.jpg" width="500px" height="250px">

## Class Loader Subsystem

클래스 로더는 3가지 주요 기능을 제공한다.

> Loading 
클래스 로더는 .class파일을 읽은 후, 바이너리 데이터를 만들어서 메소드 영역에 저장한다. JVM은 각각의 .class파일에 대한 다음 정보를 메소드 영역에 저장한다.

- load된 class와 부모 class의 이름
- .class파일과 연관된 Class, Interface, Enum 정보
- Modifier, Variabble, Method 등등

.class파일이 로딩 된 이후, JVM은 Class의 object를 생성해서 heap 메모리에 저장한다. object는 java.lang package에 사전 선언 되어있다. 이 Class object를 통해 개발자가 class이름, 부모 class이름 method등의 정보를 얻을 수 있다. 해당 정보는 Object의  getClass() 메소드를 이용하면 얻을 수 있다.

> Linking
- Verification : .class파일의 작성 정합성과 컴파일러 정합성을 검증한다. 검증 실패 시 java.lang.VerifyError에 정의된 run-time exception이 발생한다.
- Preparation : JVM이 class와 변수들을 메모리에 할당하고 초기값으로 설정한다.
- Resolution : method area에 저장된 정보를 검색하여 direct reference를 symbolic reference로 변경한다. (각 class간의 참조 정보 설정)

> Initialization 
이 단계에서, 모든 static 변수들에 code 및 static block에 정의된 값들이 할당된다. 이 과정은 class의 위에서부터 아래 순서로 수행되며 class상속 관계의 부모부터 자식 순서로 수행된다. 일반적으로, 3개의 class loader가 존재한다.

- Bootstrap class loader : 모든 JVM 반드시 bootstrap class loader를 구현해서 신뢰성있는 class들의 loading을 제공해야 한다. 이를 통해 JAVA_HOME/jre/lib 디렉토리 내의 core java api를 제공한다. 이 경로는 보통 bootstrap path라 불리며 C,C++등의 native language로 구현되어있다.
- Extension class loader : bootstrap class loader의 자식이다. extensions 디렉토리에 있는 확장 class들을 load한다. java로 구현되어있다.
- System/Application class loader : extension class loader의 자식이다. application class path에 존재하는 class들을 load한다. java.class.path에 매핑된 환경 변수를 사용한다. (java 실행 시 옵션으로 넘겨 줄 수 있음)

Note : JVM은 class load과정에서 Delegation-Hierarchy 정책을 따른다. system class loader에 load class 요청이 있을 때, 상위의 extension, bootstrap으로 올라가서 요청받은 class를 찾는다. bootstrap의 경로에서 요청 class를 찾지 못하면 extension의 경로에서 해당 class를 검색하고, 마지막으로 system class loader의 경로에서 요청 class를 찾는다. 이렇게 해당 class 탐색 과정에서 class를 발견하면 각 영역의 class loader가 처리를 하고, 못 찾을 경우 java.lang.ClassNotFoundException이 발생한다.

<img src = "https://user-images.githubusercontent.com/9984967/104806424-c4423780-581a-11eb-8d08-44dda67a0203.jpg" width="500px" height="250px">

## JVM Memory
JVM은 할당된 memory를 영역별로 나누어 사용한다.

Method area : 모든 class 레벨의 정보를 저장한다. class 이름, 상위 class 이름, 메소드와 변수 및 static 변수등도 저장된다. JVM에 method area는 하나뿐이며 해당 영역의 정보를 공유해서 사용한다.

Heap area : 모든 object을 heap 영역에 저장한다. JVM에 heap area는 하나뿐이며 해당 영역의 정보를 공유해서 사용한다.

Stack area : JVM은 모든 Thread에 각각의 run-time stack을 할당해준다. stack의 모든 block은 activation record/ stack frame으로 불리며 method의 호출 정보를 저장한다. stack frame에는 method와 method내 지역 변수정보가 저장된다. thread가 종료되면, run-time stack 또한 JVM에 의해 제거된다. 이 영역은 리소스를 공유하지 않는다.

PC registers : 현재 스레드의 실행 메모리 주소 정보가 저장된다. 각 thread는 독립된 PC register를 가진다.

Native method stacks : 모든 thread에는 native method정보가 포함된 독립적인 native stack 영역이 할당된다.

<img src = "https://user-images.githubusercontent.com/9984967/104806865-dffb0d00-581d-11eb-915f-fa5a8f997551.jpg" width="500px" height="250px">

## Execution Engine
Execution engine은 .class 바이트 코드를 실행한다. 한줄씩 바이트 코드를 읽고, 각 메모리 영역의 정보를 이용하여 실행한다. 

- Interpreter : 바이트코드를 한줄씩 읽고 수행한다. 한 메소드가 여러번 호출되면, 매번 읽는 과정이 반복된다.

- Just-In-Time compiler (JIT) : interpreter의 효율성을 향상시킨다. 모든 바이트코드를 읽어서 네이티브 코드로 변환 해주며, 이를 이용해서 메소드가 반복 호출 될 때, JIT이 native code를 제공해줘서 interpre가 byte코드를 읽는 과정을 재 수행하지 않도록 한다. 

- Garbage Collector : 참조되지 않은 object를 제거한다. 

## Java Native Interface (JNI)
Java에서 C,C++같은 native method를 사용하기 위한 인터페이스이다. JVM에서 C/C++ 라이브러리를 호출 가능하게 한다.

