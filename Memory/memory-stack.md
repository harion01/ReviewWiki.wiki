코드 작성 후 컴파일 및 프로세스를 실행하면 데이터들이 메모리에 저장된다.

이때 코드의 성격에 따라 저장되는 위치는 다음 그림과 같다.

[[/Memory/Memory-Layout-300x255.gif|frame|alt=Memory space]]


**1. Text segment (Code segment)**



텍스트 영역은 실제 프로그램 수행에 사용되는 기계어 및 전역 상수가 위치한다. 즉 1, 2 같은 상수 및 const 타입으로 상수화 된 변수들이 위치한다. 대부분 데이터가 read-only로 설정되어 변경을 방지한다.


**2. Initialized Data segment (Data segment)**


Initialized Data segment는 초기화 된 전역변수 혹은 static과 같은 정적 변수들이 위치한다.
이 영역은 필요에 따라 데이터가 read-only 혹은 read-write 로 설정된다.

ex) main 함수 외에 있는 int test=1 및 static int j=10 


**3. Uninitialized Data segment (Block Started by symbol)**

bss라고도 불리는 이 영역은 커널에 의해 자동으로 초기화 된 변수 혹은 초기화 되지 않은 변수가 저장된다. 

ex) 초기화되지 않은 전역변수 int test; 초기화되지 않은 static int j; 


**4. Stack**

stack 영역은 automatic variable 및 call stack(execution stack)정보가 저장된다. 

automatic variable의 경우, 매번 함수가 호출 될 때 마다 caller의 machine register같은 정보와 호출된 함수가 return될 위치등의 정보등이 stack 영역에 저장된다. 새로 호출되는 함수는 프로세스에 할당된 stack영역의 일부를 사용하며 이러한 데이터 저장방식을 통해 C는 재귀함수 호출등의 작업을 수행한다.

execution stack은 프로세스의 동작에 필요한 서브루틴의 호출 등에 필요한 메모리 정보를 포함한다. 


**5. Heap**

heap영역은 주로 동적 메모리 할당 시 사용되는 영역이다. malloc, free등 메모리 제어 함수를 통해 관리 할 수 있다.



출처 : 
http://www.geeksforgeeks.org/memory-layout-of-c-program/

https://en.wikipedia.org/wiki/Call_stack

