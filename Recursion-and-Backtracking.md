Concepts

* Recursion -  a method of solving a computational problem where the solution depends on solutions to smaller instances of the same problem. Recursion solves such recursive problems by using functions that call themselves from within their own code.

* Base condition - In a recursive function, the solution to the base case is provided and the solution of the bigger problem is expressed in terms of smaller problems. The role of the base condition is to stop a recursive function from executing endlessly – once a pre-specified base condition is met, the function knows it’s time to exit.

* Function Stack -  a call stack is a stack data structure that stores information about the active functions of a computer program that need to be called.

* Recursion Tree - Recursion tree method is used to solve recurrence relations. Generally, these recurrence relations follow the divide and conquer approach to solve a problem, for example T(n) = T(n-1) + T(n-2) + k, is a recurrence relation as problem size 'n' is dividing into problems of size n-1 and n-2. can be solved with recursion tree method.

## BackTracking - 


Backtracking can be thought of as a selective tree/graph traversal method. The tree is a way of representing some initial starting position (the parent node) and a final goal state (one of the leaves). Backtracking allows us to deal with situations in which a raw brute-force approach would explode into an impossible number of choices to consider. Backtracking is a sort of refined brute force. At each node, we eliminate choices that are obviously not possible and proceed to recursively check only those that have potential.

Initially, we start the backtracking from one possible option and if the problem is solved with that selected option then we return the solution else we backtrack and select another option from the remaining available options. There also might be a case where none of the options will give you the solution and hence we understand that backtracking won’t give any solution to that particular problem. We can also say that backtracking is a form of recursion. This is because the process of finding the solution from the various option available is repeated recursively until we don’t find the solution or we reach the final state. So we can conclude that backtracking at every step eliminates those choices that cannot give us the solution and proceeds to those choices that have the potential of taking us to the solution.

In recursion, the function calls itself until it reaches a base case. In backtracking, we use recursion to explore all the possibilities until we get the best result for the problem.

**The most important and starting point of backtracking problem is creating decision tree. For each value we create branches of possible solutions.**

#### Types

* Tail Recursion
The recursive call statement is last statement of the function.

* Head Recursion
The recursive call statement is first statement of the function.

* Tree Recursion

One function can lead to more than 1 recursion call.

* Multiple Recursion call

in 1 function call we have more than 1 recursion call. It results in exponential time complexity. If 2 recursion calls -> Math.pow(2, n)

* Nested Recursion

* Indirect Recursion

## Two ways of writing Recursive function.

* Parameterised

```java
// To avoid saving the sum in global variable during recursive function call.
// It can be passed as parameter.
int f(n, sum) 
```

* Functional

If we have to return the solution instead of just printing them.
```java
if (n == 0) {
    return 0;
}
f(n) = n + f(n - 1);
```

### Sub-sequences - Which follows an order of the parent array

Two types -

* contiguous - Sub-Array can only be contiguous 
* non contiguous 

For array [3,1,2]

[3], [2], [1], [3,1], [1,2] are contiguous sub-sequences

[3,2] is a non contiguous sub-sequence

[2,3] is not a valid sub-sequence as order has not been maintained

Q -> Print all sub-sequences

```java
public static void main(String[] args) {
	List<Integer> originalList = new ArrayList<>();
	originalList.add(3);
	originalList.add(1);
	originalList.add(2);
	printSubsequences(0, originalList, new ArrayList<>());
}

/**
 * All subsequences are like branching by either picking or not picking an item as we go 
 * 
 * @param start
 * @param originalList
 * @param tempList
 */
public static void printSubsequences(int start, List<Integer> originalList, List<Integer> tempList) {
	if (start >= originalList.size()) {
		System.out.println(tempList.toString());
		return;
	}
	// take or pick the particular index in the subsequence
	tempList.add(originalList.get(start));
	printSubsequences(start + 1, originalList, tempList);
	
	// don't take or pick the particular index in the subsequence
	tempList.remove(tempList.size() - 1);
	printSubsequences(start + 1, originalList, tempList);
}
```

Modified Question? - Print only 1 subsequence where sum is equal to k.

**Whenever we need just 1 answer we can modify base case to return the answer or true. We proceed if return is null or false.**


Modified Question? - Print count of subsequences where sum is equal to k.

**Whenever we need the count, just change the structure**
```java
static int function() {
  base case;
    return 1; -- If Condition Satisfies
  else
    return 0; -- If Condition is not Satisfied
  // for 2 branches 
  l = function();
  r = function();
  return l + r;
  
  // for multiple branches
  s = 0;
  for (i -> n) {
    s+= function();
  }
  return s;
}
```

## Problems

### Subsets

Given an integer array nums of unique elements, return all possible 
subsets
 (the power set).

The solution set must not contain duplicate subsets. Return the solution in any order.
```
Input: nums = [1,2,3]
Output: [[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]
```

```java
class Solution {
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();

        getSubsets(nums, 0, new ArrayList<>(), result);

        return result;
    }

    private void getSubsets(int ar[], int i, List<Integer> newList, List<List<Integer>> result) {
        if (i >= ar.length) {
            result.add(new ArrayList<>(newList));
            return;
        }
        newList.add(ar[i]);
        getSubsets(ar, i + 1, newList, result);

        newList.remove(newList.size() - 1);
        getSubsets(ar, i + 1, newList, result);
    }
}
```

### Combination Sum

Given an array of distinct integers candidates and a target integer target, return a list of all unique combinations of candidates where the chosen numbers sum to target. You may return the combinations in any order.

The same number may be chosen from candidates an unlimited number of times. Two combinations are unique if the 
frequency
 of at least one of the chosen numbers is different.

The test cases are generated such that the number of unique combinations that sum up to target is less than 150 combinations for the given input.

```
Input: candidates = [2,3,6,7], target = 7
Output: [[2,2,3],[7]]
Explanation:
2 and 3 are candidates, and 2 + 2 + 3 = 7. Note that 2 can be used multiple times.
7 is a candidate, and 7 = 7.
These are the only two combinations.
```

```java
class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        List<List<Integer>> result = new ArrayList<>();
        findCombinations(0, 0, target, candidates, new ArrayList<>(), result);
        return result;
    }

    private void findCombinations(int i, int total, int target, int[] candidates, List<Integer> tempList,
                             List<List<Integer>> result) {
        if (total == target) {
            result.add(new ArrayList<>(tempList));
            return;
        }
        if (total > target || i >= candidates.length) {
            return;
        }
        tempList.add(candidates[i]);
        findCombinations(i, total + candidates[i], target, candidates, tempList, result);

        tempList.remove(tempList.size() - 1);
        findCombinations(i + 1, total, target, candidates, tempList, result);
    }
}
```

### Permutations

Given an array nums of distinct integers, return all the possible permutations. You can return the answer in any order.

```
Input: candidates = [2,3,6,7], target = 7
Output: [[2,2,3],[7]]
Explanation:
2 and 3 are candidates, and 2 + 2 + 3 = 7. Note that 2 can be used multiple times.
7 is a candidate, and 7 = 7.
These are the only two combinations.
```

### Subsets II

Given an integer array nums that may contain duplicates, return all possible 
subsets (the power set).

The solution set must not contain duplicate subsets. Return the solution in any order.
```
Input: nums = [1,2,2]
Output: [[],[1],[1,2],[1,2,2],[2],[2,2]]
```

```java
class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        List<List<Integer>> subsets = new ArrayList<>();
        Arrays.sort(nums);
        getSubsets(0, nums, new ArrayList<>(), subsets);
        return subsets;
    }


    void getSubsets(int start, int[] originalArray, List<Integer> tempList, List<List<Integer>> answer) {
        answer.add(new ArrayList<>(tempList));
        for (int i = start; i < originalArray.length; i++) {

            // Do not pick if the elements are same
            if (i > start && originalArray[i] == originalArray[i - 1]) {
                continue;
            }
            tempList.add(originalArray[i]);
            getSubsets(i + 1, originalArray, tempList, answer);
            tempList.remove(tempList.size() - 1);
        }
    }
}
```
### Combination Sum II

Given a collection of candidate numbers (candidates) and a target number (target), find all unique combinations in candidates where the candidate numbers sum to target.

Each number in candidates may only be used once in the combination.

Note: The solution set must not contain duplicate combinations.

```
Input: candidates = [10,1,2,7,6,1,5], target = 8
Output: 
[
[1,1,6],
[1,2,5],
[1,7],
[2,6]
]
```

```java
class Solution {
    
    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        List<List<Integer>> ans = new ArrayList<>();
        Arrays.sort(candidates);
        findCombinations(0, candidates, target, ans, new ArrayList<>());
        return ans;
    }


    private void findCombinations(int ind, int[] arr, int target, List<List<Integer>> ans, List<Integer> ds) {
        if(target == 0) {
            ans.add(new ArrayList<>(ds));
            return;
        }

        for(int i = ind; i < arr.length;i++) {
            if(i > ind && arr[i] == arr[i-1]) continue;
            if(arr[i]>target) break;

            ds.add(arr[i]);
            findCombinations(i+1, arr, target - arr[i], ans, ds);
            ds.remove(ds.size() - 1);
        }
    }
}
```

### Word Search

Given an m x n grid of characters board and a string word, return true if word exists in the grid.

The word can be constructed from letters of sequentially adjacent cells, where adjacent cells are horizontally or vertically neighboring. The same letter cell may not be used more than once.

```
Input: board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "ABCCED"
Output: true
```
![sample](https://assets.leetcode.com/uploads/2020/11/04/word2.jpg)

### [Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/)
### [Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)
### [N Queens](https://leetcode.com/problems/n-queens/)