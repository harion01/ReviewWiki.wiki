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