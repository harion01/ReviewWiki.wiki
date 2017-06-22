--------------------------------------------------
POSIX thread에 대한 정리입니다. 주 내용은 https://computing.llnl.gov/tutorials/pthreads/#Overview 내용을 정리한 것이며 그외 레퍼런스를 참조해서 작성했습니다.

pthread는 POSIX thread의 줄임말로 IEEE 표준을기반으로 병렬 처리 기법을 구현한 API이다. 거의 모든 Unix-like 시스템에 구현되어 있어 호환성이 좋은 장점이 있으며, posix의 최신 버전은 래퍼를 이용해 윈도우 환경을 지원한다.

**## 1. Thread overview**

Posix thread 이전에, 스레드에 대해 살펴본다.

스레드(thread)는 어떠한 프로그램 내에서, 특히 프로세스 내에서 실행되는 흐름의 단위를 말한다. 일반적으로 한 프로그램은 하나의 스레드를 가지고 있지만, 프로그램 환경에 따라 둘 이상의 스레드를 동시에 실행할 수 있다. 이러한 실행 방식을 멀티스레드(multithread)라고 한다.
https://ko.wikipedia.org/wiki/%EC%8A%A4%EB%A0%88%EB%93%9C

멀티 스레드 환경의 경우, 프로세스에 할당 된 메모리를 각각 스레드가 공유하거나, 독립된 메모리 영역을 가지게 되는데 이는 아래의 그림과 같다.

[[/Thread/unix_process.gif|float|frame|alt=UNIX PROCESS|width=400px]][[/Thread/thread_unix_process.gif|frame|alt=THREADS WITHIN A UNIX PROCESS|width=400px]]

Unix 환경의 thread 특징을 요약하면 다음과 같다
- 프로세스에 포함되며 프로세스의 리소스를 사용함
- 부모 프로세스가 존재하고 OS에서 스레드를 지원할 경우 독립적인 작업 수행이 가능함
- 독립적인 작업을 위한 필수 리소스를 복제하여 소유함
- 타 스레드들과 프로세스 리소스를 공유 가능함
- 부모 프로세스가 종료되거나 유사한 상황 일 경우 이에 속한 스레드도 종료됨
- 프로세스 생성 단계에서 수행되는 과정을 대부분 생략하기 때문에 비교적 가벼움

동일 프로세스 내 스레드들이 리소스를 공유함으로써 생기는 특징은 다음과 같다
- 하나의 스레드가 변경한 데이터를 다른 모든 스레드가 인식 가능함
- 동일한 값을 가지는 두개의 포인터가 메모리 내부에 동일한 데이터를 가르킬 수 있음
- 동일한 메모리 영역을 읽고 쓸 수 있으며 이때문에 프로그래머에 의한 동기화 작업이 필요함


**## 2. Pthreads API overview**

Pthread는 크게 4가지 그룹으로 구분할 수 있다.

1) 스레드 관리

create, detach, join 등 스레드 제어 및 환경 변수 설정 기능을 제공한다.

2) Mutex

pthread는 스레드 동기화를 위해 Mutual exclusion기법을 기본적으로 제공한다. 이와 관련된 함수를 통해 뮤텍스의 create, destroy, lock, unlock 및 뮤텍스 제어와 관련된 환경 변수 설정 기능을 제공한다.

3) 상태 정보

스레드간에 정보 교환을 위한 함수를 제공한다. create, destroy, 및 시그널 기반 통신과 이를 위한 환경 변수 설정 기능을 제공한다.

4) 동기화

read/write lock과 배리어 관리 기능을 제공한다.


**## 3. Thread Management**

1) Create and Terminating Threads

프로세스 실행시 main()함수에 의해 기본적으로 한개의 스레드가 생성된다. 이 외의 스레드는 개발자가 직접 생성을 해야 하며 pthread_create 함수를 통해 생성 가능하다. pthread_create의 변수는 다음과 같은 의미를 지닌다.
- thread: 새로 생성되는 스레드의 고유한 ID
- attr: 생성되는 스레드의 각종 환경 설정 변수가 저장된 오브젝트
- start_routine: 생성되는 스레드가 수행 할 C 루틴
- arg: start_routine으로 전달되는 변수. void 타입으로 캐스팅해야 함.

스레드는 생성 개수 제한이 있는데, 이는 개발자가 호출하는 pthread_create 함수 외에도 OS에서 제한하는 상한선이 있다. 그 외 스레드 스케줄링 등 기타 환경 설정과 실행 계획은 다른 문서에서 다루고, 이 문서에서는 pthread 함수 및 문법적인 사용법에 집중하기로 한다.


스레드 종료는 다음과 같은 경우에 발생한다.

- 시작 루틴에서 return을 통해 작업을 종료
- 작업의 진행/종료 여부와 상관없이 스레드가 pthread_exit 함수를 실행 한 경우
- 다른 스레드가 pthread_cancle호출로 해당 스레드를 종료시킨 경우
- exec 혹은 exit 함수로 전체 프로세스가 종료 될 경우
- main함수가 pthread_exit를 호출하기 전에 먼저 종료될 경우

스레드 종료시 스레드 내부에서 open한 파일등은 close나 기타 정리를 해주지 않으면 변경되지 않으므로, 스레드 종료시 사용한 자원을 직접 해제 해야 한다.

     #include <pthread.h>
     #include <stdio.h>
     #define NUM_THREADS     5
    
     void *PrintHello(void *threadid)
     {
        long tid;
        tid = (long)threadid;
        printf("Hello World! It's me, thread #%ld!\n", tid);
        pthread_exit(NULL);
     }

     int main (int argc, char *argv[])
     {
        pthread_t threads[NUM_THREADS];
        int rc;
        long t;
        for(t=0; t<NUM_THREADS; t++){
           printf("In main: creating thread %ld\n", t);
           rc = pthread_create(&threads[t], NULL, PrintHello, (void *)t);
           if (rc){
              printf("ERROR; return code from pthread_create() is %d\n", rc);
              exit(-1);
           }
        }

        /* Last thing that main() should do */
        pthread_exit(NULL);
     }


위 소스에서 main의 pthread_create 함수에 의해 스레드는 stack영역의 메모리를 할당하고 각각 PrintHello루틴을 병렬로 수행한다. 이때 할당되는 stack메모리의 사이즈 등은 pthread_create 함수의 인자인 attr value를 이용해 조정 할 수 있다.

스레드에 할당하는 메모리 사이즈 및 메모리 관련 내용은 별도의 문서에서 작성하고자 한다.



2) Joining and Detaching

join은 스레드간의 동기화를 위한 방법 중 하나로 이를 이용한 동작은 다음과 같다. 

[[/Thread/joining.gif|frame|alt=Thread Joining]]


pthread_join한수는 인자로 받은 스레드 아이디의 스레드가 종료 될 때까지 함수를 block시킨다. 

단 스레드 상태가 detach인 경우 join함수를 이용해 동기화를 수행 할 수 없다. detach는 스레드 생성 시 옵션값 혹은 pthread_detach함수를 통해 스레드 상태를 변경함으로써 이뤄진다.


     #include <pthread.h>
     #include <stdio.h>
     #include <stdlib.h>
     #include <unistd.h>
     #define NUM_THREADS        4

     void *BusyWork(void *t)
     {
        int i;
        long tid;
        double result=0.0;
        tid = (long)t;
        printf("Thread %ld starting...\n",tid);
        sleep(3);
        printf("Thread %ld done. slept for 3 sec\n",tid);
        pthread_exit((void*) t);
     }

     int main (int argc, char *argv[])
     {
        pthread_t thread[NUM_THREADS];
        pthread_attr_t attr;
        int rc;
        long t;
        void *status;

        /* Initialize and set thread detached attribute */
        pthread_attr_init(&attr);
        pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_JOINABLE);

        for(t=0; t<NUM_THREADS; t++) {
                printf("Main: creating thread %ld\n", t);
                rc = pthread_create(&thread[t], &attr, BusyWork, (void *)t);
                if (rc) {
                        printf("ERROR; return code from pthread_create() is %d\n", rc);
                        exit(-1);
                }
        }

        /* Free attribute and wait for the other threads */
        pthread_attr_destroy(&attr);
        for(t=0; t<NUM_THREADS; t++) {
                rc = pthread_join(thread[t], &status);
                if (rc) {
                        printf("ERROR; return code from pthread_join() is %d\n", rc);
                        exit(-1);
                }
                printf("Main: completed join with thread %ld having a status of %ld\n",t,(long)status);
        }

        printf("Main: program completed. Exiting.\n");
        pthread_exit(NULL);
        return 0;
     }


위 소스에서 main thread는 pthread_create를 이용해 스레드를 생성하고, 이후 pthread_join에서 생성된 스레드가 종료되길 기다린다.
각 스레드는 3초가 sleep하고 결과를 리턴하며 main의 pthread_join은 리턴된 결과값을 받고 block에서 해제된다.


3) Stack Management

앞서 스레드는 각자 고유한 stack 영역의 메모리를 가진다고 했다. pthread는 생성되는 스레드의 stack 사이즈를 인자갑을 통해 조절 할 수 있다.

pthread_attr_setstacksize를 통해 stack사이즈를 pthread_attr_t 구조체 변수에 저장하고, 변수를 pthread_create 함수의 인자값으로 넘겨주면 해당 사이즈만큼의 stack 크기를 가진 스레드가 생성된다. 

이때, 스레드에 할당된 stack사이즈보다 더 큰 stack메모리를 사용하면 어떻게될까?

stack overflow가 일어나면서 메모리 침범이 일어난다. 운이 좋으면 프로세스가 강제 종료되고, 운이 나쁘면 무슨일이 일어난지 모른 채 프로그램이 동작한다.

아래 소스는 스레드의 stack 메모리 설정 및 overflow에 관한 예제이다.

     #include <stdio.h>
     #include <pthread.h>
     #include <stdlib.h>

     pthread_attr_t attr;
     void recursive(int n){
        char arr[1024*1024];
        printf("recursive depth [%d]\n", n);

        recursive(n+1);
        return;
     }

     void* run(){
        size_t mysize;
        pthread_attr_getstacksize (&attr, &mysize);
        printf("thread stack size [%li] bytes\n", mysize);
        printf("thread stack size [%li] K bytes\n", mysize/1024);
        printf("thread stack size [%li] M bytes\n", (mysize/1024)/1024);

        printf("thread stack size test! - step 1\n");
        char* imsi;
        imsi = (char*)malloc(1024*1024*1024*sizeof(char));
        printf("thread stack size test! - step 2\n");

        recursive(1);

        printf("thread stack size test! - end\n");

        return NULL;
     }

     int main(){
        pthread_t tid;
        size_t size;
        size = 1024*1024*3;
        pthread_attr_init(&attr);
        pthread_attr_setstacksize (&attr, size);

        pthread_create(&tid, &attr, run, NULL);

        void** ret;
        pthread_join(tid, ret);
        printf("test end!\n");

        return 0;
     }

위의 소스는 스레드에 1024 * 1024 * 3 사이즈만큼의 스택 메모리를 할당하여 생성한다.

이후 스레드는 run함수를 실행하는데, malloc에 의한 메모리 할당은 stack사이즈보다 큰 메모리를 사용하지만, heap영역에 메모리를 할당하기 때문에 overflow는 발생하지 않는다.

하지만 recursive함수를 수행하는 과정에서 지역 변수인 arr에 필요한 1024 * 1024 사이즈의 메모리는 stack영역에 할당한다. 때문에 이후 재귀 호출 과정에서 recursive 가 3회 이상 호출 될 경우 stack overflow가 발생하게된다.

