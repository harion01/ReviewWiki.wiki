멀티 스레드 프로그램을 만들 때, 스레드 간 동기화를 위해서 pthread_join외에도 Mutex와 condition을 이용한 동기화 방법이 있다.

본 문서에서는 pthread에서 제공하는 mutex와 condition의 사용법에 대해 알아본다.


**1. Mutex**

pthrread에서 Mutex(Mutual exclusion)의 기본 컨셉은 동일 시점에 하나의 스레드만 mutex의 lock을 소유 가능하며 그 이외의 스레드가 mutex의 lock을 소유 하려 시도 할경우, lock소유자가 mutex를 unlock할 때 까지 대기하는 방식으로 구현되었다.

즉 mutex의 lock과 unlock 사이에 있는 데이터 변경 코드들은 한번에 하나의 스레드만 수행하게 되며, 이를 통해 스레드간의 race condition에 대한 방지가 가능하다.

아래 그림은 mutex를 이용해 공유 메모리 영역의 int값을 두개의 스레드가 안전하게 변경하는 예시이다.

[[/Thread/mutex_lock.png|frame|alt=Mutex lock with multi thread|width=600px]]


     #include <pthread.h>
     #include <stdio.h>
     #include <stdlib.h>
     #include <unistd.h>
     #define NUM_THREADS        2

     pthread_mutex_t g_mutex;
     int global;

     void *BusyWork(void *t)
     {
        pthread_mutex_lock(&g_mutex);
        global++;
        printf("global is [%d] \n", global);
        pthread_mutex_unlock(&g_mutex);
        pthread_exit((void*) t);
     }

     int main (int argc, char *argv[])
     {
        pthread_t thread[NUM_THREADS];
        pthread_attr_t attr;
        int rc;
        long t;
        void *status;
        global = 17;
        printf("global is [%d] \n", global);

        /* Initialize and set thread detached attribute */
        pthread_attr_init(&attr);
        pthread_mutex_init(&g_mutex, NULL);

        pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);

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
        printf("Main: program completed. Exiting.\n");
        pthread_exit(NULL);
        return 0;
     }


위 소스는 그림의 mutex컨셉을 구현한 것이다. pthread_mutex_lock 및 pthread_mutex_unlock 함수에 의해 전역변수인 int global의 수정을 안전하게 수행하는 코드이다.


**2. Condition variables**

pthread에서 condition variable은 동기화 기법 중 하나로, Mutex와 달리 실제 시그널 데이터를 이용한 동기화 기능을 제공한다.

condition variable을 이용 할 경우 시그널의을 수신 할 때까지 스레드를 정지시킬 수 있기 때문에, polling을 이용한 작업 대기의 단점인 CPU소모를 줄일 수 있다. 하지만 달리 말하면 시그널을 수신 못할경우 스레드는 계속 대기 상태에 빠지게 되며, 이를 방지하기
 위해 스레드 스케쥴링 및 코딩 기법이 필요하다. 추가로, condition variable은 항상 mutex lock과 함께 사용하는 특징이 있다.

condition variable 기반의 스레드 동기화는 다음과 같이 이루어진다.

     #include <pthread.h>
     #include <stdio.h>
     #include <stdlib.h>
     #include <unistd.h>
     #define NUM_THREADS        2

     pthread_mutex_t g_mutex;
     pthread_cond_t  g_cond  = PTHREAD_COND_INITIALIZER;
     int global;
     int conditionvar;

     void *WaitWork(void *t)
     {
        printf("wait work thread start\n");
        pthread_mutex_lock(&g_mutex);
        printf("wait work thread lock mutex\n");
        while(conditionvar < 0){  //here, conditionvar stands for more flexible handling of condition.
                //now, we can pass signal to wait work thread only when conditionvar is less than 0 state.
                printf("conditionvar is [%d] wait work thread is loop and will be wait condition signal\n", conditionvar);
                pthread_cond_wait(&g_cond, &g_mutex); //wait for signal
                //also, if g_mutex is locked, wait for unlock
                //todo : check how cond_wait handle signal and mutex
                printf("wait work thread got condition signal! release cond_wait\n");
        }
        printf("conditionvar is [%d] wait work stop looping\n", conditionvar);


        pthread_mutex_unlock(&g_mutex);
        printf("wait work thread unlock mutex\n");
        pthread_exit((void*) t);
     }

     void *SignalWork(void *t)
     {
        printf("signal work thread start\n");
        pthread_mutex_lock(&g_mutex);
        printf("signal work thread lock mutex\n");

        conditionvar = 1;
        printf("signal work thread change conditionvar[%d]\n", conditionvar);

        pthread_cond_signal(&g_cond);
        printf("signal work thread call cond signal\n");

        printf("signal work thread will sleep\n");
        sleep(2);
        printf("signal work thread wake up!\n");
        pthread_mutex_unlock(&g_mutex);
        printf("signal work thread unlock mutex\n");
        pthread_exit((void*) t);
     }



     int main (int argc, char *argv[])
     {
        pthread_t thread_1;
        pthread_t thread_2;
        pthread_attr_t attr;
        int rc;
        long t;
        void *status;
        global = 17;
        conditionvar = -1;
        printf("global is [%d] \n", global);

        /* Initialize and set thread detached attribute */
        pthread_attr_init(&attr);
        pthread_mutex_init(&g_mutex, NULL);

        pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);

        printf("Main: creating thread %ld\n", t);
        rc = pthread_create(&thread_1, &attr, WaitWork, (void *)t);

        sleep(2);
        rc = pthread_create(&thread_1, &attr, SignalWork, (void *)t);

        sleep(10);
        /* Free attribute and wait for the other threads */
        pthread_attr_destroy(&attr);
        printf("Main: program completed. Exiting.\n");
        pthread_exit(NULL);
        return 0;
     }


최초 condition variable 사용을 위해
pthread_cond_t  g_cond  = PTHREAD_COND_INITIALIZER;
라인을 통해 초기화를 한다. 이후 스레드 간 동기화를 위해 해당 변수를 사용하는 함수는 각기 pthread_cond_wait와 pthread_cond_signal이다. pthread_cond_wait를 실행한 스레드는 대기 상태로 전환되며 pthread_cond_signal 호출로 발생한 신호를 수신 할 때까지 대기하게된다. 

만약 pthread_cond_wait이 여러개의 스레드에서 동시에 대기중일 경우 pthread_cond_signal는 한개의 스레드에만 전달되며 어떤 스레드로 전달되는지는 알 수 없다. 이를 방지하기 위해서 스레드 스케쥴링을 개발자가 코딩 레벨에서 제어해주어야 한다. 혹은 pthread_cond_broadcast 함수를 호출 할 수 있는데, pthread_cond_broadcast는 pthread_cond_signal상태에 있는 모든 스레드로 시그널을 전송하여 대기 상태를 해제시킨다.


**3. Multi thread handling with Condition variables and Mutex**

condition variable의 예제 소스 및 설명에서 잠깐 언급했지만, condition variable은 mutex와 같이 사용되야 한다.

아래 블로그에서 이러한 관계를 자세히 설명했다.
http://imbumoh-pthread.blogspot.kr/2015/04/condition-variable-mutex.html

2번 항목에서 예시로 작성한 코드는 pthread_cond를 멀티 스레드 환경에서 사용하기 위해 많은 방어 로직이 들어간 코드이다. 어떤 로직이 무슨 이유로 삽입되었는지 분석해보자.

동작 시나리오 : 하나의 스레드가 작업을 생성하고, 다른 하나의 스레드는 작업이 생성되길 기다렸다가 생성 즉시 작업을 처리한다.

     void *WaitWork(void *t)
     {

        pthread_cond_wait(&g_cond, &g_mutex);
        //do some work!
        pthread_exit((void*) t);
     }

     void *SignalWork(void *t)
     {
        //create some work!
        pthread_cond_signal(&g_cond);
        pthread_exit((void*) t);
     }

문제점 : cond_signal과 cond_wait의 실행 순서

동작 시나리오를 수행하기 위해선 WaitWork가 먼저 수행되서 작업을 대기하고 있는 상태에서, SignalWork가 실행되서 일거릴 만들고 signal을 보내면 WaitWork가 작업을 처리하는 순서로 동작해야 한다.

하지만 이 코드로는 SignalWork가 먼저 수행 될 경우 이후 수행되는 WaitWork 스레드는 무한히 생성되지 않는 작업을 기다려야한다.

이를 방지하기 위해선 작업이 이미 생성된경우에는 cond_wait을 하지 않는 방어 로직을 추가한다.

     int workready;
     void *WaitWork(void *t)
     {
        if(workready < 0){
               pthread_cond_wait(&g_cond, &g_mutex);
        }
        //do some work!
        pthread_exit((void*) t);
     }

     void *SignalWork(void *t)
     {
        //create some work!
        workready = 1;
        pthread_cond_signal(&g_cond);
        pthread_exit((void*) t);
     }

문제점 : Spurious wakeup, condition변수

Spurious wakeup은 cond_signal이 오작동 했을 경우 발생한다. 잘못된 코드 뿐만 아니라 컴퓨터의 오작동에 의해 signal 발생 혹은 기타 알수없는 이유로 cond_wait이 풀릴 수도 있다. 물론 논리적으로는 발생하지 않는 오류이지만 실제 세계에서는 원인 불명의 에러가 발생하는법이다. 

Spurious wakeup이 일어났다는 가정하에, 이를 방어하기 위한 방법으로는 if를 while로 바꾸는 방법이 있다. 논리적으로는 작업이 생기고 작업이 생긴 상태를 알려주므로, 이러한 상태 플래그를 한번 더 확인해서 cond_wait상태를 제어한다.


또다른 문제점은 condition 변수가 여러 스레드에서 접근 가능한 공유 자원이라는 것이다. 이 예제에서는 하나의 sigalwork만 존재하지만, 멀티 스레드를 사용하는 경우는 보통 다수의 스레드가 동시에 작업을 처리한다. 이를 제어하기 위해 Mutex를 사용해서 workready 변수 접근을 한번에 하나의 스레드로 제한한다.

Mutex를 사용하려면 또다른 문제점이 있다. 어느 시점에 mutex lock을 할 것인가? signal work 스레드의 mutex사용 시점은 직관적으로 workready를 변경하는 시점에 lock 하고, cond_signal을 발생 시킨 후에 unlock하면 된다. 

WaitWork 스레드의 경우 mutex를 사용하려면 pthread_cond_wait함수의 특성을 확실히 알아야 한다. 해당 함수의 원형은 다음과 같다.

int pthread_cond_wait(pthread_cond_t *restrict cond, pthread_mutex_t *restrict mutex); 

여기서 두번째 인자로 mutex를 주는데, 이 mutex를 이용해서 cond함수 내부에서는 1) mutex unlock. 2)스레드를 대기상태로 변경. 3)signal 수신 후 mutex lock으로 mutex에 접근 시도 의 동작이 이루어진다. 즉, mutex lock을 이전에 수행해도 pthread_cond를 호출하면 lock되는 시점은 pthread_cond 함수의 위치가 되는것이다.

때문에 mutex lock를 이용해서 workready 변수를 보호하면서 unlock을 하지 않은 상태로 pthread_cond 상태에 들어가도, 타 스레드에서 
workready 변수를 변경 할 수 있다.

또한 pthread_cond 함수 내에서 다시 mutex lock을 실행한다는점을 염두에 두고, 반드시 함수 종료 이전에 mutex unlock을 호출해줘야 데드락을 방지할 수 있다.

     pthread_mutex_t g_mutex;
     int workready;
     void *WaitWork(void *t)
     {
        pthread_mutex_lock(&g_mutex);
        if(workready < 0){
               pthread_cond_wait(&g_cond, &g_mutex);
        }
        //do some work!
        pthread_mutex_unlock(&g_mutex);
        pthread_exit((void*) t);
     }

     void *SignalWork(void *t)
     {
        pthread_mutex_lock(&g_mutex);
        //create some work!
        workready = 1;
        pthread_cond_signal(&g_cond);
        pthread_mutex_unlock(&g_mutex);
        pthread_exit((void*) t);
     }

