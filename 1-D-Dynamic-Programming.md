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

## [Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/)

You are given an integer array cost where cost[i] is the cost of ith step on a staircase. Once you pay the cost, you can either climb one or two steps.

You can either start from the step with index 0, or the step with index 1.
Return the minimum cost to reach the top of the floor.

Input: cost = [10,15,20] <br/>
Output: 15 <br/>
Explanation: You will start at index 1. <br/>
- Pay 15 and climb two steps to reach the top. <br/>
The total cost is 15. <br/>

Input: cost = [1,100,1,1,1,100,1,1,100,1] <br/>
Output: 6 <br/>
Explanation: You will start at index 0.<br/>

- Pay 1 and climb two steps to reach index 2.<br/>
- Pay 1 and climb two steps to reach index 4.<br/>
- Pay 1 and climb two steps to reach index 6.<br/>
- Pay 1 and climb one step to reach index 7.<br/>
- Pay 1 and climb two steps to reach index 9.<br/>
- Pay 1 and climb one step to reach the top.<br/>

The total cost is 6.<br/>

```mermaid
graph TD
      O[0]-->|10|01[1]
      O[0]-->|10|02[2]


      01[1]-->|15|012[2]
      01[1]-->|15|013[3]

      02[2]-->|20|023[3]
      023 ~~~|"Total cost of this path<br/>30"| 023

      013 ~~~|"Total cost of this path<br/>25"| 013

      012[1]-->|20|0123[2]
      

      0123 ~~~|"Total cost of this path<br/>45"| 0123
```

#### Bottom up

We need to add an extra element to the array.
We need to go from right to left and keep filling the cost. 

cost[i] += Math.min(cost[i+1], cost[i+2]);

|0|1|2|3|
|-|-|-|-|
|25|15|20|0|

```java
  public int minCostClimbingStairs(int[] cost) {
      int min = cost[cost.length - 2] + cost[cost.length - 1];
      for (int i = cost.length - 2; i >= 0; i--) {
          if (i != cost.length - 2) {
              cost[i] += Math.min(cost[i+1], cost[i+2]);
          }
          if (cost[i] < min) {
              min = cost[i];
          }
      }
      return Math.min(cost[0], cost[1]);
  }
```


## [House Robber](https://leetcode.com/problems/house-robber/)

You are a professional robber planning to rob houses along a street. Each house has a certain amount of money stashed, the only constraint stopping you from robbing each of them is that adjacent houses have security systems connected and it will automatically contact the police if two adjacent houses were broken into on the same night.

Given an integer array nums representing the amount of money of each house, return the maximum amount of money you can rob tonight without alerting the police.

<br/>
Input: nums = [1,2,3,1]<br/>
Output: 4<br/>
Explanation: Rob house 1 (money = 1) and then rob house 3 (money = 3).<br/>
Total amount you can rob = 1 + 3 = 4.<br/>

```mermaid
graph TD
      O[.]-->O1[1]
      O1[1]-->O13[3]
      O1[1]-->O11[1]

      O[.]-->O2[2]  
      O2[2]-->O21[1]  
      

      O13 ~~~|"Total loot of this path<br/>4"| O13
      O11 ~~~|"Total loot of this path<br/>4"| O11
      O21 ~~~|"Total loot of this path<br/>3"| O21
```
Array of houses and loots

|0|1|2|3|
|-|-|-|-|
|1|2|3|1|

Dividing the problem in subproblems<br/>

```
rob[0:n] = Max(arr[0] + rob[2:n], rob[1:n])
```
This is called **recurrence relationship**.

Creating the array which contains max, we can rob till this point.
We can just modify the existing array to store these values.
|0|1|2|3|
|-|-|-|-|
|1|2|4|4|


```python
class Solution:
    def rob(self, nums: List[int]) -> int:
        rob1, rob2 = 0, 0

        # [rob1, rob2, n, n+1, ...]
        for n in nums:
            temp = max(n + rob1, rob2)
            rob1 = rob2
            rob2 = temp
        return rob2
```

```java
class Solution {
    public int rob(int[] nums) {
        if (nums.length == 2) {
            return Math.max(nums[0], nums[1]);
        }
        for (int i = 0; i < nums.length; i++) {
            int prev = (i >= 1) ? nums[i - 1] : 0;
            int prevsPrev = (i >= 2) ? nums[i - 2] : 0;
            nums[i] = Math.max(prevsPrev + nums[i], prev);
        }
        return nums[nums.length - 1];
    }
}
```

