### Why Design patterns?

We face difficulty converting or model real world problems to object oriented design.
As we should not reinvent the wheel. There are solution which have been tried and tested over a period of time by developers.
We can solve complex and classic problems in software world.

Also helpful in discussing solutions with peers or stakeholders. 

### What are design patterns?

Each pattern describes a problem which occurs over and
over again in our environment, and then describes the core of the solution to that
problem, in such a way that you can use this solution a million times over, without ever
doing it the same way twice

### Parts of Design Pattern

* Name - helpful in discussing solutions with peers or stakeholders
* Problem
* Solution
* Consequences - Where to use and where not to use.


### Parameters of Classification

1. Purpose

* Creational - Used for creating objects and classes <br/>
Classes - Factory Method <br/>
Objects - Others <br/>
* Structural - Structuring more than one classes including inheritance and Interface Segregation <br/>
Classes - Adapter Classes <br/>
Objects - Others <br/>
* Behavioural - Setting up communication patterns between objects. <br/>
Classes - Interpreter Method, Template Pattern <br/>
Objects - Others <br/>

# Creational



### Abstract Factory Pattern 
### Factory Pattern 

Purpose
* Create objects of same type but having slightly different implementations.
* Hides complexity of object creation
* Client has no idea. How Objects are created.

```mermaid
classDiagram

FactoryClass <|-- ConcreteClass : Inherit
<<Interface>> FactoryClass
FactoryClass: +factoryMethod()
<<Class>> ConcreteClass

ConcreteClass: -factoryMethod() { // Implementation }

note for FactoryClass "Abstract Interface"
note for ConcreteClass "Real Implementation"

```

Usage
* Frameworks
* Calendar and Number format in Java

Advantages

* Guarantees Abstraction
* Code is flexible and Adaptable
* Useful for Frameworks

Disadvantages

* Complexity
* Time to set up Base
* We can't refactor into it

### Singleton Pattern 
### Prototype Pattern 
### Builder Pattern 
### Object Pool Pattern 
### Structural Pattern 



# Structural



### Adapter Pattern 
### Bridge Pattern 
### Composite Pattern 
### Decorator Pattern 
### Facade Pattern 
### Flyweight Pattern 

fit more objects into the available amount of RAM by sharing common parts of state between multiple objects instead of keeping all of the data in each object.

### Proxy Pattern

# Behavioural

### Chain of Responsibility 
### Command Pattern 
### Interpreter Pattern 
### Iterator Pattern 
### Mediator Pattern 
### Memento Pattern 
### Observer Pattern 
### State Pattern 
### Strategy Pattern 
### Template Pattern

