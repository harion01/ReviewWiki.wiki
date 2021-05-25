Working Effectively with legacy code의 요약 및 번역. 
중간 중간 이해에 필요한 추가 내용도 번역한다.

# Ch1. Changing software
소프트웨어 변경의 4가지 이유  
* 기능 추가
* 버그 수정
* 디자인 개선
* 성능 사용량 최적화

## 기능 추가와 버그 수정
- 변경 요구 사항은 관점에 따라 기능 수정 혹은 버그 수정이 될 수 있다.
- Behavior(동작) change와 feature(기능) change는 큰 차이점이 있다.
> Behavior change는 유저의 행동을 기반으로 결정된다. 사용자는 적절한 소프트웨어 동작이 추가되면 좋아하지만, 자신들이 사용하던 동작이 변경되거나 삭제되면 싫어한다.  
- 동작은 기능들의 조합으로 구현 가능하다  
- 동작하는 코드의 변경 -> 동작 변경  
- 코드 추가 후 호출 -> 동작 추가  
- 코드만 추가 -> 동작의 변경 없음  

## 디자인 개선
- 디자인 개선은 동작을 변경하지 않고 소프트웨어의 유지 보수를 좋게 변경 하는 작업이다.  
- 기능 변경 없는 디자인 변경 -> 리팩토링  

## 성능 최적화
- 동작은 동일하지만 성능을 향상 시킨다.  

## 모아 보기
|   | 기능 추가 | 버그 수정 | 리팩토링 | 최적화 |
|---|:---:|---:|---:|---:|
| `Structure` | Change | Change | Change | - |
| `New Functionality` | Change | - | - | - |
| `Functionality` | - | Change | - | - |
| `Resource Usage` | - | - | - | Change |

- 4가지의 변경 타입에 대해, 소프트웨어의 동작 자체는 큰 변화가 없다.  
- 변경 진행 시 무엇을 고려해서 바꿔야 할 지 명확해야 한다.  
- 기존 기능의 유지를 위해선, 변경 이후 기존 기능이 이전과 동일하게 동작하는지 확인해야 된다.  

- 동작 / 기능 변경 자체에 추가로 변경 작업에 대한 리스크를 고려해야 된다.  
* 어떤 변경을 구현해야 되는가?  
* 어떻게 변경을 정확히 구현 했는지 확인 가능한가?  
* 변경 점 외에 다른 기능에 영향을 안 줬는지 어떻게 확인 할 수 있는가?  
> 변경 시 코드를 분리해서 개발하지 않으면 점점 유지 보수가 어려워진다.  유지 보수가 좋은 코드를 작성하지 않으면 점점 개발 능력이 줄어든다.  
> 계속 유지 보수가 좋은 코드를 작성하지 않으면 유지 보수에 대한 공포가 생기고, 이건 실력 좋은 개발자를 채용해도 해결 할 수 없다.  
> 유지 보수를 할 줄 모르는데 유지 보수를 잘 했는지 검증 할 수 없다.   


# Ch 2. Working with Feed back 
시스템 변경은 크게 두 가지 방법이 있다.
- 변경 후 기도
> 변경 후 잘 됫 길 바라면서 기도한다.
> 남은 시간에 다른 일을 한다.

- 분석 후 수정
> covering software 
- covering은 테스트를 포함한 분석을 의미한다. 
- 테스트 코드가 잘 적용되어있으면, 기능 변경 시 빠르게 검증 할 수 있다.
- 전통적인 그룹에서는 테스트 코드 대신 테스트 팀이 있는 경우가 있지만, 이경우 테스트 결과에대한 피드백이 늦어진다. 
> 테스트 팀이 수행하는 Regression test는 전체 시스템을 대상으로 테스트를 진행하며 커버 범위가 넓지만, 피드백이 느리다.  
> Test code기밤의 unit test는 커버 범위가 좁지만, 피드백이 빠르며 코드 리팩토링에 많이 도움이 된다. 

## Unit test?
- 유닛테스트의 컨셉은 각 component에 대한 독립적인 테스트 수행이다.
- object oriented 코드에서 unit은 class를 의미한다.

- 독립 기능 테스트가 어려운 이유 
* 기능 구현 시 다른 class를 호출하지 않으면서 동작을 구현하기 어렵다.

### 테스트 커버 범위가 클 경우 생기는 문제점
* Error isolation
- 테스트 범위가 클 경우 에러의 의미를 구분하기 어려워짐.
- 입력, 출력값을 비교하고 함수 동작 과정에서 어떤 문제가 생겨서 에러가 발생 했는지 구분해야된다.

* 수행 시간
- 큰 테스트는 수행 시간이 오래걸린다. -> 다시 테스트를 수행하기 부담스러움

* Coverage
- 코드간의 연관관계를 파악하기 힘들다. 

- 유닛테스트는 큰 범위의 테스트에서 놓치는 부분을 채워준다. 
- 작은 기능을 독립적으로 테스트하고, 테스트를 그룹화해서 특정 조건에 대한 테스트를 수행 할 수 있다.
- 작은 유닛테스트로 에러를 발견하면 에러가 어떤 코드에 존재하는지 빨리 발견 할 수 있다.

좋은 유닛 테스트의 조건
- 빠르게 수행된다.
- 문제의 위치 파악을 쉽게 해준다.

- 유닛 테스트는 0.1초 내로 수행되야 된다.
> 3000개 class에 10개씩 test만 있어도, 30000개의 테스트를 수행 할 경우 1시간 정도 수행 시간이 소요된다.
이런 기준으로 보면, 다음과같은 동작들은 test와 분리되서 수행 속도에 차질이 없게 만들어야된다.
- DB 조회
- 네트워크 통신 
- 파일 시스템 제어
- config 파일 등 환경 변수 수정

### Higher level testing
- 유닛 테스트도 좋지만, 시나리오와 상호 작용을 확인하기 위한 상위 레벨 테스트도 필요하다
- 상위 레벨 테스트는 클래스 여러개를 이용해서 동작을 정의 할 때 이용한다.

### Test coverage
- class / method간의 dependancy를 제거해서 unit test가 가능하도록 리팩토링한다.

## The legacy code changing algorithm
### 1) 변경점 확인
- 코드에서 어느 부분을 수정해야 하는지 판단한다. 
 > Ch 16. I Don't understand the code Well enough to change it
 > Ch 17. My Application has no structure

### 2) 테스트 포인트 확인
- 적절한 테스트 지점을 찾아야 한다.
 > Ch 11. I Need to make change. What methods should I test?
 > Ch 12. I Need to make many changes in one area. Do I have to break dependencies for all the classes involved?

### 3) dependancy 제거
- 테스트를 위해 의존성을 제거해야 되는 경우들이 있다. 하지만 그렇게 할 수 없을 수 도 있다.
 > Ch 23. How Do I know that i'm not breaking anything?

- 테스트를 만들어보는데 도움을 주는 챕터들도 있다.
 > Ch 9. I can't get this class into a test harness
 > Ch 10. I can't run this method in a test harness
 
- 의존성 문제는 큰 method에 대해 테스트를 쉽게 만들 수 없을 때 생길 수 있다. 
 > Ch 22. I need to change a monster method and I can't write test for it.

- 의존성을 없앨 수 있지만, 테스트를 만드는 게 너무 오래 걸릴 때
 > Ch 7. It takes forever to make a change

### 4) 테스트 코드 작성
- 레거시 코드의 테스트 작성은 신규 코드와 다름
 > Ch 13. I need to make a change but I don't know what test to write. 

### 5) 변경 및 리팩토링
- TDD 테크닉
 >  Ch 8. How Do I add a feature?  
- 리팩토링 관련 
 > Ch 20. This class is too bing and I don't want it to get any bigger
 > Ch 22. I need to change a monster method and I can't write tests for it
 > Ch 21. I'm changing the same code all over the place 


# Ch 3. Sensing and Separation

Test code 작성 시 dependency 분리의 주된 원인은 아래와 같다.
* Sensing : 메소드 내 특정 동작만 분리하여 테스트 할 수 없을 때 이 로직을 "인지" 할 수 있도록 변경  
* Separation : 테스트 코드를 실행 할 수 있는 단위로 로직을 "분리" 

## Faking collaborators

특정 로직이 독립적으로 동작 할 수 있도록 Object를 생성해서 연동  

* Sale  

<img width="128" alt="sale_orig" src="https://user-images.githubusercontent.com/9984967/119498764-ee939b00-bda0-11eb-8766-2350144fa600.PNG">

> 물건 판매 시 바코드 스캔 후 상품을 화면에 출력  
> 내부의 Display api가 복잡하면 test code 작성이 어려움  


* Sale communicating with a display class   

<img width="300" alt="sale_fake" src="https://user-images.githubusercontent.com/9984967/119498774-f18e8b80-bda0-11eb-9e5f-d18451d8afb8.PNG">

> Display를 분리해서 api의 dependancy가 낮아짐

* Sale with the display hierarchy   

<img width="311" alt="hierarchy" src="https://user-images.githubusercontent.com/9984967/119498786-f3f0e580-bda0-11eb-89d3-8ab69e7c3cf6.PNG">

> Display를 interface로 변경  
> 실제 동작 로직을 implement display로 변경  
> Fake display도 implement display를 이용해서 연동 가능  
> Display의 로직과 별개로 Sale이 Display를 호출하는 로직을 테스트 가능  

### Mock object
위 다이어그램의 FakeDisplay의 method는 크게 두 가지 기능이 있다  
1) 테스트를 위한 데이터 제어  
2) 기존 로직과 연동 

그 외 예외 처리 및 Exception handling 이 가능한 공용 Object를 Mock object라 부른다.
> Junit 등 테스트 framework에서는 다양한 환경에서 동작 가능한 mock object를 제공 한다.  

Mock object는 만능이 아니며, 때로는 간단한 Fake object를 직접 구현 하는 방법이 더 쉬울 수 있다.  
