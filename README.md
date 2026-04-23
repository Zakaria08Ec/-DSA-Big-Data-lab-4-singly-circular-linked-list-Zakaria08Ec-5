[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/KBsQd9Sk)
[![Open in Visual Studio Code](https://classroom.github.com/assets/open-in-vscode-2e0aaae1b6195c2367325f4f02e2d04e9abb55f0b24a779b69b11b9e10269abc.svg)](https://classroom.github.com/online_ide?assignment_repo_id=23230827&assignment_repo_type=AssignmentRepo)
# Lab 4: Singly Circular Linked List
---
## Node Structure

Define the node structure as follows:

```c
typedef struct Node {
    int data;
    struct Node* next;
} Node;
```

Initialize the list as:

```c
Node* head = NULL;
```

---

## Part A: Basic Construction

### Exercise 1: Create a Node

Write a function:

```c
Node* createNode(int value);
```

**Task:**
- Allocate memory dynamically for a new node
- Store the given value in the node
- Initialize the `next` pointer properly

---

### Exercise 2: Initialize an Empty Circular List

**Task:**
- Declare an empty circular linked list using:

```c
Node* head = NULL;
```

---

## Part B: Traversal

### Exercise 3: Display the List

Write a function:

```c
void displayList(Node* head);
```

**Task:**
- Print all elements of the circular linked list exactly once
- If the list is empty, print:

```text
List is empty.
```

**Example:**

If the list contains:

```text
10 -> 20 -> 30 -> back to 10
```

Output:

```text
10 20 30
```

---

## Part C: Insertion Operations

### Exercise 4: Insert at the Beginning

Write a function:

```c
Node* insertAtBeginning(Node* head, int value);
```

**Task:**
- Insert a new node before the current head
- Update the links correctly
- Return the updated head

---

### Exercise 5: Insert at the End

Write a function:

```c
Node* insertAtEnd(Node* head, int value);
```

**Task:**
- Insert a new node at the end of the circular linked list
- Ensure the last node points back to the head
- Return the updated head

---

### Exercise 6: Insert at a Specific Position

Write a function:

```c
Node* insertAtPosition(Node* head, int value, int position);
```

**Task:**
- Insert a node at the given position
- Position numbering starts at `1`
- Handle invalid positions properly
- Return the updated head

**Example:**

List:

```text
10 20 30
```

Insert `15` at position `2`

Result:

```text
10 15 20 30
```

---

## Part D: Deletion Operations

### Exercise 7: Delete from the Beginning

Write a function:

```c
Node* deleteFromBeginning(Node* head);
```

**Task:**
- Remove the first node from the circular linked list
- Free the memory of the deleted node
- Return the updated head

---

### Exercise 8: Delete from the End

Write a function:

```c
Node* deleteFromEnd(Node* head);
```

**Task:**
- Remove the last node from the circular linked list
- Free the memory of the deleted node
- Return the updated head

---

### Exercise 9: Delete by Value

Write a function:

```c
Node* deleteByValue(Node* head, int value);
```

**Task:**
- Delete the first occurrence of the given value
- Return the updated head

**Example:**

List:

```text
10 20 30 20
```

Delete value `20`

Result:

```text
10 30 20
```

---

### Exercise 10: Delete at a Specific Position

Write a function:

```c
Node* deleteAtPosition(Node* head, int position);
```

**Task:**
- Delete the node at the specified position
- Position numbering starts at `1`, like what we did in the class.
- Validate the position
- Free the deleted node
- Return the updated head

---

## Part E: Search and Counting

### Exercise 11: Search for an Element

Write a function:

```c
int search(Node* head, int key);
```

**Task:**
- Return `1` if the element is found
- Return `0` otherwise

---

### Exercise 12: Count the Number of Nodes

Write a function:

```c
int countNodes(Node* head);
```

**Task:**
- Return the total number of nodes in the circular linked list

---

## Part F: Sorting

### Exercise 13: Sort the Circular Linked List

Write a function:

```c
Node* sortList(Node* head);
```

**Task:**
- Sort the elements of the circular linked list in ascending order
- Maintain the circular structure after sorting
- Return the updated head

**Example:**

Input:

```text
40 10 30 20
```

Output:

```text
10 20 30 40
```

---

## Part G: Menu-Driven Program

### Exercise 14: Complete Program

Create a menu-driven program that supports the following operations:

```text
1. Insert at beginning
2. Insert at end
3. Insert at position
4. Delete from beginning
5. Delete from end
6. Delete by value
7. Delete at position
8. Traverse
9. Search
10. Count nodes
11. Sort list
12. Exit
```


