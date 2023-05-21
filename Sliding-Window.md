### [Best Time to Buy And Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)

Traverse over the array with two pointers and keep checking their difference
Initialise a variable max, once the difference is more than the max .. replace max.

Keep increasing the right during traversal.
But as soon as value at right becomes lower than left -> jump left to the current right value.

```java
public int maxProfit(int[] prices) {
        int left = 0;
        int right = 0;
        int max = 0;
        if (prices == null || prices.length < 2) {
            return 0;
        }
        while (right < prices.length) {
            if (prices[right] > prices[left]) {
                max = max > (prices[right] - prices[left]) ? max : prices[right] - prices[left]; 
            } else {
                left = right;
            }
            right++;
        }
        return max;
    }
```

### [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

### [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)

### [Permutation In String](https://leetcode.com/problems/permutation-in-string/)

### [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)

### [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/)

