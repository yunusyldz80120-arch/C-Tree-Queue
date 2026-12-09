# C-Tree-Queue

# Binary Tree with Level Order Traversal – C Implementation

## About
This project is a simple **binary tree** implemented in **C**. It demonstrates how to create tree nodes dynamically and traverse the tree in two ways:

- **Preorder traversal** (Root → Left → Right) using **recursion**
- **Level order traversal** (Breadth-First Search) using a **queue**

It combines two data structures: a **tree** for storing the data and an **array-based queue** for visiting nodes level by level.

## Features
- Dynamic node creation with `malloc`
- Recursive Preorder traversal
- Iterative Level Order traversal with an array-based queue (`front` / `rear` indexes)
- Queue is empty when `front == rear`

## Tree Structure Used in `main`

```
        1
       / \
      2   3
     / \ / \
    4  5 7  6
```

## Functions

| Function | Description |
|----------|-------------|
| `addAgac(int veri)` | Allocates a new node with the given value and NULL children |
| `Preorder(struct Dugum *kok)` | Prints nodes in Root → Left → Right order (recursive) |
| `levelOrder(struct Dugum *kok)` | Prints nodes level by level using a queue (BFS) |

## Build & Run
```bash
gcc tree.c -o tree
./tree
```

## Sample Output

Level order:
```
1 2 3 4 5 7 6
```

Preorder (if enabled in `main`):
```
1-2-4-5-3-7-6-
```

## Time & Space Complexity
| Traversal | Time | Space |
|-----------|------|-------|
| Preorder | O(n) | O(h) – recursion stack, h = tree height |
| Level Order | O(n) | O(n) – queue (up to `MAX` nodes) |

## Limitations
- The queue size is fixed (`MAX = 100`), so level order supports at most 100 nodes waiting in the queue.
- Allocated nodes are not freed at the end of the program (no `free` function yet).
