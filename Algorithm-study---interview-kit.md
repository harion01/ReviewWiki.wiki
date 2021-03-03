# Dictionary and Hash
## Theory
--Hash implementation
--collision control

## Practice
1. https://www.hackerrank.com/challenges/ctci-ransom-note/problem?h_l=interview&playlist_slugs%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D=dictionaries-hashmaps

code : 
https://github.com/harion01/ReviewWiki/blob/master/src/main/java/DailyCoding/HackerRank/RansomNote.java
~~~
1) The words in his note are case-sensitive 
2) must use only whole words available in the magazine. 
	-> cannot use substrings
	-> cannot concatenation to create the words he needs.


input : magazine / note	

1. make hash map to save magazine word
2. check every word in note 
	
	2.1 Same word in note / magazine case.
		-> check number of same word.
			-> key : word. value : count
			-> saveWord : add word. value++
			-> useWord: find word. value --

~~~

			
2. https://www.hackerrank.com/challenges/two-strings/problem?h_l=interview&playlist_slugs%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D=dictionaries-hashmaps

code : https://github.com/harion01/ReviewWiki/blob/master/src/main/java/DailyCoding/HackerRank/TwoString.java
~~~
2 String. 
check they share a common substring or not.
substring can be one charater

1. split string as a chractor
2. compare each charactor of two string.
	-> use for loop twice : O(n^2)
	-> make one string as hash set and use it : O(n)
~~~
3. https://www.hackerrank.com/challenges/count-triplets-1/problem?h_l=interview&playlist_slugs%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D=dictionaries-hashmaps

code : https://github.com/harion01/ReviewWiki/blob/master/src/main/java/DailyCoding/HackerRank/Triplet.java

~~~
given array.

check the array has 3 element set with geometric progression
return the number of set

1. check rules of geometric progression with given ratio n
	> the number is increase with common ratio
	> n -> n*n -> n*n*n -> ...
	
1) sort array.

2) find key value of multiplying ratio
	>>  key value : 1, ratio*1, ratio*ratio, ratio*ratio*ratio ... until value is less than max nubmer
	>> check key value ans number of array is match -> save index of number
	
	hash map struct : 
	key : key value 
	value : original index of number

-> no need to make geoMap. just make distinct number map.


2) make distinct number hash map.
		key : number
		value : count of number


3) make combinations of geomatric combination 
	3.1. check geomatric 3 continous combination (triplet) is exist in numCount map
		3.1.1. loop for searching contionouse geomatirc
			start : n = 0
			end : ratio ^ n+2 < max number of array
			increase : n++;
			
		3.1.2. check geo number is in hash
			 ratio ^ n , ratio^n+1 , ratio^n+2 (math.pow in java)
				
		3.1.3 count combination of triplet
			-> first index count * second index count * third index count = combination count.
	
		
	3.2 sum total available count of 3.1.3
	
4) return 3.2
~~~
~~~
reduce time complex:
1) sort array 
	-> we don't need fully sorted array. we just need max value for 3.1.1
	
2) make distinct hash map
	-> while distinct array, we can get max value.

3) check geo number -> reuse previous number and search result.
	1. get initial first, second, third value (ratio^0, ratio^1, ratio^2)
	2. check first, second, third value is contains in distinct map.
	3. calculate next geo value. 
		-> check next geo value is less than max value. if value is larger, break loop.
	4. shift first, second, third value.
		-> loop 1~4
~~~
~~~
1. 원본 array에서 중복을 제거. 같은 수의 갯수를 기록하여 hash map에 저장. 
	-> (key : 숫자 , value : 동일한 숫자의 개수)
	-> 이 과정에서 이후 사용하기 위한 최대 값을 저장

2. ratio를 이용하여 geometric progression을 만족하는 3개 수의 조합을 생성
	-> hash map의 key 에서 1개 선택
	-> key / r   , key * r의 값을 찾음
	-> 모든 hash key에 대해 반복
	
3. 2로 생성한 조합을 1의 hash map에서 찾은 후 각 element의 조합 가능한 개수를 계산
	-> 1 번쨰, 2번째, 3번째 element의 수를 구함
		-> 1번째가 가능한 item의 수 * 2번쨰가 가능한 item의 수 * 3번째가 가능한 item의 수
		
	ratio가 1일 경우 
	-> 1번째, 2번째, 3번째의 item개수를 공유하므로 단순 곱셈으로 경우의 수를 구할 수 없음.
	-> 특정 수에 동일한 값을 가지는 element 내에서  nCr을 구하는 case
		-> nCr 수식 = n! / (n-r)!

Exception : 
1) ratio 1 case 
have to check count also.
~~~
# Sorting
## Theory
--sort implementation
--bubble sort
--merge or quick sort
 -> why time complex is different?
## Practice

1. https://www.hackerrank.com/challenges/mark-and-toys/problem?h_l=interview&playlist_slugs%5B%5D%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D%5B%5D=sorting

2. https://www.hackerrank.com/challenges/ctci-comparator-sorting/problem?h_r=internal-search

3. https://www.hackerrank.com/challenges/ctci-merge-sort/problem?h_l=interview&playlist_slugs%5B%5D%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D%5B%5D=sorting


# Search
## Theory
--linear search
--binary search
-> why time complex different?

## Practice

1. https://www.hackerrank.com/challenges/ctci-ice-cream-parlor/problem?h_l=interview&playlist_slugs%5B%5D%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D%5B%5D=search

2. https://www.hackerrank.com/challenges/pairs/problem?h_l=interview&playlist_slugs%5B%5D%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D%5B%5D=search

3. https://www.hackerrank.com/challenges/maximum-subarray-sum/problem?h_l=interview&playlist_slugs%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D=search

# Math
## Theory
### permutation & combination 

https://www.javatpoint.com/permutation-and-combination-in-java

https://howtolivelikehuman.tistory.com/65

https://www.youtube.com/watch?v=MjW10t9ppok
