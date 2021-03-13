#2020.02
## 2020.02.06 ~ 2020.02.13

1. The function should return true if the value exists in the collection when we search starting     from the starting index.    Do not use the built in Array.includes() function! (Optional)

Examples: includes([1, 2, 3, 4], 4) // true includes([1, 2, 3, 4], 14) // false includes([], 14) // false    
~~~
1. check value is in array
 > loop array
 > check value

~~~
~~~
boolean checkExist(Array<Integer> list, int target){
	for(int check : list){
		if(check == target)
			return true;
	}
	return false;
}
~~~

2. The returned value should be an array in the following format: [secondHighest, highest]   
The order of the numbers passed in could be any order.  
Do not use the build in sort() method! (Optional)
Examples: console.log(twoHighest([1, 2, 10, 8])); // [8, 10] console.log(twoHighest([6, 1, 9, 10, 4])); // [9,10] console.log(twoHighest([4, 25, 3, 20, 19, 5])); // [20,25] console.log(twoHighest([1, 2, 2])) // [2, 2];

~~~
1. sort array desc
2. return second, first value
~~~
~~~
public Array<Integer> findTwoHigh(Array<Integer> list){
	Array<Integer> result = new Array<Integer>();
	Collections.sort(list, DESC);
	result.add(list.get(0));
	result.add(list.get(1));
	
	return result;
}
~~~
3. https://leetcode.com/problems/search-insert-position/ 

Given a sorted array of distinct integers and a target value, 
return the index if the target is found.
If not, return the index where it would be if it were inserted in order.
~~~
1. input : sorted array. target value
2. return found target index
3. return position where it should be

1) loop array
2) compare current and target value
   target > cur -> loop
     >>> check largest case. return current idx+1
   else -> return current idx


3) to reduce time complex, loop should be some searching algorithm
~~~

4. https://leetcode.com/problems/reverse-words-in-a-string-iii/ 

Given a string, you need to reverse the order of characters in each word within a sentence while still preserving whitespace and initial word order.

~~~
1. split origin string with white space
2. reverse each substring
3. remake string.
~~~

5. https://leetcode.com/problems/permutations/ (medium)

Given an array nums of distinct integers, return all the possible permutations. You can return the answer in any order.
~~~
1. pick fisrt item in list
	> remove selected one.

	2. pick other item in remain list	
		> remove selected one.
	
		3.	recursive 2 until there is no item
	
4. pick next itme in list
	> loop 
~~~

# 2020.02.13 ~ 2020.02.20

1. Write a function firstOrLast(array) that takes in an array and returns either:
 the first element if there is an even number of elements in the array
 the last element if there is an odd number of elemetns in the array
You can assume the array contains at least one element.
Examples
// console.log(firstOrLast([‘a’, ‘b’, ‘c’, ‘d’])) // => ‘a’
// console.log(firstOrLast([‘Jenny’, ‘Mary’, ‘Mark’])) // => ‘Mark’
~~~
1. check number of element in array
2. divide by 2
3. if there is remain, return array.get(0);
    else return array.get(array.legnth());
~~~
2. Write a function mysticNumbers(max) that returns an array of numbers less than `max`.
Each number should be either divisible by 4 or 6, BUT NOT BOTH. The numbers
should be in reverse-sequential order.
Examples:
// console.log(mysticNumbers(25)) // => [ 20, 18, 16, 8, 6, 4 ]
// console.log(mysticNumbers(14)) // => [ 8, 6, 4 ]
~~~
1. make numbers array from max-1 to 0

2. for every number check the number is answer or not
	1)devide by 4
	2)devide by 6
	-> if 1 or 2 is true, add number to answer. 
	-> if 1 and 2 is true, skip number 
	-> if 1 and 2 is true, skip number

to reduce time complex , make number by multiplying 4 and 6 until value is less than mystic Number
~~~
3. https://leetcode.com/problems/count-the-number-of-consistent-strings/

You are given a string allowed consisting of distinct characters and an array of strings words. A string is consistent if all characters in the string appear in the string allowed.

Return the number of consistent strings in the array words.
~~~
String allowed -> distinct charaters
ArrayList<String> words

if all characters in the string words are in the allowed.
-> consistance (일관적) 


1. check each character of word is in allowed.
	if all character is allowed, consistance. -> count++
	
2. loop for every word. 
~~~
https://github.com/harion01/ReviewWiki/blob/master/src/main/java/Developify/CountNumberOfConsistent.java


4. https://leetcode.com/problems/reverse-vowels-of-a-string/
5. https://leetcode.com/problems/longest-substring-without-repeating-characters/description/ (편집됨) 
Given a string s, find the length of the longest substring without repeating characters.
~~~
1. check each character of string

	1.1. check substring have same character
		//> if same, clear substring 
		
		-> remake substring with current value;
			-> from next potision of previous same character to current character
			
	1.2. if there is no same character, append substring 
		1.2.1. check maximum length & update
~~~
https://github.com/harion01/ReviewWiki/blob/master/src/main/java/Developify/LongestSubstring.java


#2020.02
## 2020.02.21 ~ 2020.02.27
1. Write a function that accepts a string as an argument.
 The function should return a string with first words capitalized.
 Solve this problem by modifying the array in place.
// var str = ‘The coW weNt ovEr the moon’;
// console.log(capitalizer(str)); // => ‘The Cow Went Over The Moon’
~~~
1. split original str with white space (" ")
2. convert each word 
   -> loop every character
   -> for first character, convert to capital word
   -> for others, convert to small word
~~~

2. Write a function that accepts an array of numbers.
The function should return the number of times a number is in order.
A number is in order if it is less than the next number.
 // console.log(countInOrderNums([1, 2, 3, 4])); // => 3
 // console.log(countInOrderNums([3, 4, 4, 2, 3, 1])); // => 2
 // console.log(countInOrderNums([1])); // => 0
 // console.log(countInOrderNums([])); // => 0
~~~
1. pick two element. arr.get(n), arr.get(n+1)
2. if arr.get(n) +1 == arr.get(n+1)
       -> total count ++
~~~
3.https://leetcode.com/problems/merge-two-sorted-lists/
~~~
Merge two list with one sorted list.
1. select two item in each list
-> first list with index n (0->last)
-> second list with index k (0->last)

2. compare n and k element value.
-> lesser one placed to merged index
-> increase index number of placed element. (to avoid duplicate compare)

3. compare every element and make one merged list

edge case :
one or both input list is null
-> return other non-null list
-> if both list is null, return null
~~~
4.https://leetcode.com/problems/search-in-a-binary-search-tree/ 
~~~
find value and return root that node of binary tree

1. check value and move node.
1.1 if value is current node, return current node.
1.2 if value is smaller than current node value, it must located in left child node.
1.3 if value is larger than current node value,  it must located in right child node.
~~~

#2020.03
## 2020.03.01 ~ 2020.03.05
1. this function takes in one parameter (a string) and returns an object with the keys being the letters and the values being the count of the letter.

multipleLetterCount(“hello”); // {h:1, e: 1, l: 2, o:1}

multipleLetterCount(“person”); // {p:1, e: 1, r: 1, s:1, o:1, n:1}

1-2. Write a function called vowelCount that accepts a string and returns an object with each key being the vowel and the value being the number of times the vowel occurs in the string (the order of keys in the object does not matter).

vowelCount(‘incredible’);
 {i:2, e: 2}
vowelCount(‘awesome’);
 {a:1, e:2, o:1}

1-3.Write a function called removeVowels that accepts a string and returns an array of each character that is not a vowel (y should not count as a vowel for this function).
removeVowels(‘amazing’); // [“m”,“z”,“n”,“g”]
removeVowels(‘fun’); // [“f”,“n”]
removeVowels(‘silly’); // [“s”,“l”,“l”,“y”]

2.A Palindrome is a word, phrase, number, or other sequence of characters which reads the same backward or forward. This function should take in one parameter and returns true or false if it is a palindrome. 
As a bonus, allow your function to ignore whitespace and capitalization so that isPalindrome

// (‘a man a plan a canal Panama’) // returns true
isPalindrome(‘testing’); // false
isPalindrome(‘tacocat’); // true
isPalindrome(‘hannah’); // true
isPalindrome(‘robert’); // false


3.https://leetcode.com/problems/middle-of-the-linked-list/

Given a non-empty, singly linked list with head node head, return a middle node of linked list.

If there are two middle nodes, return the second middle node.

https://github.com/harion01/ReviewWiki/blob/master/src/main/java/Developify/middleLinkedList.java
~~~
1. Find end of linked list and count the number of node.
2. calculate position =  (node/2 + node%2)
3. return position node. 
~~~

4.https://leetcode.com/problems/palindrome-linked-list/

Given a singly linked list, determine if it is a palindrome.

https://github.com/harion01/ReviewWiki/blob/master/src/main/java/Developify/palindromeLinkedList.java
~~~
1. iterate from start to end. count size of list.
2. from start to middle, make word.
3. from middle to end, make reversed word.
4. compare 2,3 
~~~
~~~
Follow up: Could you do it in O(n) time and O(1) space?
time complex O(n) : try to solve problem within one loop
space complex O(1) : do not copy duplicate data

1. iterate from start to end. count size of list. calculate middle of list.
2. iterate from start to middle. 
3. from middle to end, reverse link. make 2 linked list.
4. compare two linked list.
~~~
5. https://leetcode.com/problems/kth-smallest-element-in-a-bst/description/

Given the root of a binary search tree, and an integer k, return the kth (1-indexed) smallest element in the tree.
~~~
1. traversal binary tree with post order. (left - right - middle )
2. nth printed element is the answer.

preorder :
print value with left->right->root order

3.1 count position
 -> if k is smaller than cur value : count++, keep traversal tree
 -> if k is same as cur value : count++, stop traversal tree
 -> if k is larger than cur value : stop traversal tree

~~~

#2020.03
## 2020.03.06 ~ 2020.03.13

1. Write a function called minMaxKeyInObject that accepts an object with numeric keys.
  The function should return an array with the following format: [lowestKey, highestKey]
  console.log(minMaxKeyInObject({ 2: ‘a’, 7: ‘b’, 1: ‘c’, 10: ‘d’, 4: ‘e’ }));  [1, 10]
  console.log(minMaxKeyInObject({ 1: ‘Elie’, 4: ‘Matt’, 2: ‘Tim’ }));  [1, 4]
~~~
1. check key value in object
2. find min, max value of key
3. make array and insert min, max
~~~
https://github.com/harion01/ReviewWiki/blob/master/src/main/java/Developify/minMaxKeyInObject.java

2. Write a function called totalCaps, which accepts an array of strings and returns the total number of capitals in each of the strings. 
  Do not convert the array into a string.
  console.log(totalCaps([“AwesomE”, “ThIngs”, “hAppEning”, “HerE”])) // 8
  console.log(totalCaps([“Elie”, “Matt”, “Tim”])) // 3
  console.log(totalCaps([“hello”, “world”])) // 0
~~~
1. for each string in array, check number of capital.
	1.1 check number of capital 
		-> compare capital word and target word.
		-> check askii number of character 
2. return total number of capital letter
~~~
https://github.com/harion01/ReviewWiki/blob/master/src/main/java/Developify/totalCaps.java

3. Write a function called findGreaterNumbers which accepts an array and returns the number of times a number is followed by a larger number.
 Note that the numbers don’t need to be next to each other in the array.
 Any pair where the second number comes later in the array and is also the larger number should count.
 console.log(findGreaterNumbers([1,2,3])) // 3 (2 > 1, 3 > 2, and 3 > 1)
 console.log(findGreaterNumbers([6,1,2,7])) // 4
 console.log(findGreaterNumbers([5,4,3,2,1])) // 0
 console.log(findGreaterNumbers([])) // 0
~~~
1. select one element in array. (loop)
2. check remain elements which located next in selected element. (loop)
~~~
https://github.com/harion01/ReviewWiki/blob/master/src/main/java/Developify/findGreaterNumbers.java

4. https://leetcode.com/problems/remove-nth-node-from-end-of-list/description/ 
~~~
1. from first to end, itrate and count list
2. calculate nth node from last
3. link n-1 th node to n+1 node
~~~
