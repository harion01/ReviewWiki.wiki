# Dictionary and Hash
## Theory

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
Exception : 
1) ratio 1 case 
have to check count also.
~~~
# Sorting
## Theory

## Practice

1. https://www.hackerrank.com/challenges/mark-and-toys/problem?h_l=interview&playlist_slugs%5B%5D%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D%5B%5D=sorting

2. https://www.hackerrank.com/challenges/ctci-comparator-sorting/problem?h_r=internal-search

3. https://www.hackerrank.com/challenges/ctci-merge-sort/problem?h_l=interview&playlist_slugs%5B%5D%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D%5B%5D=sorting


# Search
## Theory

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
