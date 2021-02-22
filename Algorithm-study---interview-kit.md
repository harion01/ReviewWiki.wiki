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
