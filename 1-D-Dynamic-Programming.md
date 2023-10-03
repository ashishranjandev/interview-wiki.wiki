Dynamic programming is a powerful algorithmic technique used to solve problems by breaking them down into smaller overlapping subproblems and solving each subproblem only once. It is particularly useful for optimization problems and problems with recursive structures. Dynamic programming stores the solutions to subproblems in a table to avoid redundant calculations and improve efficiency.

The key idea behind dynamic programming is the concept of memoization, which means storing the results of expensive function calls and reusing them when the same inputs occur again.

Here's a general approach to dynamic programming:

* Define the structure of the problem in terms of smaller subproblems.
* Determine the recurrence relation, which expresses the solution to a larger problem in terms of solutions to smaller subproblems.
* Create a memoization table (usually an array or a matrix) to store the solutions to subproblems as they are computed.
* Use a bottom-up or top-down approach to fill in the table and compute the solution to the original problem.




[Climbing Stairs](https://leetcode.com/problems/climbing-stairs/)

You are climbing a staircase. It takes n steps to reach the top.
Each time you can either climb 1 or 2 steps. In how many distinct ways can you climb to the top?

Input: n = 2 <br/>
Output: 2 <br/>
Explanation: There are two ways to climb to the top.<br/>
1. 1 step + 1 step <br/>
2. 2 steps <br/>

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