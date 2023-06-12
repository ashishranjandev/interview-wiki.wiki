### Pre order Traversal - https://leetcode.com/problems/binary-tree-preorder-traversal/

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

### In order Traversal - https://leetcode.com/problems/binary-tree-inorder-traversal/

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


### Post Order Traversal - https://leetcode.com/problems/binary-tree-postorder-traversal/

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

### Iterative Pre-order

```java
    void printIterativePreOrder(Node node) {
        Stack<Node> nodeStack = new Stack<>();
        nodeStack.push(node);
        while (!nodeStack.isEmpty()) {
            Node poppedNode = nodeStack.pop();
            System.out.print(poppedNode.key + " ");
            if (poppedNode.right != null) {
                nodeStack.push(poppedNode.right);
            }
            if (poppedNode.left != null) {
                nodeStack.push(poppedNode.left);
            }
        }
    }
```

### Iterative In-order

```java
    void printIterativeInOrder(Node node) {
        Stack<Node> nodeStack = new Stack<>();
        Node current = node;
        while (current != null || nodeStack.size() > 0) {
            while (current != null) {
                nodeStack.push(current);
                current = current.left;
            }
            current = nodeStack.pop();
            System.out.print(current.key + " ");
            current = current.right;
        }
    }
```

### Iterative Post-order using 2 stacks
```java
void printIterativePostOrderUsingTwoStacks(Node node) {
        if (node != null) {
            Stack<Node> nodeStack1 = new Stack<>();
            Stack<Integer> nodeStack2 = new Stack<>();
            Node current;
            nodeStack1.push(node);
            while (nodeStack1.size() > 0) {
                current = nodeStack1.pop();
                nodeStack2.push(current.key);
                if (current != null) {
                    if (current.left != null) {
                        nodeStack1.push(current.left);
                    }
                    if (current.right != null) {
                        nodeStack1.push(current.right);
                    }
                }
            }
            while(!nodeStack2.isEmpty()) {
                System.out.print(nodeStack2.pop() + " ");
            }
        }
    }
```

### Iterative Post-order using 1 stack

```java
    /**
     * 1. Put the root in the stack
     * 2. Run the loop till stack is not empty and current is not null
     * 2.1 While current left exists
     *        keep pushing them in stack
     * 2.2 We have reached here .. means current is null i.e. no left subtree to traverse
     *        If Stack is not empty ->
     *          If stack's top has right child
     *              Make that as current
     *          else
     *              Pop the top of Stack -> Print it
     *              while the popped element is the right of element on top of stack
     *                  Keep popping from the stack and keep Printing them
     *                  (as there is nothing left to traverse for those nodes)
     *
     * @param node
     */
    void printIterativePostOrderUsingOneStack(Node node) {
        Stack<Node> nodeStack = new Stack<>();
        Node curr = node;

        // Loop will run till current becomes null and stack becomes empty
        while (curr != null || !nodeStack.isEmpty()) {
            // Till left is not null -> Keep pushing them to the stack
            while (curr != null) {
                nodeStack.push(curr);
                curr = curr.left;
            }

            if (!nodeStack.isEmpty()) {
                //check if stack top has right child - Don't pop it from stack - make current as right
                if (nodeStack.peek().right != null) {
                    curr = nodeStack.peek().right;
                } else {
                    // if top does not have a right child - pop it from stack
                    Node temp = nodeStack.pop();
                    System.out.print(temp.key + " ");
                    // We check if the popped item was right child of the previous item in stack.
                    // If yes -> We need to visit it
                    while (nodeStack.size() > 0 && nodeStack.peek().right == temp) {
                        temp = nodeStack.pop();
                        System.out.print(temp.key + " ");
                    }
                }
            }
        }
    }
```

### Insert in a Binary Tree - https://leetcode.com/problems/insert-into-a-binary-search-tree/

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



### Search in a Binary Tree - https://leetcode.com/problems/search-in-a-binary-search-tree/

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

### Invert Binary Tree - https://leetcode.com/problems/invert-binary-tree/ 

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

### Maximum Depth - https://leetcode.com/problems/maximum-depth-of-binary-tree/ 

```java

/**
* Recursively do a Depth-first search.
* If the tree is empty then return 0
* Otherwise, do the following
*  Get the max depth of the left subtree recursively  i.e. call maxDepth( tree->left-subtree)
*  Get the max depth of the right subtree recursively  i.e. call maxDepth( tree->right-subtree)
*  Get the max of max depths of left and right subtrees and add 1 to it for the current node.
*  max_depth = max(max dept of left subtree,  max depth of right subtree) + 1
* return max_depth.
*
* @param root
* @return
*/
public int maxDepth(TreeNode root) {
    if (root == null) {
        return 0;
    } else {
        int lDepth = maxDepth(root.left);
        int rDepth = maxDepth(root.left);

        return Math.max(lDepth, rDepth);
    }
}

public int maxDepth(TreeNode root) {
    if (root == null) {
        return 0;
    }
    Queue<TreeNode> queue = new LinkedList<>();
    
    queue.add(root);
    int height = 0;
    
    while (true) {
        int nodeSize = queue.size();
        if (nodeSize == 0) {
            return height;
        }
        height++;
        
        while (nodeSize > 0) {
            TreeNode node = queue.peek();
            queue.remove();
            if (node.left != null) {
                queue.add(node.left);    
            }
            if (node.right != null) {
                queue.add(node.right);    
            }
            nodeSize--;
        }
    }   
}
```


### Diameter of a Tree - https://leetcode.com/problems/diameter-of-binary-tree

The idea is to use Post order traversal which means make sure the node is there till the left and right children are processed that's the reason you use peek method in the stack to not pop it off without being done with the left and right child nodes. Then for each node calculate the max of the left and right sub trees depth and also simultaneously calculate the overall max of the left and right subtrees count.

```java
public int diameterOfBinaryTree(TreeNode root) {
    if( root == null){
        return 0;
    }
    if(root == null){
        return 0;
    }
    int overallNodeMax = 0;
    Stack<TreeNode> nodeStack = new Stack<>();
    Map<TreeNode,Integer> nodePathCountMap = new HashMap<>();
    nodeStack.push(root);
    while(!nodeStack.isEmpty()){
        TreeNode node = nodeStack.peek();
        if(node.left != null && !nodePathCountMap.containsKey(node.left)){
            nodeStack.push(node.left);
        }else if(node.right!=null && !nodePathCountMap.containsKey(node.right)){
            nodeStack.push(node.right);
        }else {
            TreeNode rootNodeEndofPostOrder = nodeStack.pop();
            int leftMax = nodePathCountMap.getOrDefault(rootNodeEndofPostOrder.left,0);
            int rightMax = nodePathCountMap.getOrDefault(rootNodeEndofPostOrder.right,0);
            int nodeMax = 1 + Math.max(leftMax,rightMax);
            nodePathCountMap.put(rootNodeEndofPostOrder,nodeMax);
            overallNodeMax = Math.max(overallNodeMax,leftMax + rightMax );
        }
        
    }
    return overallNodeMax;
    
}


/**
* The diameter of a tree T is the largest of the following quantities:
*  the diameter of T’s left subtree.
*  the diameter of T’s right subtree.
*  the longest path between leaves that goes through the root of T (this can be computed from the heights of the
*  subtrees of T)
*
* @param root
* @return
*/
public int diameterOfBinaryTree(TreeNode root) {
    if (root == null) {
        return 0;
    } else {
        int ldiameter = diameterOfBinaryTree(root.left);
        int rdiameter = diameterOfBinaryTree(root.right);

        return Math.max(Math.max(ldiameter, rdiameter), maxDepth(root.left) + maxDepth(root.right) + 1);
    }
} 
```

### Balanced Binary Tree - https://leetcode.com/problems/balanced-binary-tree

```java
private boolean result = true;

public boolean isBalanced(TreeNode root) {
maxDepth(root);
return result;
}

public int maxDepth(TreeNode root) {
if (root == null)
    return 0;
int l = maxDepth(root.left);
int r = maxDepth(root.right);
if (Math.abs(l - r) > 1)
    result = false;
return 1 + Math.max(l, r);
}
```

### Lowest Common Ancestor - https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree

```java
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    while (true) {
        if (root.val > p.val && root.val > q.val)
            root = root.left;
        else if (root.val < p.val && root.val < q.val)
            root = root.right;
        else
            return root;
    }
}
```

### Subtree of Another Tree - https://leetcode.com/problems/subtree-of-another-tree/

```java
public boolean isSubtree(TreeNode s, TreeNode t) {
    if (s == null) return false;
    if (isSame(s, t)) return true;
    return isSubtree(s.left, t) || isSubtree(s.right, t);
}

private boolean isSame(TreeNode s, TreeNode t) {
    if (s == null && t == null) return true;
    if (s == null || t == null) return false;
    
    if (s.val != t.val) return false;
    
    return isSame(s.left, t.left) && isSame(s.right, t.right);
}
```

### Binary Tree Level Order Traversal - https://leetcode.com/problems/binary-tree-level-order-traversal/

```java
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> list = new ArrayList<>();
    
    if (root == null) {
        return list;
    }
    Queue<TreeNode> queue = new LinkedList<>();
    
    queue.add(root);
    int height = 0;
    
    while (!queue.isEmpty()) {
        List<Integer> rowList = new ArrayList<>();
        int nodeSize = queue.size();
        
        while (nodeSize > 0) {
            TreeNode node = queue.peek();
            queue.remove();
            rowList.add(node.val);
            if (node.left != null) {
                queue.add(node.left);    
            }
            if (node.right != null) {
                queue.add(node.right);    
            }
            nodeSize--;
        }
        list.add(rowList);
    }
    return list;
}
```

### Maximum Path Sum in Binary Tree -

### Check it two trees are Identical or Not - 

### Zig-Zag or Spiral Traversal in Binary Tree - 

### Boundary Traversal in Binary Tree -

### Vertical Order Traversal of Binary Tree - 

### Top View of Binary Tree 

### Bottom View of Binary Tree

### Right/Left View of Binary Tree

### Check for Symmetrical Binary Trees 

### Print Root to Node Path in Binary Tree

### Lowest Common Ancestor in Binary Tree

### Maximum Width of Binary Tree

### Children Sum Property in Binary Tree

### Print all the Nodes at a distance of K in Binary Tree

### Minimum time taken to BURN the Binary Tree from a Node

### Count total Nodes in a COMPLETE Binary Tree

### Requirements needed to construct a Unique Binary Tree

### Construct a Binary Tree from Preorder and Inorder Traversal

### Construct the Binary Tree from Postorder and Inorder Traversal

### Serialize and De-serialize Binary Tree

### Morris Traversal

### Flatten a Binary Tree to Linked List

### Introduction to Binary Search Tree

### Search in a Binary Search Tree

### Ceil in a Binary Search Tree 

### Floor in a Binary Search Tree

### Insert a given Node in Binary Search Tree

### Delete a Node in Binary Search Tree 

### K-th Smallest/Largest Element in BST

### Check if a tree is a BST or BT

### LCA in Binary Search Tree

### Construct a BST from a preorder traversal

### Inorder Successor/Predecessor in BST

### Binary Search Tree Iterator

### Two Sum In BST | Check if there exists a pair with Sum K

### Recover BST | Correct BST with two nodes swapped

### Largest BST in Binary Tree