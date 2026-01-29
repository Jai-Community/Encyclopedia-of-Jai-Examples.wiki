# Linked List

A linked list is a data structure in which elements are not stored such that elements can be randomly accessed in a contiguous memory block, but rather each node in a linked list points to the next. A linked list is a collection of nodes that allows for efficient insertion or removal of elemnts from any position in a sequence during iteration.

In Jai, we can define a linked list using the following syntax:
```
Node :: struct {
    data: int;
    next: *Node;
}
```

And we can create a simple printing function for a linked list like this:
```
print_linked_list :: (node: *Node) {
    print("[");
    while node {
        print("%, ", node.data);
        node = node.next;
    }
    print("]\n");
}
```

## Appending Front
Unlike adding to the back, appending to the front is a quick four lines of code. 
```
append_front :: (head: **Node, data: int) {
    new_node := New(Node);
    new_node.data = data;
    new_node.next = head.*;
    head.* = new_node;
}
```

## Appending Back
This is a function to append an element to the end of a linked list. We initialize the element, traverse to the end, and append to the end. 
```
// create a node at the end of the list.
append :: (head: *Node, data: int) {
    assert(head != null);
    // initialize new node to append.
    new_node := New(Node);
    new_node.data = data;
    new_node.next = null;

    // traverse to the end of linked list.
    while(head.next) {
        head = head.next;
    }

    // append to the end of linked list.
    head.next = new_node;
}
```

## Removing Elements
A function to remove all elements of a particular value from a linked list.
```
remove_value :: (head: *Node, value: int) {
    if !head return;
    previous := head;
    current  := previous.next;
    while current {
        if current.data == value {
            previous.next = current.next;
        } else {
            previous = previous.next;
        }
        current = current.next;
    }
}
```

# Binary Search Tree
A binary tree is a hierarchical data structure where each node has at most two children: a left child and a right child. In Jai, we can implement this elegantly using structs and pointers.

```
Tree :: struct {
    data: int;
    left:  *Tree;
    right: *Tree;
}
```

## Creating a New Node
This function allocates a new tree node on the heap and initializes it with the given value.
```
create_node :: (value: int) -> *Tree {
    node := New(Tree);
    node.data = value;
    node.left = null;
    node.right = null;
    return node;
}
```

## Inserting into a Binary Search Tree
For a binary search tree (BST), we maintain the property that all values in the left subtree are less than the node's value, and all values in the right subtree are greater.
```
insert :: (root: **Tree, value: int) {
    // If tree is empty, create the root
    if !root.* {
        root.* = create_node(value);
        return;
    }
    
    // Recursively find the correct position
    if value < root.*.data {
        insert(*root.*.left, value);
    } else if value > root.*.data {
        insert(*root.*.right, value);
    }
    // If value equals data, we don't insert duplicates
}
```

## In Order Traversal

This traversal visits nodes in sorted order for a BST.

```
traverse_inorder :: (root: *Tree) {
    if !root return;
    
    traverse_inorder(root.left);
    print("% ", root.data);
    traverse_inorder(root.right);
}
```

## Pre-Order Traversal
This traversal visits nodes starting from the root, doing the left side, and then the right side of the Binary Search Tree.
```
traverse_preorder :: (root: *Tree) {
    if !root return;
    
    print("% ", root.data);
    traverse_preorder(root.left);
    traverse_preorder(root.right);
}
```

## Post-Order Traversal
This traversal visits nodes starting from the left side, the right side, and then the root of the Binary Search Tree.
```
traverse_postorder :: (root: *Tree) {
    if !root return;
    
    traverse_postorder(root.left);
    traverse_postorder(root.right);
    print("% ", root.data);
}
```

## Find a Value in the Binary Search Tree
This function searches for whether a node with a particular value appears in the binary search tree. It returns `null` if a value is not found. This performs a search in logarithmic time O(log n).

```
search :: (root: *Tree, value: int) -> *Tree {
    // Base cases: empty tree or value found
    if !root || root.data == value {
        return root;
    }
    
    // Value is smaller, search left subtree
    if value < root.data {
        return search(root.left, value);
    }
    
    // Value is larger, search right subtree
    return search(root.right, value);
}
```

## Finding the Minimum of the Binary Search Tree

This function finds the tree node with the smallest value of a binary search tree.
```
find_minimum :: (root: *Tree) -> *Tree {
    if !root return null;
    
    // Keep going left until we can't anymore
    while root.left {
        root = root.left;
    }
    return root;
}
```

## Finding the Maximum of the Binary Search Tree
This function finds the tree node with the largest value of a binary search tree.

```
find_maximum :: (root: *Tree) -> *Tree {
    if !root return null;
    
    // Keep going right until we can't anymore
    while root.right {
        root = root.right;
    }
    return root;
}
```

## Remove element from Binary Search Tree
Deletion is the most complex operation. We need to handle three cases:
* Node has no children (leaf node)
* Node has one child
* Node has two children
```
delete :: (root: **Tree, value: int) {
    if !root.* return;
    
    // Find the node to delete
    if value < root.*.data {
        delete(*root.*.left, value);
    } else if value > root.*.data {
        delete(*root.*.right, value);
    } else {
        // Found the node to delete
        node := root.*;
        
        // Case 1: No children (leaf node)
        if !node.left && !node.right {
            free(node);
            root.* = null;
        }
        // Case 2: Only right child
        else if !node.left {
            root.* = node.right;
            free(node);
        }
        // Case 2: Only left child
        else if !node.right {
            root.* = node.left;
            free(node);
        }
        // Case 3: Two children
        else {
            // Find the minimum value in right subtree (in-order successor)
            successor := find_minimum(node.right);
            
            // Copy the successor's value to this node
            node.data = successor.data;
            
            // Delete the successor
            delete(*node.right, successor.data);
        }
    }
}
```

## Counting Binary Search Tree Nodes

This function traverses the tree, recursively counting the number of nodes in the left and right sub-trees.
```
count_nodes :: (root: *Tree) -> int {
    if !root return 0;
    return 1 + count_nodes(root.left) + count_nodes(root.right);
}
```

## Finding Binary Search Tree Height

This function finds the height of a tree. The height of a tree is the length of the path from the root to the deepest node in the tree.

```
height :: (root: *Tree) -> int {
    if !root return 0;
    
    left_height := height(root.left);
    right_height := height(root.right);
    
    return 1 + max(left_height, right_height);
}

max :: (a: int, b: int) -> int {
    if a > b return a;
    return b;
}
```

## Free the Tree

This function frees up the entire binary search tree. We recursively traverse the left and right subtrees of the root, freeing up the subtrees. At the end, we free up the root. It is best to set a fixed lifetime for the tree, allocate the tree in a temporary storage arena allocator, and free up the entire tree using `reset_temporary_storage();`. This function could be useful if the program logic is such that lifetimes of pointers is hard to track.

```
free_tree :: (root: *Tree) {
    if !root return;
    
    // Free children first (post-order)
    free_tree(root.left);
    free_tree(root.right);
    
    // Then free this node
    free(root);
}
```