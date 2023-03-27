#### Why Lambdas?

Suppose we have a filtering logic.

To support too many filtering logic we would have to write the entire functions. Even though it is the filtering function that is different.

If the filtering is happening on a flag we can pass that flag, but how to pass a behaviour.

#### Any Alternative?
Alternative is to create and Interface with filter function and implement it in filtering function using anonymous class.

Better way is to pass the filtering function. Hence Lambdas.

#### What is Lambda?

Enable to treat functionality as a method argument, or code as data. A function that can be created without belonging to any class.

#### Functional Interface

To enforce that the interface can only have 1 method. So that we can implement it as lambda. We annotate @Functional Interface. 

#### Using Lambdas in Comparators
#### Rules of Lambda Expressions & Type Inference 
#### Lambda Expression Type Checking
#### The this Context and using Local Variables
#### Value Capture
#### Value Capture with Reference Values
####  The Predicate Class
#### Combining Predicates
#### The Consumer Interface
#### Chaining Consumers
#### The Supplier Interface 
#### The Function Interface
#### Composing Functions
#### Functional Interfaces with Primitive Support
#### Method References
