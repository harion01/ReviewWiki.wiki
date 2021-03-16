# Hash - overview
전화번호부를 구현한다고 가정 할 때, 사람 이름 및 그 사람의 전화번호 등을 저장하는 구조가 필요하다.
이런 key - value 형태의 저장하기 좋은 자료 구조로는 hashing 방식이 있다.

- element에 접근하기 위해 hash 함수가 적용 된 key값을 사용하는 map 구조. 
- 데이터 검색 시간복잡도는 평균적으로 O(1), 최악의 경우 O(n)

- Hash table : value에 해당되는 값이 저장되는 Array. 

- Hash 함수 : key 값을 작은 사이즈의 integer로 변경한다. 전화번호부의 경우, 이름을 특정 integer로 변경 한다. 변경된 integer값은 hash table의 index로 사용된다.
좋은 hash 함수는 계산이 효율적이며, key로 생성한 integer값이 고르게 분산 되어 hash table에 데이터가 고르게 저장된다.

- Collision Handling : hash 함수가 다수의 key에 대한 연산 수행 과정에서, 동일한 integer 결과 값이 나올 수 있다. 이 경우 새로 저장되는 값이 기존의 hash table의 값을 덮어 쓰게 되는데, 이를 collision이라 한다. collision을 제어하기 위한 대표적인 방법은 chaining과 open addressing이 있다.

-- Chaining : hash table의 데이터 저장 공간을 linked list로 대체하는 기법. hash 함수로 동일한 index가 생성 될 경우, 해당 index의 linked list에 값을 추가한다.

-- Open Addressing : 모든 value값을 hash table에 저장 함. hash 함수로 생성되는 index가 동일 할 경우, 저장 가능한 공간을 찾을 때 까지 index를 탐색한다.

ex) x%10 hash 함수를 사용하는 hash map 예제
![100](https://user-images.githubusercontent.com/9984967/110471658-bbd1f300-811f-11eb-8f3f-4ee5c153fe2e.png)


# Chaining
- 동일 index가 생성 된 key value를 저장하기 위해서, 저장 공간을 linked list로 바꿈.

## 장점 
* 구현이 쉬움
* hash table의 공간이 부족하지 않음(linked list에 계속 노드를 추가하면서 확장 가능)
* hash 함수나 load factor에 대해 영향을 덜 받음
* 보통 hash에 데이터가 얼마나 자주 입,출력 되는지 잘 모를 때 사용함

## 단점
* linked list에 데이터를 저장 할 경우, cache 효율이 동일 array에 저장된 데이터를 탐색하는 방식보다 좋지 않음. (linked list의 메모리 주소를 참조해서 cache 된 메모리 영역 외의 메모리를 참조 해야 한다.)
* hash table의 일부분은 사용하지 않는 케이스가 발생 할 수 있다.
* chain이 길어지면(동일 index를 계속 생성 할 경우) 데이터 검색의 시간복잡도가 O(n)에 가까워진다.
* link를 생성하기 위해 추가적인 메모리를 사용한다.

# Open addressing

모든 데이터가 해시 테이블에 저장 됨. 데이터를 다 저장할 수 있는 사이즈의 해시 테이블이 필요

insert : 빈 공간이 나올 때 까지 탐색. 빈 공간 발견 시 데이터 입력
search : k에 해당하는 key값을 찾거나 빈 공간을 마주 할 때 까지 탐색
delete : key를 delete로 마킹한다. insert는 delete된 공간에 입력 가능하지만, search가 delete된 공간에서 멈추지는 않는다.

## 장점 
* 캐시 성능이 좋음(메모리 공간을 하나만 사용 함)
* 계산이 쉬움

## 단점 
* 클러스터링이 발생 할 수 있음 
* 연속된 데이터가 많을 경우, 해시 테이블의 빈 공간 혹은 값을 찾는데 시간이 오래 걸릴 수 있음
* 빈 공간 탐색 시작지점이 같을 경우, 탐색에 시간이 많이 소요 됨
 
# 비교
|S.No|Separate Chaining|Open Addressing|
|------|---|---|
|1|구현이 쉬움|보다 많은 연산을 수행 함|
|2|해시 테이블의 공간이 꽉 차지 않음. 항상 데이터를 체인에 추가 가능|해시 테이블이 꽉 찰 수 있음|
|3|해시 함수와 로드 팩터에 덜 민감함|클러스터링과 로드 팩터에 좀 더 신경써야 함|
|4|주로 입력 데이터가 얼마나 자주 입력 및 삭제되는지 모를 경우 사용|입력 데이터의 주기와 양을 알고있는 경우 사용|
|5|캐시 성능이 linked list로 인해 저하 됨|해시 테이블 하나에 모든 데이터가 있으므로 비교적 캐시 성능 우수|
|6|저장 공간의 일부는 사용되지 않음|데이터가 입력되지 않아도 해시 테이블의 공간을 사용함|
|7|link를 위해 추가 공간 사용|추가 link를 사용하지 않음|
