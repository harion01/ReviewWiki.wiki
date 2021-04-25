# Introduction
Tree는 Array, linked list, stack, queue같은 선형 구조가 아닌 계층적 구조를 가진다.  
<img width="213" alt="tree" src="https://user-images.githubusercontent.com/9984967/115985755-44312800-a5e8-11eb-963e-dd2ef07f2cf0.PNG">  
Node : Tree의 값 및 연결된 node의 링크 주소를 가진 element  
Child : 특정 Node의 하위에 연결된 Node들을 해당 Node의 child node라 한다.  
Parent : 특정 Node의 상위 Node를 parent node라 한다.  
Root : Tree의 최상단 node  
Leaves : Tree의 최하단 node들  
Binary tree : 모든 노드가 2개 이하의 child를 가진 tree 구조  

> 계층적 구조를 제공 -> 정렬된 데이터 구조  
> 데이터 검색을 효율적으로 할 수 있음  
> 데이터를 비주얼 화 하기 유용함  
> 라우팅 알고리즘 사용 가능  
> multi-stage decision making  
  
# Binary tree 특징
## Binary tree에서 Level 'n'의 최대 노드의 수는 2^n 이다.  
> Binary tree는 한 개의 node가 최대 2개의 node를 가질 수 있다.  
> root를 level 0이라 할 때, level 1의 node 개수는 2 = 2^1 , level 2의 node 개수는 4 = 2^2  
> 이런 식으로 1개의 node 당 2개씩 node가 추가 될 수 있으므로 level n이 가능한 최대 노드의 수는 2^n 이다.  
  
## 높이가 h인 binary tree의 최대 node 개수는 2^h-1개 이다.  
> 높이는 root에서 leave까지의 level 수 이다. root만 있을 경우 높이는 1  
> 높이 2인 tree는 최대 root와 2개의 node가 존재하며 2^2-1 = 3  
> 높이 3인 tree는 최대 root - 2node -4node가 존재하며 2^3-1 = 7  
> 이런 식으로 n의 높이를 가지는 binary tree의 경우 최대 node의 수는 2^n -1 이 된다.  
  
## n node의 binary tree는 최대 Log2(N+1)의 높이를 가진다.  
> 2번째 공식은 level에 대한 node의 수를 구한것이다.  이 공식은 2번째 공식의 역순이다.  
  
## L개의 leave를 가진 binary tree는 최소 |log2L | +1 의 높이를 가진다.  
> 1번째 공식에 의해 L <= 2^(h-1)  h = 높이 성립.  
> h = |Llog2L| +1  
  
## Binary tree에서 모든 노드가 0혹은 2개의 child node를 가질 경우, leaf node의 개수는 항상 child가 2개인 node의 수보다 1 많다.  
> child가 0인 node = leaf node.  그 외의 node = 2 child.   
> No. of leaf nodes (L) i.e. total elements present athe bottom of tree =   
> 2 ^ h (h is height of tree)  
> No. of internal nodes = {total no. of nodes} - {leaf nodes} =   
> { 2 ^ (h + 1) - 1 } - {2 ^ h} = 2 ^ h (2-1) - 1 = 2 ^ (h) - 1  
> So , L = 2 ^ (h)  
>      T = 2 ^ (h) - 1  
> Therefore L = T + 1  

# Tree의 종류
## Full binary tree
> 모든 노드가 0혹은 2개의 child를 가지는 tree  
<img width="203" alt="full_binary" src="https://user-images.githubusercontent.com/9984967/115988156-5c5a7480-a5f3-11eb-9420-bba10b0aa09b.PNG">  


## complete binary tree
> 마지막 leave를 제외한 모든 node가 child를 2개씩 가진 tree  
<img width="173" alt="complete" src="https://user-images.githubusercontent.com/9984967/115988175-654b4600-a5f3-11eb-9351-083a34bb0ed5.PNG">  


## perfect binary tree 
> 마지막 leave가 모두 같은 level에 위치하고, leave를 제외한 모든 node가 child를 2개씩 가지는 tree  
<img width="158" alt="perfect" src="https://user-images.githubusercontent.com/9984967/115988164-60869200-a5f3-11eb-8fbe-1574f3e2ca98.PNG">  


## Balanced binary tree  
> n이 노드의 개수일 때, tree의 높이가 O(logn)일 경우 balanced tree이다. AVL, red-black tree는 balanced tree를 유지하는 자료구조이다.  
> Balanced tree는 insert / delete 시 O(logN)을 유지하므로 성능을 보장 할 수 있다.  

## degenerate tree (stick)
> leaf를 제외한 모든 node가 1개의 child만 가지는 tree. linked list와 동일한 성능을 가진다.  
