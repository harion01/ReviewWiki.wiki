


# Sorting 
* 주어진 배열 혹은 데이터 리스트를 비교 연산을 기준으로 재 정렬 하는 작업

# 용어 정리
## in-place sorting
* 정렬 과정에서 고정된 외부 공간만을 사용 함. 주어진 원본 리스트의 순서를 바꿔서 정렬을 수행 함.
* Selection, Insersion -> in-place sorting.  Merge sort - in-place 아님

## Internal / External sorting
* 메모리에 모든 데이터를 적재 하여 소팅을 진행 -> internal 
* 메모리 외에 하드 디스크등 외부 공간에 데이터를 저장해가면서 소팅 진행 -> external (주로 대용량 데이터)

# Stablity
* Key - value pair 데이터를 정렬 할 때, 키값에 중복이 있을 경우 고려해야 함.

## What is it?
* 동일한 키를 가지는 오브젝트 입력된 순서 그대로 정렬 된 출력을 유지할 때 stable이라 한다. (key가 동일하니 위치가 바뀌지 않는것)
* 비공식적으로, stability는 정렬 후 연관된 데이터끼리 인접하게 위치시킨다.
* 동일한 키의 오브젝트를 구분 할 필요가 없는 경우 (key 자체가 데이터 인 경우) , 모든 key가 다른 경우 stability는 고려 할 필요 없다.

## stable sorting algorithm
* 일부 정렬 알고리즘은 기본 구현 개념부터 stable을 보장 함. 
* merge sort의 경우, devide 과정에서 기존 index가 변하지 않고, conquer단계에서 인접 element와 swap하는 case가 없으므로 stable이 보장된다.
* quick sort의 경우, pivot 위치에 따라 swap되기 때문에, 기존 index가 변할 수 있으므로 stable이 보장되지 않는다.
  -> 구현에 따라 stable을 보장되게 바꿀 수 있다.
  

|Algorithm|Time complex (Worst)|
|------|---|
|Selection sort|O(n^2)|
|Bubble sort|O(n^2)|
|Insersion sort|O(n^2)|
|Heap sort|O(n log(n))|
|Quick sort|O(n^2)|
|Merge Sort|O(n log(n))|
