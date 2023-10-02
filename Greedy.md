Identifying when to apply a greedy algorithm can be challenging, as it depends on the specific problem and its characteristics. However, there are some common traits and patterns in problems that suggest that a greedy algorithm might be a good approach:

* Optimization Problems: Greedy algorithms are often used for optimization problems where you want to find the best solution (maximum or minimum) among a set of choices.

* Local Decision-Making: Greedy algorithms make a series of decisions, each of which is the best at the moment, without considering the global picture. These local decisions should lead to a globally optimal solution.

* Greedy Choice Property: The problem should exhibit the greedy choice property, meaning that choosing the locally optimal solution at each step should lead to the overall optimal solution. In other words, a greedy algorithm should not have to backtrack or reconsider its choices.

* No Overlapping Subproblems: Greedy algorithms are typically not suitable for problems with overlapping subproblems, which are better suited for dynamic programming.

* Sorting or Priority Queue: If the problem can be solved by sorting the elements or using a priority queue, it may indicate that a greedy approach could work.

* Greedy Choice is Unique: In some cases, it's important that the greedy choice at each step is unique, and there is no ambiguity in selecting the next step.

* Proof of Correctness: You should be able to prove that the greedy algorithm is correct by demonstrating that the locally optimal choices lead to the globally optimal solution.

* Efficiency: Greedy algorithms are often simple and efficient, which can be an advantage when solving problems that need to be solved quickly.

* Sufficient Information: Ensure that you have enough information to make local decisions without needing global information. Greedy algorithms typically don't backtrack or reconsider previous choices.

Examples: Studying examples of similar problems where a greedy approach worked can provide insights into when it might be applicable.

It's important to note that not all problems can be solved using a greedy algorithm, and sometimes a greedy approach may not produce the optimal solution. In such cases, other algorithmic techniques like dynamic programming or backtracking may be more appropriate.

Ultimately, the decision to use a greedy algorithm should be based on a careful analysis of the problem's characteristics and a consideration of whether the greedy approach aligns with the problem's structure and constraints.

## [Maximum SubArray](https://leetcode.com/problems/maximum-subarray/)

Given an integer array nums, find the 
subarray
 with the largest sum, and return its sum.

Input: nums = [-2,1,-3,4,-1,2,1,-5,4] <br/>
Output: 6 <br/>
Explanation: The subarray [4,-1,2,1] has the largest sum 6. <br/>

Initialise maxsum as 1st element
Initialise current sum as 0
* Keep Iterating over the array
* When current sum becomes less than 0. Reset it as 0 i.e. ignore all elements before it.
* Add current element to current sum and do a replace the max in maxSum.


```java
public int maxSubArray(int[] nums) {
    int maxSum = nums[0];
    int currentSum = 0;
    for (int i = 0; i < nums.length; i++) {
        if (currentSum < 0) {
            currentSum = 0;
        }
        currentSum += nums[i];
        maxSum = Math.max(currentSum, maxSum);
    }
    return maxSum;
}
```
## [Jump Game](https://leetcode.com/problems/jump-game/)

You are given an integer array nums. You are initially positioned at the array's first index, and each element in the array represents your maximum jump length at that position.

Input: nums = [2,3,1,1,4] <br/>
Output: true <br/>
Explanation: Jump 1 step from index 0 to 1, then 3 steps to the last index.<br/>

Instead of calculating from start,

We can approach from last, We can start treating the last at the goal post.
We loop from last to first,
 every time we see a number where num[i] + i is greater than or equal to goal post, 
  we shift goal post to i

At the end if the goal post is at 0th position that means we can reach the last index from 0th position.


```java
public boolean canJump(int[] nums) {
    int goalPost = nums.length - 1;
    for (int i = nums.length - 1; i >= 0; i--) {
        if (i + nums[i] >= goalPost) {
            goalPost = i;
        }
    }
    return goalPost == 0;
}
```
## [Jump Game II](https://leetcode.com/problems/jump-game-ii/)

You are given a 0-indexed array of integers nums of length n. You are initially positioned at nums[0].

Each element nums[i] represents the maximum length of a forward jump from index i. In other words, if you are at nums[i], you can jump to any nums[i + j] where:

* 0 <= j <= nums[i] and
* i + j < n

Return the minimum number of jumps to reach nums[n - 1].
The test cases are generated such that you can reach nums[n - 1].

### Solution

We need to create a window of left and right. <br/>

Initialise the maxReach to right<br/>
Iterate from left to right <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;figure out the max index we can reach from this window <br/>
Update the left to right + 1 <br/>
Update the right to maxReach <br/>
Increment the count by 1 <br/>


```java
public int jump(int[] nums) {
    int result = 0;
    int left = 0;
    int right = 0;

    while (right < nums.length - 1) {
        int maxReach = right;
        for (int i = left; i < right + 1; i++) {
            maxReach = Math.max(maxReach, i + nums[i]);
        }
        left = right + 1;
        right = maxReach;
        result += 1;
    }
    return result;
}
```

## [Valid Parenthesis String](https://leetcode.com/problems/valid-parenthesis-string/)

Given a string s containing only three types of characters: '(', ')' and '*', return true if s is valid.

The following rules define a valid string:

* Any left parenthesis '(' must have a corresponding right parenthesis ')'.
* Any right parenthesis ')' must have a corresponding left parenthesis '('.
* Left parenthesis '(' must go before the corresponding right parenthesis ')'.
* '*' could be treated as a single right parenthesis ')' or a single left parenthesis '(' or an empty string "".

Input: s = "()" <br/>
Output: true <br/>

<br/><br/>
Input: s = "(*)"<br/>
Output: true<br/>

<br/><br/>
Input: s = "(*))"<br/>
Output: true<br/>


```java
public boolean checkValidString(String s) {
    int maxInLeft = 0;
    int minInLeft = 0;
    for (int i = 0; i < s.length(); i++) {
        if (s.charAt(i) == '(') {
            maxInLeft++;
            minInLeft++;
        } else if (s.charAt(i) == ')') {
            maxInLeft--;
            minInLeft--;
        } else {
            maxInLeft++;
            minInLeft--;
        }
        if (maxInLeft < 0) {
            return false;
        }
        if (minInLeft < 0) {
            minInLeft = 0;
        }
    }
    return minInLeft == 0;
}
```