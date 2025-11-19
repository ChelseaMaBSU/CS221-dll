****************
* CS221 DoubleLinkedList
* CS221
* 11/13/2025
* Chelsea Ma
**************** 

OVERVIEW:

 The provided files implements a double-linked list data structure that supports the IndexedUnsortedList interface. This includes a fully functional ListIterator that allows modifaction and insertion operations in both forward and backward directions in lists.


INCLUDED FILES:

 * IUDoubleLinkedList.java - main implementation of the doubly-linked list
 * Node.java - node class supporting both next and previous references
 * IndexedUnsortedList.java - interface defining list operations
 * ListTester.java - comprehensive testing framework with 7,000+ test cases
 * README - this file


COMPILING AND RUNNING:

 From the directory contianing the source files, first compile the test driver class and all dependencies with the command: $javac ListTester.java. Then, run the compiled test suite with the command: $ java ListTester. 

 The console output will display test results that include which have passed and which have failed for each scenario that was tested. 


PROGRAM DESIGN AND IMPORTANT CONCEPTS:

 The IUDoubleLinkedList class uses a double-linked node structure, where each node maintains references to both next and previous node. This enables an efficient O(1) operation at both ends of the list and it supports traversal in either direction of a list.

 Some key design elements include the Node Structure, Head and Tail references of a list, a ListIterator implementation, and State Management. The Node class stores an element and maintains references to both nextNode and prevNode that will form a bidirectional chain. 
 
 In the IUDoubleLinkedList class there are multiple references to head and tail, which represent the first and last nodes. This helps each method to keep track of where the testing is happening whether it's an add or remove method, or an iterator method. 
 
 The ListIterator implements a full interface iterator in the DLLIterator class. This will support accessing next and previous nodes with next() and previous(), and modifications with add(), set(), and remove(). It also includes index tracking with the nextIndex() and previousIndex() methods. There are multiple exception throws for no such elements and concurrent modifications. This would include bounds detection. 

 The iterator in the IUDoubleLinkedList class carefully tracks the lastReturnedNode to support every operation in regards to remove() and set(), then resets the reference after add() operations. When a ListIterator is created at a specific index, the traversal between head or tail is reduced from an O(n) runtime to O(n/2).

 A critical algorithm in this project would be the remove() method. This method handles four distinct cases, which are removing the head or tail node, removing a middle node after the method next() was called, and removing a middle node after the method previous() was called. Each of these cases requires precise manipulation to keep track of iterator positioning to maintain the list integrity. 

 Some design strengths include operations that support traversal in a list from left to right and right to left, no extra array spaces, and a full ListIterator that enables flexible list manipulation. 

 There were improvements that could be implemented in the IUDoubleLinkedList class, such as methods utilizing the ListIterators for a more efficient and cleaner look. An example would be the get(int index) method, add(int index, T element), addToRear(), and addToFront() methods.

TESTING:

 The provided ListTester class tests a total of 7145 test cases that cover all list operations in multiple scenarios. These scenario tests cover list sizes that range from an empty list to a four element list with numerous state transitions. Each scenario represents a different sequence of operations that will result in a particular lsit state. 

 Each interface method is tested in the applicable scenario, and that includes add, remove, acess, modification, and iterator operations. These methods are demonstrated specifically as the add methods, remove methods, first, last, get, indexOf, set, and all iterator and ListIterator methods.

 As stated before, there are special edge case testing that relate to boundary conditions. This is applicable for empty and single-element list operations, operations at list boundaries, and invalid bounds to check if it's negative or greater than size. Alongside the edge case testing, exception testing was also utilized to validate that appropriate exceptions were thrown when needed. These exceptions included NoSuchElementException for invalid element access, IndexOutOfBoundsException, IllegalStateException, and ConcurrentModificationException.

 There were iterator state testing which tests the iterator's behavior across multiple states: before the first call to next() or previous(), after many combinations of next() and previous() calls, after the add(), set(), and remove operations, and the rest of the methods in each state. Concurrency tests are present in the ListTester that verify fail-fast behavior. This ensures that the ConcurrentModificationException is thrown correctly.

 No known bugs are issues remain in both the IUDoubleLinkedList and ListTester program. 


DISCUSSION:
 
 Discuss the issues you encountered during programming (development)
 and testing. What problems did you have? What did you have to research
 and learn on your own? What kinds of errors did you get? How did you 
 fix them?
 
 What parts of the project did you find challenging? Is there anything
 that finally "clicked" for you in the process of working on this project?

 The most challenging aspect of this project was implementing the methods correctly and the many tests in the ListTester class. Because of the immense amount of scenarios in ListTester, I found it difficult to keep track of what was added and where tests were supposed to be implemented to keep the code neat and organized. The ListIterator required more careful tracking of which direction the iterator was moving. I struggled with maintaining correct positioning in regards to nextNode and after a previous() call.

 Some key issues that I encountered were multiple bugs in my methoids and my Node class. Initially, my getPrevNode() method was returning nextNode instead of prevNode. This was a main cause in multiple test failures in my code. Initially, I forgot to throw some new ConcurrentModificationException checks to the nextIndex() and previousIndex() methods. This caused my concurrency tests to fail, which taught me that all iterator methods aren't just traversal and modification methods.

 In truth, I had to research most of the methods in this project. A handful of the methods were created as a group effort with the CS221 class. This did not spare me of bugs and gave me a promise of a fully functioning method. The tip of drawing out what each method will do to a list assisted me greatly because being able to visualize what is supposed to happen helped understand what line of code was supposed to be written next. I also learned the importance of the concurrent modification detections. Drilling into my brain to always include size, iterModCount and modCount checks clarified the importance of data structure consistency.

 A concept that finally "clicked" with me was understanding the iterator's position was between elements rather than being the element. After multiple examples in class and being reminded of the structure of lists, it made it less headache inducing. I struggled especially when methods included null and where nodes would point to in the head and tail positions. 

 This project helped me realize the importance of testing and how valuable it is. Implementing many scenario-based testing gave me the confidence that my code works and is able to test complex implementations. 
 
 
EXTRA CREDIT:

 No extra credit opportunities were attempted for this project.


----------------------------------------------------------------------------
