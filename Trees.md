Pre-order Traversal - https://leetcode.com/problems/binary-tree-preorder-traversal/

```java
    public List<Integer> preorderTraversal(TreeNode root) {
        List<Integer> list = new ArrayList<>();
        preorderTraversalIntoList(root, list);
        return list;
    }
    
    private void preorderTraversalIntoList(TreeNode root, List<Integer> list) {
        if (root != null) {
            list.add(root.val);
            preorderTraversalIntoList(root.left, list);
            preorderTraversalIntoList(root.right, list);
        }
        return;
    }
```

In order Traversal - https://leetcode.com/problems/binary-tree-inorder-traversal/

```java
    public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> list = new ArrayList<>();
        inorderTraversalIntoList(root, list);
        return list;
    }
    
    private void inorderTraversalIntoList(TreeNode root, List<Integer> list) {
        if (root != null) {
            inorderTraversalIntoList(root.left, list);
            list.add(root.val);
            inorderTraversalIntoList(root.right, list);
        }
        return;
    }
```


Post Order Traversal - https://leetcode.com/problems/binary-tree-postorder-traversal/

```java
    public List<Integer> postorderTraversal(TreeNode root) {
        List<Integer> list = new ArrayList<>();
        postorderTraversalIntoList(root, list);
        return list;
    }
    
   private void postorderTraversalIntoList(TreeNode root, List<Integer> list) {
        if (root != null) {
            postorderTraversalIntoList(root.left, list);
            postorderTraversalIntoList(root.right, list);
            list.add(root.val);
        }
        return;
    }
```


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