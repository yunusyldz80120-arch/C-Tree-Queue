# Binary Tree and Queue Implementation in C

![Language](https://img.shields.io/badge/Language-C-blue)
![Data Structure](https://img.shields.io/badge/Data%20Structure-Binary%20Tree-orange)
![Data Structure](https://img.shields.io/badge/Data%20Structure-Queue-orange)
![Algorithm](https://img.shields.io/badge/Algorithm-BFS-purple)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

## Overview

This project is a binary tree implementation developed from scratch using the C programming language, integrating tree and queue data structures to perform different tree traversal algorithms.

The implementation demonstrates both recursive and iterative approaches to tree traversal through Preorder Traversal and Level Order Traversal, also known as Breadth-First Search (BFS).

An array-based queue is used to process tree nodes level by level, demonstrating how different data structures can work together to solve algorithmic problems without relying on external libraries or built-in data structures.

## Features

- Dynamic binary tree node creation.
- Recursive preorder traversal.
- Iterative level-order traversal.
- Breadth-First Search (BFS) algorithm.
- Array-based queue implementation.
- Front and rear index management.
- FIFO (First In, First Out) processing.
- Pointer manipulation.
- Dynamic memory allocation.
- Integration of multiple data structures.

## Data Structures

### Binary Tree

Each tree node contains three fundamental components:

- **Data:** Stores an integer value.
- **Left pointer:** Points to the left child.
- **Right pointer:** Points to the right child.

The root pointer represents the entry point of the binary tree.

Unlike a Binary Search Tree, this implementation does not require nodes to follow a specific numerical ordering rule.

### Queue

The queue is implemented using a fixed-size array that stores pointers to tree nodes.

It maintains two indexes:

- **front:** Represents the position of the next element to be processed.
- **rear:** Represents the next available insertion position.

The queue follows the FIFO principle, meaning that the first node inserted into the queue is the first node removed.

The queue is considered empty when `front == rear`.

## Function Reference

| Function | Description |
|---|---|
| `addAgac(int veri)` | Dynamically allocates and initializes a new tree node. |
| `Preorder(struct Dugum *kok)` | Recursively traverses the tree in Root–Left–Right order. |
| `levelOrder(struct Dugum *kok)` | Traverses the tree level by level using an array-based queue. |

## Tree Traversal Algorithms

### Preorder Traversal

Preorder traversal is a depth-first traversal technique implemented using recursion.

Nodes are visited in the following order:

1. Visit the root node.
2. Traverse the left subtree.
3. Traverse the right subtree.

The recursive approach uses the function call stack to keep track of the traversal process.

### Level Order Traversal (BFS)

Level order traversal visits tree nodes level by level, starting from the root.

The algorithm uses a queue to maintain the order in which nodes are processed.

The traversal process consists of the following steps:

1. Insert the root node into the queue.
2. Remove the first node from the queue.
3. Process and display the current node.
4. Insert its left child into the queue if it exists.
5. Insert its right child into the queue if it exists.
6. Repeat until the queue becomes empty.

This approach ensures that all nodes at the current depth are processed before moving to the next level.

## Example Tree Structure

The demonstration program creates the following binary tree:

```text
          1
        /   \
       2     3
      / \   / \
     4   5 7   6
```

### Preorder Traversal Output

```text
1-2-4-5-3-7-6-
```

### Level Order Traversal Output

```text
1 2 3 4 5 7 6
```

### Level Order Processing

| Level | Visited Nodes |
|---|---|
| Level 0 | 1 |
| Level 1 | 2, 3 |
| Level 2 | 4, 5, 7, 6 |

The two traversal algorithms visit the same nodes but process them in different orders.

## Time Complexity

| Operation | Time Complexity |
|---|---|
| Node creation | O(1) |
| Queue insertion | O(1) |
| Queue removal | O(1) |
| Preorder traversal | O(n) |
| Level order traversal | O(n) |

Both traversal algorithms visit each node exactly once, resulting in linear time complexity.

## Space Complexity

| Operation | Auxiliary Space |
|---|---|
| Recursive preorder traversal | O(h) |
| Level order traversal with a dynamic queue | O(w) |
| Current fixed-size queue | O(MAX) |
| Overall tree storage | O(n) |

Where:

- **n** represents the total number of nodes.
- **h** represents the height of the tree.
- **w** represents the maximum width of the tree.
- **MAX** represents the fixed queue capacity.

The current implementation uses a fixed-size queue with a capacity of 100 entries. A dynamically sized queue would require O(n) auxiliary space in the worst case.

## Memory Management

Dynamic memory allocation is implemented using the standard C library.

The `malloc()` function is used to allocate memory for newly created tree nodes at runtime.

The queue stores pointers to existing tree nodes rather than creating copies of the nodes.

This project provides practical experience with heap memory allocation, pointer relationships, recursive function calls, and array-based memory organization.

Complete tree deallocation has not yet been implemented.

## Compilation and Execution

### Requirements

- GCC or another compatible C compiler.
- A terminal or command-line environment.

### Compilation

```bash
gcc tree.c -o tree -Wall -Wextra
```

### Execution

Linux / macOS:

```bash
./tree
```

Windows PowerShell:

```powershell
.\tree.exe
```

## Technologies Used

- C Programming Language
- GCC Compiler
- Standard C Library
- Structures
- Pointers
- Arrays
- Recursion
- Iterative Algorithms
- Dynamic Memory Allocation
- Binary Tree Data Structure
- Queue Data Structure
- Breadth-First Search
- Depth-First Traversal

## Learning Objectives

This project was developed to strengthen practical knowledge of:

- Data structures and algorithms
- Integration of multiple data structures
- Hierarchical data structures
- FIFO queue operations
- Breadth-First Search algorithms
- Depth-First Search algorithms
- Recursive and iterative programming
- Pointer manipulation
- Dynamic memory allocation
- Tree traversal techniques
- Time and space complexity analysis
- Algorithm design and problem-solving techniques

## Known Limitations

- The queue has a fixed capacity of 100 entries.
- Large trees may exceed the available queue capacity.
- Dynamic queue resizing is not implemented.
- Allocated tree nodes are not explicitly freed before program termination.
- Deep recursive traversal may increase stack memory usage.

## Future Improvements

- Dynamic queue implementation using linked lists.
- Circular queue implementation.
- Queue overflow and underflow protection.
- Inorder traversal.
- Postorder traversal.
- Iterative depth-first traversal using a stack.
- Tree height and depth calculation.
- Node and leaf counting.
- Complete tree memory cleanup.
- Improved error handling.
- Graph traversal using BFS and DFS.

## Author

**Yunus Yıldız**

Developed as part of my learning journey in software development, data structures, and algorithms.
