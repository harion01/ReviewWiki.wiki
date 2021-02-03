###D1

Problem:
https://www.hackerrank.com/challenges/2d-array/problem?h_l=interview&playlist_slugs%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D=arrays

Solve:
- To solve problem

1. generate every combinations of hourglass
	> point center of hourglass 
		> check enough space of upside and downside
			> check enough space of left side and right side
		
2. sum value of hourglass

3. check maximum value


{
Array< Array<Integer>> input;
		x			y
		
public Integer makeHourGlass(Array< Array<Integer>> input, int x, int y) throw Exception{
	Integer sum = null;
	int checkPoint = 0;
	
	try{
	checkPoint = input.get(x).get(y);
	sum = sum+checkPoint;
	checkPoint = input.get(x-1).get(y);
	sum = sum+checkPoint;
	checkPoint = input.get(x-1).get(y-1);
	sum = sum+checkPoint;
	checkPoint = input.get(x-1).get(y+1);
	sum = sum+checkPoint;
	checkPoint = input.get(x+1).get(y);
	sum = sum+checkPoint;
	checkPoint = input.get(x+1).get(y-1);
	sum = sum+checkPoint;
	checkPoint = input.get(x+1).get(y+1);
	sum = sum+checkPoint;

	} catch(Excetption ex){
		throws new Exception("check fail");
	}
	
	return sum;
}

public static void main(String args[]){
	Array< Array<Integer>> input;
	int maxSum = Integer.RowLimit;
	Integer sum = null;

	for(int x = 0 ; x < input.size(); x++){
		Array<integer> yside = input.get(x);
		for(int y = 0; x < ysize.size(); y++){
			sum = makeHourGlass(input, x, y);
			if(sum != null ){
				if(maxSum < sum ){
					maxSum = sum;
				}
			}
		}
	}	
}
}

###D2

Problem:
https://www.hackerrank.com/challenges/two-strings/problem?h_l=interview&playlist_slugs%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D=dictionaries-hashmaps

Solve :

public String isSharedSubstringExist(Stirng a, String b){
	Array<String> charArrA = a.toArray();
	Array<String> charArrB = b.toArray();
	
	for(char src : charArrA){
		for(char trg : charArrB){
			if(src.equal(trg)){
				return "YES";
			}
		}
	}
	
	return "NO";
}

-> big(O) = n^2 



public String isSharedSubstringExist(Stirng a, String b){
	Array<String> charArrA = a.toArray();
	Array<String> charArrB = b.toArray();
	
	HashSet<String> setA = new HashSet<String>();
	HashSet<String> setB = new HashSet<String>();
	
	for(char src : charArrA){
		setA.add(src);
	}
	
	for(char trg : charArrB){
		setB.add(trg);
	}
	
	for(char src: setA.values()){
		if(setB.contains(src)){
			return "YES"
		}
	}
	
	return "NO";
}
-> big(O) = nlogn
