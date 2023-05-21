Points to consider

* Physiscal Significance of the pointers
* How to initialise
* How to move
* When to stop

Common Questions

### [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
### [Two Sum II Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)
### [3Sum](https://leetcode.com/problems/3sum/)

As duplicate lists are not allowed, we will store the answer in set of lists

Sort the array
Start iterating from the start and use 2 pointers
Basically check if 3sum exist for the index element nums[index]

The first pointer is at the next element from index and the 2nd pointer at the end of array
There are 3 possibilities
 if the sum of all 3 elements is zero
     add the list nums[index], nums[first] and nums[last] to the set of answers
     Do both side movement - increment first and decrement last
 if sum is less than zero
     increment first
 if sum is more than zero
     decrement last

 Repeat this for the index till the pointers crosses each other

 Increment the index and repeat the inner loop of the two pointers

```java
    public List<List<Integer>> threeSum(int[] nums) {
        java.util.Set<List<Integer>> answer = new java.util.HashSet<>();
        java.util.Arrays.sort(nums);
        for (int i = 0; i < nums.length; i++) {
            if (i != 0 && nums[i] == nums[i - 1]) {
                continue;
            }
            int j = i + 1;
            int k = nums.length - 1;
            while (j < k) {
                if (nums[i] + nums[j] + nums[k] == 0) {
                    if (!answer.contains(Arrays.asList(nums[i], nums[j], nums[k]))) {
                        answer.add(Arrays.asList(nums[i], nums[j], nums[k]));
                    }
                    j++;
                    k--;
                } else if (nums[i] + nums[j] + nums[k] < 0) {
                    j++;
                } else {
                    k--;
                }
            }
        }
        return new ArrayList<>(answer);
    }

```
### [Container With Most Water](https://leetcode.com/problems/container-with-most-water/)
### [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/)