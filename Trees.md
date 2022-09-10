
Insert in a Binary Tree - https://leetcode.com/problems/insert-into-a-binary-search-tree/

```java
    private void insert(TreeNode root, int val) {
        if (val > root.val) {
            if (root.right == null) {
                root.right = new TreeNode(val);    
            } else {
                insert(root.right, val);
            }
        }
        if (val < root.val) {
            if (root.left == null) {
                root.left = new TreeNode(val);    
            } else {
                insert(root.left, val);
            }
        }
    }
```



Search in a Binary Tree - https://leetcode.com/problems/search-in-a-binary-search-tree/

```java
    public TreeNode searchBST(TreeNode root, int val) {
        if (root.val == val) {
            return root;
        } else if (val > root.val) {
            if (root.right != null) {
                return searchBST(root.right, val);
            } else {
                return null;
            }
        } else {
            if (root.left != null) {
                return searchBST(root.left, val);
            } else {
                return null;
            }
        }
    }
```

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