# Hash - overview
전화번호부를 구현한다고 가정 할 때, 사람 이름 및 그 사람의 전화번호 등을 저장하는 구조가 필요하다.
이런 key - value 형태의 저장하기 좋은 자료 구조로는 hashing 방식이 있다.

- element에 접근하기 위해 hash 함수가 적용 된 key값을 사용하는 map 구조. 
- 데이터 검색 시간복잡도는 평균적으로 O(1), 최악의 경우 O(n)

- Hash 함수 : key 값을 작은 사이즈의 integer로 변경한다. 전화번호부의 경우, 이름을 특정 integer로 변경 한다. 변경된 integer값은 hash table의 index로 사용된다.
좋은 hash 함수는 계산이 효율적이며, key로 생성한 integer값이 고르게 분산 되어 hash table에 데이터가 고르게 저장된다.

- Hash table : 

- hash 함수의 효율에 따라 mapping 효율이 결정 됨

ex) x%10 hash 함수를 사용하는 hash map 예제
![100](https://user-images.githubusercontent.com/9984967/110471658-bbd1f300-811f-11eb-8f3f-4ee5c153fe2e.png)


