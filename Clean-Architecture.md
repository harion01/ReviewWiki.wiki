Clean architecture 책 정리
- 로버트 c.마틴 저 

- 소프트웨어 아키텍처의 목표는 필요한 시스템을 만들고 유지 보수하는데 투입되는 인력을 최소화 하는데 있다

# 두 가지 가치
모든 소프트웨어 시스템은 행위(Behavior)와 구조(structure)의 가치를 가진다  

* 행위
> 이해관계가자 요구하는 기능을 만족하도록 코드를 작성하는 일

* 아키텍처
> 소프트웨어는 이해관계자의 요구사항 변경을 유연하게 수용 할 수 있어야 한다

- 소프트웨어 개발 비용이 점차 증가하는 이유는, 요구사항 변경을 수용하기 어려운 구조로 만들었기 때문이다 
- 요구사항 변경을 수용하기 좋은 구조로 만들기 위해서는 시간과 노력이 필요하다. 이러한 시간을 확보하기 위해서 개발팀은 다른 입장에 있는 이해 관계자를 설득해야 한다
- 아키텍처가 후순위가 되면 시스템을 개발하는 비용이 더 많이 들고 시스템을 변경 하는 일이 현실적으로 불가능해진다 


# 설계 원칙
좋은 소프트웨어를 만들기 위해서는 좋은 아키텍처 정의를 기반으로 깔끔한 코드를 작성해야 한다. 아키텍처 정의의 좋은 원칙으로는 SOLID가 있다.  





* Dependency Inversion Principle
> 고수준 정책을 구현하는 코드는 저수준 세부사항을 구현하는 코드에 의존해서는 안된다. 대신 세부사항이 정책에 의존해야 한다

## 단일 책임 원칙 
* Single Responsibility Principle
> 단일 모듈은 하나의 액터에 대해서만 책임져야 한다.

- 원칙 위반 사례
<img width="300" src="https://user-images.githubusercontent.com/9984967/152325781-e27d7ad1-1bd0-4ba1-95cf-a2d9ca37d411.PNG">   

위 그림의 클래스는 calculatePay, reportHours, save세가지 메서드를 가지는데, 이들 세가지 메서드가 서로 다른 세명의 액터를 책임진다  

> calculatePay : 회계팀에서 기능을 정의 - CFO 보고를 위해 사용  
> reportHours : 인사팀에서 기능을 정의 - COO 보고를 위해 사용  
> svae : 데이터베이스 관리자가 기능을 정의 - CTO 보고를 위해 사용  

이러한 결합으로 인해 특정 팀에서 필요에 의해 작성한 메소드가 다른 팀의 기능에 영향을 줄 수 있다.  

<img width="300" src="https://user-images.githubusercontent.com/9984967/152325820-fbd833dd-ea34-4cd7-9834-b01e5c8aa235.PNG">   

개발자가 초과 근무 시간을 계산하기 위해 메소드를 작성하고, 코드 중복을 피하기 위해 해당 메소드를 공유 했다고 가정해보자   

이후 초과 근무 시간 계산은 특정한 두개 팀 모두의 요구사항을 고려해야만 수정할 수 있게 된다   

- 해결책
> 문제의 해결책은 다양하지만, 공통적으로 각 액터를 담당하는 별개의 클래스를 작성하도록 구현한다  

<img width="300" src="https://user-images.githubusercontent.com/9984967/152328150-74f4e0b5-4c3f-429f-8c2a-b4d67a03a128.PNG">   

위 그림은 Facade 패턴으로, EmployeeFacade는 요청을 각 액터를 담당하는 클래스로 전달하는 역할만 수행한다.  

**단일 책임 원칙은 메서드와 클래스 수준의 원칙이지만, 컴포넌트나 아키텍처 수준까지 확장 가능하다**   

## 개방-폐쇄 원칙 
* Open-Closed Principle
> 시스템의 행위를 변경 할 때, 기존의 코드를 수정하기보다 새로운 코드를 추가하도록 설계 해야 한다    
> 개체의 행위는 확장할 수 있어야 하지만, 이때 개체를 변경해서는 안된다   

- 예시  
재무재표를 웹 페이지로 보여주는 시스템에서, 기존의 문서 포맷과 다른 출력 기능을 추가해야 될 경우 OCP를 적용가능한 아키텍처를 구상한다    

### 1) 서로 다른 목적으로 변경되는 요소를 적절하게 분리해서 설계한다(단일 책임 원칙- SRP 적용) 
<img width="500" src="https://user-images.githubusercontent.com/9984967/152478527-7733081c-cddf-484c-96f7-6fa0854eb7af.PNG">     

> 보고서 생성이 데이터 계산과 출력 두개의 책임으로 분리되어있다   

각 책임의 변경은 다른 책임에 영향을 주지 않도록 코드 의존성을 조직화 해야 되며,  행위가 확장 될 때 기존 기능의 변경이 발생하지 않아야 한다  

### 2) 처리 과정을 클래스 단위로 분할하고, 클래스를 컴포넌트 단위로 구분한다.  

<img width="800" src="https://user-images.githubusercontent.com/9984967/152479555-3f1738e2-1d8d-4769-b238-76bb141eedb8.PNG">  

> 이중선으로 표시한 박스는 컴포넌트를 나타낸다. 각 컴포넌트는 같은 목적을 가지는 클래스들을 그룹화 한다   
> 화살표는 코드의 의존성을 나타낸다. 닫힌 화살표는 구현 또는 상속, 열린 화살표는 사용을 나타낸다   
> 모든 컴포넌트간의 의존성은 단방향으로만 이루어진다. A컴포넌트에서 발생한 변경으로부터 B 컴포넌트를 보호하려면, A가 B에 의존해야 한다  

<img width="500" src="https://user-images.githubusercontent.com/9984967/152480762-35e9d116-c340-42fc-b699-e61795237391.PNG">    

> 각 컴포넌트의 중요도에 따라 계층을 나눈다. 가장 상위계층인 Interactor는 다른 모든 컴포넌트들이 변경되도 영향을 받지 않는다  
> Intoractor는 업무 정책을 포함하기 때문에, 위와같은 구조를 가진다. 실제로 회사 업무 정책은 주변 기기의 변화나 화면 출력 등으로 바뀌지 않는다   
> View의 경우 가장 낮은 계층이다. 가장 많은 변화가 일어나는 기능들의 집합이다   

* 아키텍트는 언제, 어떻게, 왜 기능이 발생하는지 분석하고 기능들을 컴포넌트의 계층구조로 조직화한다.   
> 조직화된 컴포넌트를 통해 중요한 규칙들이 기능 변화로부터 보호 받을 수 있다  

* 방향성 제어    
> 인터페이스를 이용해서 의존성의 방향을 바꿀 수 있다   
> FinancialDataGateway 인터페이스는 FinancialReportGenerator와 FinancialDataMapper사이에 위치해서 의존성을 역전 시킨다   
> FinancialDataGateway가 없다면, 의존성이 Interactor 컴포넌트에서 Database 컴포넌트로 바로 향한다 - Interactor에서 DataMapper를 직접 호출해서 사용해야 한다.   
> ScreenView, PrintView도 동일하게 인터페이스를 이용해서 의존성을 역전 시킨다   

* 정보 은닉   
> FinancialReportRequester는 방향성 제어와 다른 목적을 가진다 - FinancialReportController가 Interactor내부에 대해 너무 많이 알지 못하게 제어한다    
> Controller에서 발생한 변경으로부터 Interactor를 보호하는것이 우선순위가 높지만, 반대의 경우에도 변경이 영향을 주지 않도록 하기 위해, 인터페이스를 사용해서 각 컴포넌트의 정보를 은닉 할 수 있다    

**OCP를 달성하기 위해 시스템을 컴포넌트 단위로 분리하고, 의존성 계층구조를 이용해 저수준의 변경으로부터 고수준 컴포넌트를 보호해야한다.**    


## 리스코프 치환 원칙   
* Liskov Substitution Principle
> 상호 대체 가능한 구성요소를 이용해 소프트웨어 시스템을 만들 수 있으려면, 구성요소들은 반드시 서로 치환 가능해야 한다

### Good case : 상속을 사용하도록 가이드하기  
<img width="300" src="https://user-images.githubusercontent.com/9984967/152489450-18205684-fde9-4a1b-a5e7-a931fe1bf379.PNG">    

> 위 설계에서 Billing은 calcFee()메소드를 호출한다. License에는 Personal과 Business두가지 하위 타입이 존재하며 두 타입은 라이센스 비용 계산에 서로 다른 알고리즘을 사용한다    
> Billing의 어플리케이션 행위는 License 하위 타입 중 무엇을 호출하는지 의존하지 않기 때문에 LSP를 준수한다    

### Bad case : 정사각형/직사각형 문제
<img width="300" src="https://user-images.githubusercontent.com/9984967/152490138-6aabda93-998a-4078-92f8-ace00df5d62e.PNG">     

> 위 설계에서 Square는 Rectangle의 하위타입으로 적합하지 않다 - Square는 높이와 너비가 같이 변경되지만, Rectangle은 아니기 때문   
> 위 구조에서는 Rectangle이 실제 하위타입인 Square인지 검색하는 IF문등을 User에 추가해야 한다 - User의 행위가 사용하는 하위 타입에 의존하므로 LSP를 준수 할 수 없게된다    

**LSP를 아키텍처 수준까지 확장하지 않으면 하위 타입을 치환을 위해 별도의 매커니즘이 지속적으로 추가된다.**    

## 인터페이스 분리 원칙
* Interface Segregation Principle
> 소프트웨어 설계자는 사용하지 않은 것에 의존하지 않아야 한다

<img width="300" src="https://user-images.githubusercontent.com/9984967/152492903-913419f4-3d1e-412d-88ff-aab687b4e04e.PNG">     
 
> 위 설계에서 User1은 op1, User2는 op2, User3은 op3을 사용한다고 가정한다   
> 이 경우 op2의 코드가 변경되면 User1도 다시 컴파일 후 재배포해야 한다   

<img width="300" src="https://user-images.githubusercontent.com/9984967/152493417-ea34cddd-3353-48c1-a6a1-8e06a3fc28d1.PNG">      

> 위 설계는 각 오퍼레이션을 인터페이스로 분리했다   
> 이 경우 OPS에서 변경이 발생해도, 필요한 User만 컴파일 하면 된다   

<img width="300" src="https://user-images.githubusercontent.com/9984967/152493886-ccc2d407-e07b-40b8-85e2-a2a09b59293d.PNG">      

> ISP는 언어 뿐만 아니라 아키텍처에도 영향을 준다   
> S시스템이 F프레임워크를 사용하고, 개발자가 반드시 D데이터베이스를 사용하도록 작성하면, S->F->D 순으로 의존성이 생성된다   
> 이경우 D의 기능 변화에 따라 S까지 재배포하는 경우가 발생한다    

**불필요한 짐을 실은 무언가에 의존하면 이후 기능이 변경될 때 예상치 못한 문제가 발생한다**