###D1

Problem:
https://www.hackerrank.com/challenges/2d-array/problem?h_l=interview&playlist_slugs%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D=arrays

Solve:
- solve 너무 지저분해서 지움.

###D2

Problem:
https://www.hackerrank.com/challenges/two-strings/problem?h_l=interview&playlist_slugs%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D=dictionaries-hashmaps

Solve :
- solve 너무 지저분해서 지움.

###D3
git 레포에 코드 등록하는 방식으로 변경함.

###D4

Prob : 

https://www.hackerrank.com/challenges/mark-and-toys/problem?h_l=interview&playlist_slugs%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D=sorting
~~~
- maximize the number of toys he buys with this money. 
- determine the maximum number of gifts he can buy.
- Note :  Each toy can be purchased only once.

- goal of this prob is buying maximum number of toys
- buy cheapest one in toys;
- calculate remain money 

-> if we can buy onother cheapest toy, buy it again


1. buy cheapest one in toys;
	> sort the prices. 
	> pick smallest number
	
2. calculate remain money 
	> money = money - toy price
	
3. if we can buy onother cheapest toy, buy it again
	> loop
~~~
~~~
Array<Integer> toyPrices = new Array<>();
int money = 7;

public int maximumToyNum(Array<Integer> toyPrices, int money){
	int count = 0;
	Array<integer> sortedPrices = Collections.sort(toyPrices);

	for(int cheapestPrice : sortedPrices){
		if(money > cheapestPrice){
			money = money - cheapestPrice;
			count++;
		}else {
			break;
		}
	}

	return count;
}

Big O = logN

Merge Sort / quick sort 
~~~

###D5
Prob : https://www.hackerrank.com/challenges/minimum-swaps-2/problem?h_l=interview&playlist_slugs%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D=arrays

Solv : 
~~~
Integer array.
- Swap 2 elements
- Find minimum number of swap
- sort ascending order


swap - sort -> bubble sort
	> swap  higher value with lower value 
	> loop
	
swap - higher value with unsorted lowe value.

- check asecending order
	> if order is mismatch, pick firstone (swap source)
	> find swap target
		> unsorted values
			> pick smallest one
			> swap
			
	> loop
		> if value is swapped. check current value again.
- end if order complete
~~~
~~~
public int calcSwapCount(Array<Integer> list){
	int count = 0;
	int fisrtVal, secondVal = 0;
	for(int idx = 1; idx < list.length ; idx++){
		secondVal = list.get(idx);
		firstVal = list.get(idx-1);
		
		if(firstVal > secondVal ){
			int targetIdx = findSwapTargetIdx(list, sourceIdx);
			swap(list, idx, targetIdx);
			count++;
			idx--;
		}else {
			continue;
		}
	}
}


public int findSwapTargetIdx(Array<Integer> list, int sourceIdx){
	int fisrtVal, secondVal = 0;
	int minValue = list.get(sourceIdx+1);
	int minidx = sourceIdx;
	for(int idx = sourceIdx+1; idx < list.length; idx++){
		secondVal = list.get(idx);
		firstVal = list.get(idx-1);
		if(firstVal > secondVal ){
			if(minValue < secondVal){
				minValue = secondVal;
				minidx = idx;
			}
		}else{
			continue;
		}
	}
	return minidx;
}
~~~	

이번주 스터디 실전문제 입니다 스터디 전까지 다 풀어보시고 오세요!! 🙂


1. The function should return true if the value exists in the collection when we search starting 
   from the starting index.
   Do not use the built in Array.includes() function! (Optional)

Examples:
includes([1, 2, 3, 4], 4) // true
includes([1, 2, 3, 4], 14) // false
includes([], 14) // false
   

2. The returned value should be an array in the following format: [secondHighest, highest]
  The order of the numbers passed in could be any order.
  Do not use the build in sort() method! (Optional)

Examples:
console.log(twoHighest([1, 2, 10, 8])); // [8, 10]
console.log(twoHighest([6, 1, 9, 10, 4])); // [9,10]
console.log(twoHighest([4, 25, 3, 20, 19, 5])); // [20,25]
console.log(twoHighest([1, 2, 2])) // [2, 2];

3.https://leetcode.com/problems/search-insert-position/
4.https://leetcode.com/problems/reverse-words-in-a-string-iii/
5.https://leetcode.com/problems/permutations/ (medium)