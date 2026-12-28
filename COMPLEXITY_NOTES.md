# Complexity Notes – Lab 9

Let `n` be the number of nodes in the tree and `h` its height.

## Exercise 1 – Binary Tree Operations

| Operation | Time complexity | Explanation |
|---|---:|---|
| Insert into the BST-shaped binary tree | `O(h)`; average `O(log n)`, worst `O(n)` | Each recursive call follows one path from the root. |
| Preorder traversal | `O(n)` | Every node is visited exactly once. |
| Inorder traversal | `O(n)` | Every node is visited exactly once. |
| Postorder traversal | `O(n)` | Every node is visited exactly once. |
| Height | `O(n)` | Each node is examined once to determine the maximum subtree height. |
| Interchange | `O(n)` | Each node's children are swapped once, and both subtrees are processed. |

The recursive call stack for height, interchange, and traversals uses `O(h)` auxiliary space. For a balanced tree, `h = O(log n)`; for a maximally skewed tree, `h = O(n)`.

Interchanging every node's left and right child preserves the height: the two subtree heights are merely exchanged at each node, so their maximum does not change.

## Exercise 2 – Binary Search Tree

| Operation | Average time | Worst-case time |
|---|---:|---:|
| Insert | `O(log n)` | `O(n)` |
| Search (path followed by deletion) | `O(log n)` | `O(n)` |
| Delete | `O(log n)` | `O(n)` |
| Find minimum | `O(log n)` in a balanced BST | `O(n)` |

In a balanced BST, the height is `O(log n)`. In an unbalanced or skewed BST, the height can become `O(n)`. Insert, search, find-minimum, and delete take time proportional to the height of the tree.

The recursive methods use `O(h)` call-stack space. No self-balancing operation is implemented, so the worst-case height remains linear.
