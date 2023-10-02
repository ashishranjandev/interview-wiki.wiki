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
#### Decision Tree

```mermaid
graph TD
      R[.]-->|1|RL[1]
      R[.]-->|Empty|RR[Empty]

      RL-->|2|RLL[1,2]
      RL-->|Empty|RLR[1]

      RLL-->|3|RLLL[1,2,3]
      RLL-->|Empty|RLLR[1,2]

      RLR-->|3|RLRL[1,3]
      RLR-->|Empty|RLRR[1]


      RR-->|2|RRL[2]
      RR-->|Empty|RRR[Empty]

      RRL-->|3|RRLL[2,3]
      RRL-->|Empty|RRLR[2]

      RRR-->|3|RRRL[3]
      RRR-->|Empty|RRRR[Empty]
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


```mermaid
graph TD
      R[.]-->|1|RL[2]
      R[.]-->|Not add 2 at all|RR[Empty]

      RL-->|2|RLL[2,2]
      RL-->|Empty|RLR[2]

      RLL-->|3|RLLL[2,2,2]
      RLL-->|Empty|RLLR[2,2]

      RLLR-->|3|RLLRL[2,2,3]
      RLLR-->|Empty|RLLRR[2,2]

      RLR-->|3|RLRL[2,3]
      RLR-->|Empty|RLRR[2]


      RR-->|3|RRL[3]
      RR-->|Not add 3 at all|RRR[Empty]

      RRR-->|Add 3|RRRL[3]
      RRR-->|Empty|RRRR[Empty]

      RRRR-->|7|RRRRL[7]
      RRRR-->|Not add 7 at all|RRRRR[Empty]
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

Naive approach is to go to every element and make 2 decision branches.
* To include the current value
* Not include the current value


```mermaid
graph TD
      R[.]-->|1|RL[1]
      R[.]-->|EMPTY|RR[EMPTY]
      RL[1]-->|2|RLL[1,2]

      RLL[1,2]-->|2|RLLL[1,2,2]

      RL[1]-->|EMPTY|RLR[1]

      RLR[1]-->|EMPTY|RLRL[1]
      RLR[1]-->|2|RLRR[1,2]
      RLL[1,2]-->|EMPTY|RLLR[1,2]

      RLLR-->Message[We got Duplicate]
      RLRR-->Message[We got Duplicate]
```
Proper approach is to go to every element and make 2 decision branches.
* To include the current value
* Not include the current value

We need to sort the array in order to get the view of duplicates.
Since overall time complexity is  - n * 2^n. Additional O(n log n) is not significant.

If the current element is same as previous element we should skip it to avoid duplicates.
So if 1st 2 is picked, 2nd 2 will also be picked.
However if the 1st 2 is skipped the 2nd 2 will also be skipped.

```mermaid
graph TD
      O[.]-->|1|OL[1]
      O[.]-->|EMPTY|OR[EMPTY]
      OL[1]-->|2|OLL[1,2]

      OLL[1,2]-->|2|OLLL[1,2,2]

      OL[1]-->|EMPTY|OLR[1]

      OLR[1]-->|EMPTY|OLRL[1]
      OLR[1]-->|"3<br>Both 2 will be skipped"|OLRR[1,3]
      OLL[1,2]-->|EMPTY|OLLR[1,2]

      OLLL[1,2,2]-->|3|OLLLL[1,2,2,3]
      OLLL[1,2,2]-->|EMPTY|OLLLR[1,2,2]

      OLLR[1,2]-->|3|OLLRL[1,2,3]
      OLLR[1,2]-->|EMPTY|OLLRR[1,2]

      OR[EMPTY]-->|2|ORL[2]
      OR[EMPTY]-->|EMPTY|ORR[EMPTY]

      ORL[2]-->|2|ORLL[2,2]
      ORL[2]-->|EMPTY|ORLR[2]
      ORR[EMPTY]-->|"3<br>Both 2 will be skipped"|ORRL["3"]
      ORR[EMPTY]-->|EMPTY|ORRR["EMPTY"]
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

We need to apply the same logic as Subsets with Duplicates.
We will sort the input array and <br/> when the adjacent numbers are same .. skip them.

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

The word can be constructed from letters of sequentially adjacent cells, where adjacent cells are horizontally or vertically neighbouring. The same letter cell may not be used more than once.

```
Input: board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "ABCCED"
Output: true
```
![sample](https://assets.leetcode.com/uploads/2020/11/04/word2.jpg)

We need to do to **recursive backtracking** or **DFS**.<br/>

If we are out of characters in word .. we have an answer.

For every character let us look at their neighbours to find if we can get the next character of word.
* Do word exist in row - 1, col
* Do word exist in row + 1, col
* Do word exist in row, col - 1
* Do word exist in row, col + 1

We need to skip  .. neighbours where 
* row < 0
* column < 0
* character in [row][column] is not equal to the character in word
* we have already visited the row column - Need a Set to keep track.

```java
public boolean exist(char[][] board, String word) {
        Set<BoardPosition> boardPositionSet = new HashSet<>();
        for (int row = 0; row < board.length; row++) {
            for (int col = 0; col < board[0].length; col++) {
                if (wordExists(row, col, 0, boardPositionSet, board, word.toCharArray())) {
                    return true;
                }
            }
        }
        return wordExists(0,0, 0, boardPositionSet, board, word.toCharArray());
    }

    public boolean wordExists(int row, int column, int indexInWord, Set<BoardPosition> boardPositionSet,
                              char[][] board, char[] word) {
        if (indexInWord >= word.length) {
            return true;
        }
        if (row < 0
                || column < 0
                || row >= board.length
                || column >= board[0].length
                || board[row][column] != word[indexInWord]
                || boardPositionSet.contains(new BoardPosition(row, column))) {
            return  false;
        }
        boardPositionSet.add(new BoardPosition(row, column));
        boolean response = wordExists(row + 1, column, indexInWord + 1, boardPositionSet, board, word)
                            || wordExists(row - 1, column, indexInWord + 1, boardPositionSet, board, word)
                            || wordExists(row, column + 1, indexInWord + 1, boardPositionSet, board, word)
                            || wordExists(row, column - 1, indexInWord + 1, boardPositionSet, board, word);
        boardPositionSet.remove(new BoardPosition(row, column));
        return response;
    }

    class BoardPosition {
        int rowNum;
        int colNum;

        BoardPosition(int rowNum, int colNum) {
            this.rowNum = rowNum;
            this.colNum = colNum;
        }

        @Override public boolean equals(Object o) {
            if (this == o) return true;
            if (o == null || getClass() != o.getClass()) return false;
            BoardPosition that = (BoardPosition) o;
            return rowNum == that.rowNum && colNum == that.colNum;
        }

        @Override public int hashCode() {
            return Objects.hash(rowNum, colNum);
        }
    }
```

### [Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/)

Given a string s, partition s such that every 
substring
 of the partition is a 
palindrome
. Return all possible palindrome partitioning of s.

```
Input: s = "aab"
Output: [["a","a","b"],["aa","b"]]
```

```
Input: s = "a"
Output: [["a"]]
```

We would partition it in every way possible.
We would check if the list is partitioned and if partitioned we would add it to the answer.

Decision Tree

```mermaid
graph TD
      O[aab]-->A[a]
      O[aab]-->AA[aa]
      O[aab]-->AAB[<s>X aab X<s>]
      
      A[a]-->A,A[a]
      A[a]-->A,AB[<s>X ab X</s>]

      AA[aa]-->AA,B[b]

      A,A[a]-->A,A,A[b]
```

```java
    public List<List<String>> partition(String s) {
        List<List<String>> answerArray = new ArrayList<>();
        getPartitions(s, 0, new ArrayList<>(), answerArray);
        return answerArray;
    }

    public void getPartitions(String s, int i, List<String> tempList, List<List<String>> answer) {
        if (i >= s.length()) {
            answer.add(new ArrayList<>(tempList));
        }
        for (int j = i; j < s.length(); j++) {
            if (isPalindrome(i, j, s)) {
                tempList.add(s.substring(i, j + 1));
                getPartitions(s, j + 1, tempList, answer);
                tempList.remove(tempList.size() - 1);
            }
        }
    }

    public static boolean isPalindrome(int i, int j, String A) {
        if (i >= j) {
            return true;
        }

        if (A.charAt(i) != A.charAt(j)) {
            return false;
        }
        return isPalindrome(i + 1, j - 1, A);
    }
```

### [Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)

Given a string containing digits from 2-9 inclusive, return all possible letter combinations that the number could represent. Return the answer in any order.

A mapping of digits to letters (just like on the telephone buttons) is given below. Note that 1 does not map to any letters.

![sample](https://assets.leetcode.com/uploads/2022/03/15/1200px-telephone-keypad2svg.png)

```
Input: digits = "23"
Output: ["ad","ae","af","bd","be","bf","cd","ce","cf"]
```
```
Input: digits = "2"
Output: ["a","b","c"]
```
Let see the decision tree

```mermaid
graph TD
      O[.]-->|2|A[a]
      O[.]-->|2|B[b]
      O[.]-->|2|C[c]

      A[a]-->|3|AD[d]
      A[a]-->|3|AE[e]
      A[a]-->|3|AF[f]

      B[b]-->|3|BD[d]
      B[b]-->|3|BE[e]
      B[b]-->|3|BF[f]
      
      C[c]-->|3|CD[d]
      C[c]-->|3|CE[e]
      C[c]-->|3|CF[f]

      O ~~~|"Input Numbers:<br>2 3"| O
      O ~~~|"2 - a,b,c <br> 3 - d,e,f"| O
```

Time Complexity - **O(4^n)**

```java
public List<String> letterCombinations(String digits) {
        if("".equals(digits)) {
            return new ArrayList<>(0);
        }

        List<String> answer = new ArrayList<>();
        Map<Character, String> values = new HashMap<>();
        values.put('2', "abc");
        values.put('3', "def");
        values.put('4', "ghi");
        values.put('5', "jkl");
        values.put('6', "mno");
        values.put('7', "pqrs");
        values.put('8', "tuv");
        values.put('9', "wxyz");

        getLetterCombinations(0, digits, values, "", answer);
        return answer;
    }

    public void getLetterCombinations(int i, String digits, Map<Character, String> values,
                                      String tempString, List<String> answer) {
        if (tempString.length() == digits.length()) {
            answer.add(tempString);
            return;
        }
        for (char c : values.get(digits.charAt(i)).toCharArray()) {
            getLetterCombinations(i + 1, digits, values, tempString + c, answer);
        }
    }
```
### [N Queens](https://leetcode.com/problems/n-queens/)

The n-queens puzzle is the problem of placing n queens on an n x n chessboard such that no two queens attack each other.

Given an integer n, return all distinct solutions to the n-queens puzzle. You may return the answer in any order.

Each solution contains a distinct board configuration of the n-queens' placement, where 'Q' and '.' both indicate a queen and an empty space, respectively.

![sample](https://assets.leetcode.com/uploads/2020/11/13/queens.jpg)

Input: n = 4
Output: [[".Q..","...Q","Q...","..Q."],["..Q.","Q...","...Q",".Q.."]]
Explanation: There exist two distinct solutions to the 4-queens puzzle as shown above

```java
public List<List<String>> solveNQueens(int n) {
    List<List<String>> result = new ArrayList<>();
    Set<Integer> columnsSet = new HashSet<>();
    Set<Integer> positiveDiag = new HashSet<>();
    Set<Integer> negativeDiag = new HashSet<>();

    char[][] board = new char[n][n];
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            board[i][j] = '.';
        }
    }

    getNQueenSolution(0, board, columnsSet, positiveDiag, negativeDiag, result);

    return result;
}

private void getNQueenSolution(int rowNum, char[][] board, Set<Integer> columnsSet, Set<Integer> positiveDiag,
                               Set<Integer> negativeDiag, List<List<String>> result) {
    if (rowNum == board.length) {
        List<String> resultCopy = new ArrayList<>();
        for (int i = 0; i < board.length; i++) {
            resultCopy.add(String.valueOf(board[i]));
        }
        result.add(resultCopy);
    }

    for (int col = 0; col < board[0].length; col++) {
        if (!columnsSet.contains(col) && !positiveDiag.contains(rowNum + col) && !negativeDiag.contains(rowNum - col)) {
            columnsSet.add(col);
            positiveDiag.add(rowNum + col);
            negativeDiag.add(rowNum - col);
            board[rowNum][col] = 'Q';

            getNQueenSolution(rowNum + 1, board, columnsSet, positiveDiag, negativeDiag, result);

            columnsSet.remove(col);
            positiveDiag.remove(rowNum + col);
            negativeDiag.remove(rowNum - col);
            board[rowNum][col] = '.';
        }
    }
}
```