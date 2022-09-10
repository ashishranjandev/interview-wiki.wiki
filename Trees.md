


Invert Binary Tree - https://leetcode.com/problems/invert-binary-tree/ 

```java
    public TreeNode invertTree(TreeNode root) {
        if (root == null) {
            return null;
        }

        TreeNode left = root.left,
        right = root.right;
        root.left = invertTree(right);
        root.right = invertTree(left);
        return root;
    }
```