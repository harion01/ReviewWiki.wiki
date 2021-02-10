#2020.02
## first week

1. The function should return true if the value exists in the collection when we search starting     from the starting index.    Do not use the built in Array.includes() function! (Optional)

Examples: includes([1, 2, 3, 4], 4) // true includes([1, 2, 3, 4], 14) // false includes([], 14) // false    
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

3. https://leetcode.com/problems/search-insert-position/ 

4. https://leetcode.com/problems/reverse-words-in-a-string-iii/ 

5. https://leetcode.com/problems/permutations/ (medium)