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

## Appending to the Front
Unlike adding to the back, appending to the front is a quick four lines of code. 
```
append_front :: (head: **Node, data: int) {
    new_node := New(Node);
    new_node.data = data;
    new_node.next = head.*;
    head.* = new_node;
}
```

## Appending to the Back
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