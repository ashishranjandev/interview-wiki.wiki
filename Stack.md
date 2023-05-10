.


### Monotonic Stack

A monotonic stack is a stack data structure that is used to solve problems related to finding the next greater or smaller element in an array. It is a variation of the regular stack data structure that maintains either an increasing or decreasing order of elements.



As we need monotonically increasing stack, we should not have a smaller element at top of a bigger element.
So Iterate the given list of elements one by one :<br/>
    Before pushing into the stack, POP all the elements till either of one condition fails:<br/>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. Stack is not empty<br/>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. Stack’s top is bigger than the element to be inserted.<br/>
     Then push the element into the stack.<br/>