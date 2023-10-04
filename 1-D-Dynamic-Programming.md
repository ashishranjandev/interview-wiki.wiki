Dynamic programming is a powerful algorithmic technique used to solve problems by breaking them down into smaller overlapping subproblems and solving each subproblem only once. It is particularly useful for optimization problems and problems with recursive structures. Dynamic programming stores the solutions to subproblems in a table to avoid redundant calculations and improve efficiency.

The key idea behind dynamic programming is the concept of memoization, which means storing the results of expensive function calls and reusing them when the same inputs occur again.

Here's a general approach to dynamic programming:

* Define the structure of the problem in terms of smaller subproblems.
* Determine the recurrence relation, which expresses the solution to a larger problem in terms of solutions to smaller subproblems.
* Create a memoization table (usually an array or a matrix) to store the solutions to subproblems as they are computed.
* Use a bottom-up or top-down approach to fill in the table and compute the solution to the original problem.




## [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/)

You are climbing a staircase. It takes n steps to reach the top.
Each time you can either climb 1 or 2 steps. In how many distinct ways can you climb to the top?

Input: n = 2 <br/>
Output: 2 <br/>
Explanation: There are two ways to climb to the top.<br/>
1. 1 step + 1 step <br/>
2. 2 steps <br/>


```mermaid
graph TD
      O[0]-->|1|01[1]
      O[0]-->|2|02[1]

      01[1]-->|1|011[2]
      01[1]-->|2|012[3]
      02[1]-->|1|021[3]
      02[1]-->|2|022[4]

      011[2]-->|1|0111[3]
      011[2]-->|2|0112[4]
      012[3]-->|1|0121[4]
      012[3]-->|2|0122[4]
      021[3]-->|1|0211[4]
      021[3]-->|2|0212[5]
      022[4]-->|1|0221[5]
      022[4]-->|2|0222[6]



      0111[3]-->|1|01111[4]
      0111[3]-->|2|01112[5]

      01111[4]-->|1|011111[5]
      01111[4]-->|1|011112[6]
      

classDef strikeThrough fill:#ffcccc,stroke:#f00,stroke-width:2px,text-decoration:line-through;
class 011112 strikeThrough;
class 0222 strikeThrough;
```

By Backtracking the time complexity would be **O(2^n)** <br/>

#### Memoization

Here we can take a Memoization approach as we can see the sub-problems being calculated multiple times.<br/>
Hence we can create a cache for every subproblem and lookup before the backtracking call and add it to final sum.<br/>
By Memoization the time complexity would be **O(n)** <br/>

|0|1|2|3|4|5|
|-|-|-|-|-|-|
|8|5|3|2|1|1|

#### Tabulation - Bottom up

Here we start solving the problem from the last level of decision tree and work our way up.<br/>

If we start from position 5, number of ways to reach end is 1 <br/>
If we start from position 4, number of ways to reach end is 1 <br/>
If we start from position 3, number of ways to reach end is numbers(4) + numbers(5) <br/>
If we start from position 2, number of ways to reach end is numbers(3) + numbers(4) <br/>
If we start from position 1, number of ways to reach end is numbers(2) + numbers(3) <br/>

|0|1|2|3|4|5|
|-|-|-|-|-|-|
|8|5|3|2|1|1|

It looks like reverse fibonacci series.

```java
public int climbStairs(int n) {
    int one = 1;
    int two = 2;
    int temp = 1;
    for (int i = 0; i < n - 1; i++) {
        temp = two;
        two = one + two;
        one = temp;
    }
    return one;
}
```