The Linked List library (at this point) only exists because eventing wanted linked list for super fast timers. It implements a super basic doubly linked list. 

### Important notes
In the process of adding an object to the list, the properties _llprev (which refers to the previous list item) and _llnext (which refers to the next list item) are added to the object. As such, only tables are able to be added to the list. Additionally, an object cannot be in 2 linked lists at the same time. Doing so would magically entangle both the lists, which is a Very Bad Thing.

# API
## Properties
### LinkedList.first: *table*
First thing in the list.

### LinkedList.last: *table*
Last thing in the list.

### LinkedList.length: *int*
How many things are in the list.

## Methods
### LinkedList:create()
Creates a linked list.

### LinkedList:prepend(*table* obj)
Inserts something into the list before everything else.

### LinkedList:append(*table* obj)
Inserts something into the list after everything else.

### LinkedList:insertAfter(*table* obj1, *table* obj2)
Inserts obj2 immediately after obj1 in the list. obj1 must already be in the list or bad things happen.
If obj1 is nil then obj2 gets prepended to the list instead.

### LinkedList:insertBefore(*table* obj1, *table* obj2)
Inserts obj2 immediately before obj1 in the list. See above.
If obj1 is nil then obj2 gets appended to the list instead.

### LinkedList:remove(*table* obj)
Removes something from the list. Obviously the thing must exist, or the entire list will magically stop existing.
