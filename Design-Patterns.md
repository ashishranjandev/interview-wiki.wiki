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

Factory Method is a creational design pattern that provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created.

Purpose
* Create objects of same type but having slightly different implementations.
* Hides complexity of object creation
* Client has no idea. How Objects are created.

Imagine a truck logistics company expanding to ships.
We will end up with pretty nasty code, riddled with conditionals that switch the behaviour depending on the class of transportation objects.

```mermaid
classDiagram
class Logistics
class RoadLogistics
class SeaLogistics
<<Interface>> Logistics

RoadLogistics <|-- Logistics : implements
SeaLogistics <|-- Logistics : implements

Logistics : +planDelivery()
Logistics : +createTransport()
RoadLogistics: createTransport()
SeaLogistics: createTransport()
```

We just moved the constructor call from one part of the program to another. However, consider this: now you can override the factory method in a subclass and change the class of products being created by the method.

subclasses may return different types of products only if these products have a common base class or interface. Also, the factory method in the base class should have its return type declared as this interface.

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

#### Where to use

The Factory Method separates product construction code from the code that actually uses the product. Therefore it’s easier to extend the product construction code independently from the rest of the code.
For example, to add a new product type to the app, you’ll only need to create a new creator subclass and override the factory method in it.


**Use the Factory Method when you want to provide users of your library or framework with a way to extend its internal components.**

Inheritance is probably the easiest way to extend the default behavior of a library or framework. But how would the framework recognize that your subclass should be used instead of a standard component?

The solution is to reduce the code that constructs components across the framework into a single factory method and let anyone override this method in addition to extending the component itself.

**Use the Factory Method when you want to save system resources by reusing existing objects instead of rebuilding them each time.**

Probably the most obvious and convenient place where this code could be placed is the constructor of the class whose objects we’re trying to reuse. However, a constructor must always return new objects by definition. It can’t return existing instances.

Therefore, you need to have a regular method capable of creating new objects as well as reusing existing ones. That sounds very much like a factory method.

Usage Examples
* Frameworks
* Calendar and Number format in Java

#### Advantages

* You avoid tight coupling between the creator and the concrete products.
* Single Responsibility Principle. You can move the product creation code into one place in the program, making the code easier to support.
* Open/Closed Principle. You can introduce new types of products into the program without breaking existing client code.

#### Disadvantages

* Complexity
* Time to set up Base
* We can't refactor into it

### Abstract Factory Pattern

Abstract Factory is a creational design pattern that lets you produce families of related objects without specifying their concrete classes.

Basically it is for a set of Objects that can belong to a family as well.
Like chair table and sofa that can belong to modern, victorian or art types.

In this case just having a single factory for chair, table and sofa is not enough. Instead we need 3 different factories for these types i.e. Victorian factory, Modern Factory -> that can have these creator methods i.e. createTable()

```mermaid
classDiagram
class GUIFactory
class ApplicationClientCode
ApplicationClientCode: factory GUIFactory
ApplicationClientCode: button Button
ApplicationClientCode: checkBox CheckBox
<<Interface>> GUIFactory
GUIFactory: +createButton()
GUIFactory: +createCheckBox()
class MacFactory
MacFactory --|> GUIFactory: Implements
class WinFactory
WinFactory --|> GUIFactory: Implements
MacFactory: +createButton()
WinFactory: +createCheckBox()
class WinCheckBox
class WinButton

WinButton <-- WinFactory
WinCheckBox <-- WinFactory

class MacCheckBox
class MacButton

MacButton <-- MacFactory
MacCheckBox <-- MacFactory

Button <-- WinButton
CheckBox <-- WinCheckBox
Button <-- MacButton
CheckBox <-- MacCheckBox

ApplicationClientCode --> GUIFactory : Create Button and CheckBox
```
#### Uses

**Use the Abstract Factory when your code needs to work with various families of related products, but you don’t want it to depend on the concrete classes of those products—they might be unknown beforehand or you simply want to allow for future extensibility.**

The Abstract Factory provides you with an interface for creating objects from each class of the product family.

In a well-designed program each class is responsible only for one thing. When a class deals with multiple product types, it may be worth extracting its factory methods into a stand-alone factory class or a full-blown Abstract Factory implementation.

##### How to Implement

* Map out a matrix of distinct product types versus variants of these products.

* Declare abstract product interfaces for all product types. Then make all concrete product classes implement these interfaces.

Declare the abstract factory interface with a set of creation methods for all abstract products.

Implement a set of concrete factory classes, one for each product variant.

Create factory initialization code somewhere in the app. It should instantiate one of the concrete factory classes, depending on the application configuration or the current environment. Pass this factory object to all classes that construct products.

Scan through the code and find all direct calls to product constructors. Replace them with calls to the appropriate creation method on the factory object.

#### Pros

 You can be sure that the products you’re getting from a factory are compatible with each other.
 You avoid tight coupling between concrete products and client code.
 Single Responsibility Principle. You can extract the product creation code into one place, making the code easier to support.
 Open/Closed Principle. You can introduce new variants of products without breaking existing client code.

#### Cons

The code may become more complicated than it should be, since a lot of new interfaces and classes are introduced along with the pattern.

### Singleton Pattern 
### Prototype Pattern 

Prototype is a creational design pattern that lets you copy existing objects without making your code dependent on their classes.

#### Problem

We have an object and we want to create a copy of it. <br/>
How? Create an object of the class and copy all fields. <br/>
Issues - 
1. there can be private fields
2. Some fields definition will be interface and we do not know the concrete class.

Prototype pattern **delegates the cloning process to the actual objects that are being cloned**. The pattern declares a common interface for all objects that support cloning. This interface lets you clone an object without coupling your code to the class of that object.

An object that supports cloning is called a prototype. 

```mermaid
classDiagram

class Client
class Prototype
<<Interface>> Prototype
Prototype: +clone()
class ConcretePrototype
ConcretePrototype: -field1
ConcretePrototype: +clone()

class SubclassPrototype
SubclassPrototype: -field2
SubclassPrototype: +clone()

Client --> Prototype
ConcretePrototype --|> Prototype: implements
SubclassPrototype --|> ConcretePrototype: implements
```

#### Usage

**Use the Prototype pattern when your code shouldn’t depend on the concrete classes of objects that you need to copy.**
This happens a lot when your code works with objects passed to you from 3rd-party code via some interface. The concrete classes of these objects are unknown, and you couldn’t depend on them even if you wanted to.
This interface makes the client code independent from the concrete classes of objects that it clones.

**Use the pattern when you want to reduce the number of subclasses that only differ in the way they initialize their respective objects.**

The Prototype pattern lets you use a set of pre-built objects configured in various ways as prototypes. Instead of instantiating a subclass that matches some configuration, the client can simply look for an appropriate prototype and clone it.

#### Pros and Cons

You can clone objects without coupling to their concrete classes.
<br/>(+) You can get rid of repeated initialization code in favor of cloning pre-built prototypes.
<br/>(+) You can produce complex objects more conveniently.
<br/>(+) You get an alternative to inheritance when dealing with configuration presets for complex objects.

<br/>(-)Cloning complex objects that have circular references might be very tricky.

### Builder Pattern 

Builder is a creational design pattern that lets you construct complex objects step by step. The pattern allows you to produce different types and representations of an object using the same construction code.



#### Why?

Imagine building an object of a class that can have multiple variants like house - might have garage, might have backyard.
Can we not create subclasses? - We might end up with lot of subclasses or constructors (with lot of null calls).

#### Solution
The Builder pattern suggests that you extract the object construction code out of its own class and move it to separate objects called builders.

```mermaid
classDiagram
class Product
class ApplicationClient
class Builder
<<Interface>> Builder
Builder: stepA()
Builder: stepB()
Builder: stepC()

ApplicationClient --> Builder

class ConcreteBuilder1

ConcreteBuilder1 --|> Builder : implements

ConcreteBuilder1: stepA()
ConcreteBuilder1: stepB()
ConcreteBuilder1: stepC()
ConcreteBuilder1: getResult()

class Product1
ConcreteBuilder1 --> Product : creates new Object
```

##### What are directors?
Directors are optional. Extract a series of calls to the builder steps you use to construct a product into a separate class called director. 



#### Uses

**Use the Builder pattern to get rid of a “telescoping constructor”.**

```java
class Pizza {
    Pizza(int size) { ... }
    Pizza(int size, boolean cheese) { ... }
    Pizza(int size, boolean cheese, boolean pepperoni) { ... }
```

Use the Builder pattern when you want your code to be able to create different representations of some product (for example, stone and wooden houses).

**Use the Builder to construct Composite trees or other complex objects.**

##### How ?
Make sure that you can clearly define the common construction steps for building all available product representations. Otherwise, you won’t be able to proceed with implementing the pattern.

Declare these steps in the base builder interface.

Create a concrete builder class for each of the product representations and implement their construction steps.

Don’t forget about implementing a method for fetching the result of the construction. The reason why this method can’t be declared inside the builder interface is that various builders may construct products that don’t have a common interface. Therefore, you don’t know what would be the return type for such a method. However, if you’re dealing with products from a single hierarchy, the fetching method can be safely added to the base interface.

Think about creating a director class. It may encapsulate various ways to construct a product using the same builder object.

The client code creates both the builder and the director objects. Before construction starts, the client must pass a builder object to the director. Usually, the client does this only once, via parameters of the director’s class constructor. The director uses the builder object in all further construction. There’s an alternative approach, where the builder is passed to a specific product construction method of the director.

The construction result can be obtained directly from the director only if all products follow the same interface. Otherwise, the client should fetch the result from the builder.

### Pros and Cons
(+) You can construct objects step-by-step, defer construction steps or run steps recursively. <br/>
(+) You can reuse the same construction code when building various representations of products. <br/>
(+) Single Responsibility Principle. You can isolate complex construction code from the business logic of the product. <br/>

(-) The overall complexity of the code increases since the pattern requires creating multiple new classes.

### Object Pool Pattern 



# Structural

Structural design patterns explain how to assemble objects and classes into larger structures, while keeping these structures flexible and efficient.

### Adapter Pattern 
Adapter is a structural design pattern that allows objects with incompatible interfaces to collaborate.

#### Problem

Lets say we are getting data in XML format but our analysis tools expects JSON.
We can change analysis tools - This can have two issues
* Changing the tool might break it somewhere
* What if source code for tool is not available

#### Solution
You can create an adapter. This is a special object that converts the interface of one object so that another object can understand it.

Adapters can not only convert data into various formats but can also help objects with different interfaces collaborate. Here’s how it works:<br/>

1. The adapter gets an interface, compatible with one of the existing objects.
2. Using this interface, the existing object can safely call the adapter’s methods.
3. Upon receiving a call, the adapter passes the request to the second object, but in a format and order that the second object expects.

#### Where to use

**Use the Adapter class when you want to use some existing class, but its interface isn’t compatible with the rest of your code.**
The Adapter pattern lets you create a middle-layer class that serves as a translator between your code and a legacy class, a 3rd-party class or any other class with a weird interface.

#### How to Implement

Make sure that you have at least two classes with incompatible interfaces:

A useful service class, which you can’t change (often 3rd-party, legacy or with lots of existing dependencies).
One or several client classes that would benefit from using the service class.
Declare the client interface and describe how clients communicate with the service.

Create the adapter class and make it follow the client interface. Leave all the methods empty for now.

Add a field to the adapter class to store a reference to the service object. The common practice is to initialize this field via the constructor, but sometimes it’s more convenient to pass it to the adapter when calling its methods.

One by one, implement all methods of the client interface in the adapter class. The adapter should delegate most of the real work to the service object, handling only the interface or data format conversion.

Clients should use the adapter via the client interface. This will let you change or extend the adapters without affecting the client code.

```mermaid
classDiagram
class Client
class Service
class Adapter
class ClientInterface
<<Interface>> ClientInterface
ClientInterface: +method(data)
Adapter: -adaptee Service
Adapter: +method(data)
Client --> ClientInterface
Adapter --> Service
Adapter --|> ClientInterface
Service: +serviceMethod(specialData)
```

#### Pros and Cons

(+) Single Responsibility Principle. You can separate the interface or data conversion code from the primary business logic of the program.<br/>
(+) Open/Closed Principle. You can introduce new types of adapters into the program without breaking the existing client code, as long as they work with the adapters through the client interface. <br/>
(-) The overall complexity of the code increases because you need to introduce a set of new interfaces and classes. Sometimes it’s simpler just to change the service class so that it matches the rest of your code.

### Bridge Pattern 



### Composite Pattern 
### Decorator Pattern 
### Facade Pattern 
### Flyweight Pattern 

fit more objects into the available amount of RAM by sharing common parts of state between multiple objects instead of keeping all of the data in each object.

### Proxy Pattern

#### Problem

Lets create a game with multiple balls approaching the subject. Even if each ball is same they will occupy separate space in RAM.
More number of similar object .. more RAM used.

#### Solution

We identify the fields that are common among large number of objects(intrinsic state) and move them out while keeping fields that are unique to the objects() i.e. coordinates.

The Flyweight pattern suggests that you stop storing the extrinsic state inside the object.
Where does the extrinsic state move to? Some class should still store it, right? In most cases, it gets moved to the container object, which aggregates objects before we apply the pattern.

A more elegant solution is to create a separate context class that would store the extrinsic state along with reference to the flyweight object. This approach would require having just a single array in the container class.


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

