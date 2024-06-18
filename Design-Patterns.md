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

Singleton is a creational design pattern that lets you ensure that a class has only one instance, while providing a global access point to this instance.

#### Problem

1. **Ensure that a class has just a single instance.** Most common reason for this is to control access to some shared resource—for example, a database or a file.
2. **Provide a global access point to that instance.** 

##### Solution

* Make the default constructor private, to prevent other objects from using the new operator with the Singleton class.
* Create a static creation method that acts as a constructor. Under the hood, this method calls the private constructor to create an object and saves it in a static field. All following calls to this method return the cached object.

The structure of the Singleton pattern
```mermaid
classDiagram
Singleton <|-- Client : getInstance()

class Singleton {
  Singleton instance
  getInstance()
}
```

Use the Singleton pattern when a class in your program should have just a single instance available to all clients; for example, a single database object shared by different parts of the program.

Use the Singleton pattern when you need stricter control over global variables.
_you can always adjust this limitation and allow creating any number of Singleton instances. _

##### Implementation

1. Add a private static field to the class for storing the singleton instance.
2. Declare a public static creation method for getting the singleton instance.
3. Implement “lazy initialization” inside the static method. It should create a new object on its first call and put it into the static field. The method should always return that instance on all subsequent calls.
4. Make the constructor of the class private. The static method of the class will still be able to call the constructor, but not the other objects.
5. Go over the client code and replace all direct calls to the singleton’s constructor with calls to its static creation method.

##### Pros

* You can be sure that a class has only a single instance.
* You gain a global access point to that instance.
* The singleton object is initialized only when it’s requested for the first time.

##### Cons

* Violates the Single Responsibility Principle. The pattern solves two problems at the time.
* The Singleton pattern can mask bad design, for instance, when the components of the program know too much about each other.
* special treatment in a multithreaded environment
* Difficult to write test cases since it cannot be inherited.

##### Relations

A [Facade]class can often be transformed into a [Singleton]since a single facade object is sufficient in most cases.

[Flyweight] would resemble [Singleton]if you somehow managed to reduce all shared states of the objects to just one flyweight object. But there are two fundamental differences between these patterns:

There should be only one Singleton instance, whereas a Flyweight class can have multiple instances with different intrinsic states.
The Singleton object can be mutable. Flyweight objects are immutable.
[Abstract Factories], [Builders] and [Prototypes] can all be implemented as [Singletons].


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

lets you split a large class or a set of closely related classes into two separate hierarchies—abstraction and implementation—which can be developed independently of each other.

#### Purpose

Lets say we have subclasses of shape -> Square and Circle and we want to add 2 colours in it. 
Then we would have to create 4 more subclasses.
If we add more colour it will get multiplied with all shapes and if we want to add 1 more shape we would multiply with all colours.

Too many Sublcasses!

#### Solution

From Inheritance to Composition

```mermaid
classDiagram
class Shape
class Color
class Circle
class Square


class Red
class Blue

Shape --* Color
Circle --|> Shape
Square --|> Shape
Red --|> Color
Blue --|> Color
```
Separate out **implementations** and **abstractions** into their own hierarchy. We need a bridge between implementation and abstraction.

E.g. for Web App -> GUI is abstraction while API is implementation. 

#### Structure and Pseudocode

```mermaid
classDiagram
class Remote
class Device
<<Interface>> Device
class CheapRemote
class AdvancedRemote
class TV
class Radio

class Remote {
volumeDown()
volumeUp()
}

class Device {
    setVolume(int volume)
setChannel(int frequency)
    getVolume()
}

class AdvancedRemote{
     mute()
}

Remote --* Device
CheapRemote --|> Remote
AdvancedRemote --|> Remote
TV --|> Device
Radio --|> Device
```


```java
tv = new Tv()
remote = new RemoteControl(tv)
remote.togglePower()

radio = new Radio()
remote = new AdvancedRemoteControl(radio)
```

#### When to use?

* organize a monolithic class that has several variants of some functionality (if the class can work with various DB syntax)
* extend a class in several orthogonal (independent) dimensions.
* able to switch implementations at runtime - (this is mainly for strategy but can be done using bridge).

#### How to use?

#### Pros and Cons

(+)  You can create platform-independent classes and apps.<br/>
(+)  The client code works with high-level abstractions. It isn’t exposed to the platform details.<br/>
(+)  Open/Closed Principle. You can introduce new abstractions and implementations independently from each other.<br/>
(+)  Single Responsibility Principle. You can focus on high-level logic in the abstraction and on platform details in the implementation.<br/>

(-)  You might make the code more complicated by applying the pattern to a highly cohesive class.<br/>

##### Comparison with other Patterns

Bridge is usually designed up-front, letting you develop parts of an application independently of each other. On the other hand, Adapter is commonly used with an existing app to make some otherwise-incompatible classes work together nicely.<br/>

Bridge, State, Strategy (and to some degree Adapter) have very similar structures. Indeed, all of these patterns are based on composition, which is delegating work to other objects. However, they all solve different problems. A pattern isn’t just a recipe for structuring your code in a specific way. It can also communicate to other developers the problem the pattern solves.<br/>

You can use Abstract Factory along with Bridge. This pairing is useful when some abstractions defined by Bridge can only work with specific implementations. In this case, Abstract Factory can encapsulate these relations and hide the complexity from the client code.<br/>

You can combine Builder with Bridge: the director class plays the role of the abstraction, while different builders act as implementations.<br/>

### Composite Pattern 

Composite is a structural design pattern that lets you compose objects into tree structures and then work with these structures as if they were individual objects.

#### Purpose

For example, imagine that you have two types of objects: Products and Boxes. A Box can contain several Products as well as a number of smaller Boxes. These little Boxes can also hold some Products or even smaller Boxes, and so on.

How to calculate price of the order?

##### Solution

Let both implement a same interface with getPrice() as abstract method.
Product will tell its price while the boxes can internally run this method to getPrice of its contents.

The greatest benefit of this approach is that you don’t need to care about the concrete classes of objects that compose the tree. You don’t need to know whether an object is a simple product or a sophisticated box. You can treat them all the same via the common interface.

Composite pattern lets you implement stacking of geometric shapes in a graphical editor.

```mermaid
classDiagram
class Graphic
<<Interface>> Graphic


class Dot
class Circle

Dot : +move()
Dot : +draw()

Graphic : +move()
Graphic : +draw()

class compoundGraphic {
Graphic[] children

move()
draw() // Internally will handle draw for all children
}

Dot --|> Graphic
compoundGraphic --|> Graphic
Circle --|> Dot
```

##### Where to use

* implement a tree-like object structure.
* client should treat both simple and complex elements uniformly.

##### Pros and Cons

(+). You can work with complex tree structures more conveniently: use polymorphism and recursion to your advantage.
 Open/Closed Principle.
(+). You can introduce new element types into the app without breaking the existing code, which now works with the object tree.

##### Comparison

You can use Builder when creating complex Composite trees because you can program its construction steps to work recursively.

Chain of Responsibility is often used in conjunction with Composite. In this case, when a leaf component gets a request, it may pass it through the chain of all of the parent components down to the root of the object tree.

You can use Iterators to traverse Composite trees.

You can use Visitor to execute an operation over an entire Composite tree.

You can implement shared leaf nodes of the Composite tree as Flyweights to save some RAM.

Composite and Decorator have similar structure diagrams since both rely on recursive composition to organize an open-ended number of objects.

A Decorator is like a Composite but only has one child component. There’s another significant difference: Decorator adds additional responsibilities to the wrapped object, while Composite just “sums up” its children’s results.

However, the patterns can also cooperate: you can use Decorator to extend the behavior of a specific object in the Composite tree.

Designs that make heavy use of Composite and Decorator can often benefit from using Prototype. Applying the pattern lets you clone complex structures instead of re-constructing them from scratch.


### Decorator Pattern 

attach new behaviors to objects by placing these objects inside special wrapper objects that contain the behaviors.

#### Problem

Let us say we have notification service.
Later we came up with multiple channels - e.g. sms, push, slack.
But tomorrow we want more channels and we want more combination of notifications e.g. sms+email.

The number of subclasses will increase rapidly.

#### Solution

Use Aggregator/Composition instead of Inheritance. 

Create a wrapper class with wrapee as a field and the wrapper class still implements the wrapee interface.
So we can call them in series.

```java
notifierStack1 = new Notifier()
if (isSMS)
notifierStack2 = new SMSDecorator(notifierStack1);
if (isEmail)
notifierStack3 = new EmailDecorator(notifierStack2);

notifierStack3.send(); // This will send SMS and Email both
```

#### PsuedoCode

```mermaid
---
title: Datasource Decorator PseudoCode
---
classDiagram


class DataSource
<<interface>> DataSource
DataSource : +writeData()
DataSource : +readData()

class DataSourceBaseDecorator

DataSource <|-- DataSourceBaseDecorator

DataSourceBaseDecorator : +DataSource wrapee
DataSourceBaseDecorator : +writeData()
DataSourceBaseDecorator : +readData()

class EncryptionDecorator
EncryptionDecorator <|-- DataSourceBaseDecorator
EncryptionDecorator : +writeData()
EncryptionDecorator : +readData()

note for EncryptionDecorator "writeData() would encrypt the data and then call writeData() of wrapee class"
note for EncryptionDecorator "read() would decrypt the data and then call read() of wrapee class"

class CompressionDecorator
CompressionDecorator <|-- DataSourceBaseDecorator
CompressionDecorator : +writeData()
CompressionDecorator : +readData()

```

```java
class Application is
    method dumbUsageExample() is
        source = new FileDataSource("somefile.dat")
        source.writeData(salaryRecords)
        // The target file has been written with plain data.

        source = new CompressionDecorator(source)
        source.writeData(salaryRecords)
        // The target file has been written with compressed
        // data.

        source = new EncryptionDecorator(source)
        // The source variable now contains this:
        // Encryption > Compression > FileDataSource
        source.writeData(salaryRecords)
        // The file has been written with compressed and
        // encrypted data.
```

#### When to use

Use the Decorator pattern when you need to be able to assign extra behaviors to objects at runtime without breaking the code that uses these objects.<br/>
Use the pattern when it’s awkward or not possible to extend an object’s behavior using inheritance.<br/>

#### Pros 
 You can extend an object’s behavior without making a new subclass.<br/>
 You can add or remove responsibilities from an object at runtime.<br/>
 You can combine several behaviors by wrapping an object into multiple decorators.<br/>
 Single Responsibility Principle. You can divide a monolithic class that implements many possible variants of behavior into several smaller classes.

### Facade Pattern 

#### Problem 

Working with a library with multiple moving pieces. Need to take care of library's dependencies. Instead SDK prepare ready to use method that user can use.<br/> Reduces complexity. <br/> Code is not dependent on SDK.

##### Real-World Analogy

Operator we talk to while placing an order is a facade to all services and departments of the shop. The operator provides you with a simple voice interface to the ordering system, payment gateways, and various delivery services.

```mermaid
classDiagram
    class VideoConverterFacade {
        +convertVideo(fileName: String, format: String): File
    }
    
    class VideoFile {
        -fileName: String
        -format: String
        +getFileName(): String
        +getFormat(): String
    }
    
    class CodecFactory {
        +extract(file: VideoFile): Codec
    }
    
    class Codec {
        +type: String
    }
    
    class MPEG4CompressionCodec extends Codec {
        +type: String = "mpeg4"
    }
    
    class OggCompressionCodec extends Codec {
        +type: String = "ogg"
    }
    
    class BitrateReader {
        +read(file: VideoFile, codec: Codec): VideoFile
        +convert(buffer: VideoFile, codec: Codec): VideoFile
    }
    
    class AudioMixer {
        +fix(video: VideoFile): VideoFile
    }

    VideoConverterFacade --> VideoFile
    VideoConverterFacade --> CodecFactory
    VideoConverterFacade --> BitrateReader
    VideoConverterFacade --> AudioMixer

    CodecFactory --> Codec
    CodecFactory --> MPEG4CompressionCodec
    CodecFactory --> OggCompressionCodec
    BitrateReader --> VideoFile
    AudioMixer --> VideoFile

```

#### Applicability

* The Facade attempts to fix this problem by providing a shortcut to the most-used features of the subsystem which fit most client requirements.
* Create facades to define entry points to each level of a subsystem. You can reduce coupling between multiple subsystems by requiring them to communicate only through facades.

#### Pros and Cons
* (+) You can isolate your code from the complexity of a subsystem.
* (-) A facade can become a god object coupled to all classes of an app.

#### Comparison
* Facade defines a new interface for existing objects, whereas Adapter tries to make the existing interface usable. Adapter usually wraps just one object, while Facade works with an entire subsystem of objects.
* Abstract Factory can serve as an alternative to Facade when you only want to hide the way the subsystem objects are created from the client code.
* Flyweight shows how to make lots of little objects, whereas Facade shows how to make a single object that represents an entire subsystem.
* Facade and Mediator have similar jobs: they try to organize collaboration between lots of tightly coupled classes.
* Facade defines a simplified interface to a subsystem of objects, but it doesn’t introduce any new functionality. The subsystem itself is unaware of the facade. Objects within the subsystem can communicate directly.
* Mediator centralizes communication between components of the system. The components only know about the mediator object and don’t communicate directly.
A Facade class can often be transformed into a Singleton since a single facade object is sufficient in most cases.
* Facade is similar to Proxy in that both buffer a complex entity and initialize it on its own. Unlike Facade, Proxy has the same interface as its service object, which makes them interchangeable.

### Flyweight Pattern 

fit more objects into the available amount of RAM by sharing common parts of state between multiple objects instead of keeping all of the data in each object.

#### Problem

Lets create a game with multiple balls approaching the subject. Even if each ball is same they will occupy separate space in RAM.
More number of similar object .. more RAM used.

#### Solution

We identify the fields that are common among large number of objects(intrinsic state) and move them out while keeping fields that are unique to the objects() i.e. coordinates.

The Flyweight pattern suggests that you stop storing the extrinsic state inside the object.
Where does the extrinsic state move to? Some class should still store it, right? In most cases, it gets moved to the container object, which aggregates objects before we apply the pattern.

A more elegant solution is to create a separate context class that would store the extrinsic state along with reference to the flyweight object. This approach would require having just a single array in the container class.



### Proxy Pattern

# Behavioural



### Chain of Responsibility 

#### Example Scenario
Consider a support ticket system where a customer issue can be handled by various support levels: basic support, advanced support, and technical support.

* BasicSupportHandler: Handles simple customer issues.
* AdvancedSupportHandler: Handles more complex issues that BasicSupportHandler cannot solve.
* TechnicalSupportHandler: Handles technical issues that require specialized knowledge.
If a customer's issue is not resolved at the basic level, it gets escalated to the advanced level, and if it's still unresolved, it gets escalated to the technical level.



```mermaid
classDiagram
    class Request {
        +type: String
        +data: String
    }

    class Handler {
        -nextHandler: Handler
        +setNext(handler: Handler): Handler
        +handleRequest(request: Request): void
    }

    class ConcreteHandler1 {
        +handleRequest(request: Request): void
    }

    class ConcreteHandler2 {
        +handleRequest(request: Request): void
    }

    class ConcreteHandler3 {
        +handleRequest(request: Request): void
    }

    Request --> Handler
    Handler <|-- ConcreteHandler1
    Handler <|-- ConcreteHandler2
    Handler <|-- ConcreteHandler3

    Handler --> Handler

```

#### Applications

* Use the Chain of Responsibility pattern when your program is expected to process different kinds of requests in various ways, but the exact types of requests and their sequences are unknown beforehand.
* Use the pattern when it’s essential to execute several handlers in a particular order.
* Use the CoR pattern when the set of handlers and their order are supposed to change at runtime.

#### Pros

* You can control the order of request handling.
* Single Responsibility Principle. You can decouple classes that invoke operations from classes that perform operations.
*  Open/Closed Principle. You can introduce new handlers into the app without breaking the existing client code.
* (-) Some requests may go unhandled.





### Command Pattern 

The Command pattern is a behavioral design pattern that encapsulates a request as an object, thereby allowing you to parameterize clients with different requests, queue or log requests, and support undoable operations.

1. Command Interface: Declares an interface for executing an operation.
2. Concrete Commands: Implement the Command interface and define a binding between a receiver object and an action. Implements the execute() method by invoking the corresponding operation(s) on Receiver.
3. Invoker: Asks the command to carry out the request.
4. Receiver: Knows how to perform the operations associated with carrying out a request. Any class may serve as a Receiver.
5. Client: Creates a ConcreteCommand object and sets its receiver.

```mermaid
classDiagram
    class Command {
        +execute(): void
    }

    class ConcreteCommand {
        -receiver: Receiver
        +ConcreteCommand(receiver: Receiver)
        +execute(): void
    }

    class Invoker {
        -command: Command
        +setCommand(command: Command): void
        +executeCommand(): void
    }

    class Receiver {
        +action(): void
    }

    Command <|-- ConcreteCommand
    ConcreteCommand --> Receiver
    Invoker --> Command

```

##### Problem It Solves
The Command pattern addresses several problems:

* Decoupling the sender and receiver: The object that sends the request (Invoker) is decoupled from the object that knows how to perform the request (Receiver).
* Parameterizing objects with operations: You can parameterize objects with operations by creating command objects that encapsulate the operations.
* Supporting undo and redo: Commands can be stored and executed later, which is useful for implementing undo/redo functionality.
* Supporting logging and transactional behavior: Commands can be logged, enabling transactional behavior where a series of commands can be replayed if necessary.

##### When to Use It
* Undo/Redo functionality: When you need to support undo and redo operations.
* Queueing requests: When you need to queue operations and execute them at a later time.
* Macro recording: When you need to record and execute a sequence of operations.
* Decoupling senders and receivers: When you need to decouple the sender of a request from its receiver, especially if the receiver can be replaced or extended without changing the sender.



```java
// Command Interface
interface Command {
    void execute();
    void undo();
}

// Concrete Command for typing text
class TypeTextCommand implements Command {
    private String text;
    private TextEditor editor;

    public TypeTextCommand(TextEditor editor, String text) {
        this.editor = editor;
        this.text = text;
    }

    @Override
    public void execute() {
        editor.type(text);
    }

    @Override
    public void undo() {
        editor.delete(text.length());
    }
}

// Receiver
class TextEditor {
    private StringBuilder content = new StringBuilder();

    public void type(String text) {
        content.append(text);
    }

    public void delete(int length) {
        content.delete(content.length() - length, content.length());
    }

    public String getContent() {
        return content.toString();
    }
}

// Invoker
class TextEditorInvoker {
    private Stack<Command> commandHistory = new Stack<>();

    public void executeCommand(Command command) {
        command.execute();
        commandHistory.push(command);
    }

    public void undoCommand() {
        if (!commandHistory.isEmpty()) {
            Command command = commandHistory.pop();
            command.undo();
        }
    }
}

// Client
public class Main {
    public static void main(String[] args) {
        TextEditor editor = new TextEditor();
        TextEditorInvoker invoker = new TextEditorInvoker();

        Command typeHello = new TypeTextCommand(editor, "Hello");
        Command typeWorld = new TypeTextCommand(editor, " World");

        invoker.executeCommand(typeHello);
        invoker.executeCommand(typeWorld);

        System.out.println(editor.getContent()); // Output: Hello World

        invoker.undoCommand();
        System.out.println(editor.getContent()); // Output: Hello

        invoker.undoCommand();
        System.out.println(editor.getContent()); // Output: 
    }
}

```

### Interpreter Pattern 
### Iterator Pattern 

The main idea of the Iterator pattern is to extract the traversal behavior of a collection into a separate object called an iterator.

```mermaid
classDiagram
    class TreeNode {
        +value: int
        +left: TreeNode
        +right: TreeNode
        +TreeNode(value: int)
    }
    
    class TreeCollection {
        +root: TreeNode
        +TreeCollection(root: TreeNode)
        +createDFSIterator(): Iterator
        +createBFSIterator(): Iterator
    }
    
    class Iterator {
        <<interface>>
        +hasNext(): bool
        +next(): int
    }

    class DFSIterator {
        -stack: Stack~TreeNode~
        +DFSIterator(root: TreeNode)
        +hasNext(): bool
        +next(): int
    }
    
    class BFSIterator {
        -queue: Queue~TreeNode~
        +BFSIterator(root: TreeNode)
        +hasNext(): bool
        +next(): int
    }

    TreeNode --> TreeCollection : contains
    TreeCollection --> Iterator : creates
    Iterator <|.. DFSIterator : implements
    Iterator <|.. BFSIterator : implements
    DFSIterator --> TreeNode : uses
    BFSIterator --> TreeNode : uses

```

```
// The collection interface must declare a factory method for
// producing iterators. You can declare several methods if there
// are different kinds of iteration available in your program.
interface SocialNetwork is
    method createFriendsIterator(profileId):ProfileIterator
    method createCoworkersIterator(profileId):ProfileIterator


// Each concrete collection is coupled to a set of concrete
// iterator classes it returns. But the client isn't, since the
// signature of these methods returns iterator interfaces.
class Facebook implements SocialNetwork is
    // ... The bulk of the collection's code should go here ...

    // Iterator creation code.
    method createFriendsIterator(profileId) is
        return new FacebookIterator(this, profileId, "friends")
    method createCoworkersIterator(profileId) is
        return new FacebookIterator(this, profileId, "coworkers")


// The common interface for all iterators.
interface ProfileIterator is
    method getNext():Profile
    method hasMore():bool


// The concrete iterator class.
class FacebookIterator implements ProfileIterator is
    // The iterator needs a reference to the collection that it
    // traverses.
    private field facebook: Facebook
    private field profileId, type: string

    // An iterator object traverses the collection independently
    // from other iterators. Therefore it has to store the
    // iteration state.
    private field currentPosition
    private field cache: array of Profile

    constructor FacebookIterator(facebook, profileId, type) is
        this.facebook = facebook
        this.profileId = profileId
        this.type = type

    private method lazyInit() is
        if (cache == null)
            cache = facebook.socialGraphRequest(profileId, type)

    // Each concrete iterator class has its own implementation
    // of the common iterator interface.
    method getNext() is
        if (hasMore())
            result = cache[currentPosition]
            currentPosition++
            return result

    method hasMore() is
        lazyInit()
        return currentPosition < cache.length


// Here is another useful trick: you can pass an iterator to a
// client class instead of giving it access to a whole
// collection. This way, you don't expose the collection to the
// client.
//
// And there's another benefit: you can change the way the
// client works with the collection at runtime by passing it a
// different iterator. This is possible because the client code
// isn't coupled to concrete iterator classes.
class SocialSpammer is
    method send(iterator: ProfileIterator, message: string) is
        while (iterator.hasMore())
            profile = iterator.getNext()
            System.sendEmail(profile.getEmail(), message)


// The application class configures collections and iterators
// and then passes them to the client code.
class Application is
    field network: SocialNetwork
    field spammer: SocialSpammer

    method config() is
        if working with Facebook
            this.network = new Facebook()
        if working with LinkedIn
            this.network = new LinkedIn()
        this.spammer = new SocialSpammer()

    method sendSpamToFriends(profile) is
        iterator = network.createFriendsIterator(profile.getId())
        spammer.send(iterator, "Very important message")

    method sendSpamToCoworkers(profile) is
        iterator = network.createCoworkersIterator(profile.getId())
        spammer.send(iterator, "Very important message")
```

When to use ?

*  Use the Iterator pattern when your collection has a complex data structure under the hood, but you want to hide its complexity from clients (either for convenience or security reasons).
* Use the pattern to reduce duplication of the traversal code across your app.
* Use the Iterator when you want your code to be able to traverse different data structures or when types of these structures are unknown beforehand.

How to implement

* Declare the iterator interface. At the very least, it must have a method for fetching the next element from a collection. But for the sake of convenience you can add a couple of other methods, such as fetching the previous element, tracking the current position, and checking the end of the iteration.

* Declare the collection interface and describe a method for fetching iterators. The return type should be equal to that of the iterator interface. You may declare similar methods if you plan to have several distinct groups of iterators.

* Implement concrete iterator classes for the collections that you want to be traversable with iterators. An iterator object must be linked with a single collection instance. Usually, this link is established via the iterator’s constructor.

* Implement the collection interface in your collection classes. The main idea is to provide the client with a shortcut for creating iterators, tailored for a particular collection class. The collection object must pass itself to the iterator’s constructor to establish a link between them.

* Go over the client code to replace all of the collection traversal code with the use of iterators. The client fetches a new iterator object each time it needs to iterate over the collection elements.

Pros and Cons

* Single Responsibility Principle. You can clean up the client code and the collections by extracting bulky traversal algorithms into separate classes.
* Open/Closed Principle. You can implement new types of collections and iterators and pass them to existing code without breaking anything.
* You can iterate over the same collection in parallel because each iterator object contains its own iteration state.
* For the same reason, you can delay an iteration and continue it when needed.
* (-)Applying the pattern can be an overkill if your app only works with simple collections.
* (-)Using an iterator may be less efficient than going through elements of some specialized collections directly.

Relations with Other Patterns

* You can use Iterators to traverse Composite trees.

* You can use Factory Method along with Iterator to let collection subclasses return different types of iterators that are compatible with the collections.

* You can use Memento along with Iterator to capture the current iteration state and roll it back if necessary.

* You can use Visitor along with Iterator to traverse a complex data structure and execute some operation over its elements, even if they all have different classes.


### Mediator Pattern 

Mediator is a behavioural design pattern that lets you reduce chaotic dependencies between objects. The pattern restricts direct communications between the objects and forces them to collaborate only via a mediator object.

##### Problem 

Selecting the “I have a dog” checkbox may reveal a hidden text field for entering the dog’s name.
You make these elements’ classes much harder to reuse in other forms of the app. For example, you won’t be able to use that checkbox class inside another form, because it’s coupled to the dog’s text field.

##### Solution

The Mediator pattern suggests that you should cease all direct communication between the components which you want to make independent of each other. Instead, these components must collaborate indirectly, by calling a special mediator object that redirects the calls to appropriate components. As a result, the components depend only on a single mediator class instead of being coupled to dozens of their colleagues.
<br/>
In our example with the profile editing form, the dialog class itself may act as the mediator. Most likely, the dialog class is already aware of all of its sub-elements, so you won’t even need to introduce new dependencies into this class.
<br/>

This way, the Mediator pattern lets you encapsulate a complex web of relations between various objects inside a single mediator object. The fewer dependencies a class has, the easier it becomes to modify, extend or reuse that class.
<br/>
We can overcome the form issue by introducing a dialog.
Real life example is flight controller at airports.

```mermaid
classDiagram
    class Mediator {
        +notify(sender: Colleague, event: string)
    }
    
    class ConcreteMediator {
        -colleague1: Colleague1
        -colleague2: Colleague2
        +notify(sender: Colleague, event: string)
        +setColleague1(colleague1: Colleague1)
        +setColleague2(colleague2: Colleague2)
    }
    
    class Colleague {
        +mediator: Mediator
        +notify(event: string)
        +receive(event: string)
    }
    
    class Colleague1 {
        +send(event: string)
        +receive(event: string)
    }
    
    class Colleague2 {
        +send(event: string)
        +receive(event: string)
    }

    Mediator <|-- ConcreteMediator
    Colleague1 --|> Colleague
    Colleague2 --|> Colleague
    Colleague1 --> Mediator
    Colleague2 --> Mediator
    ConcreteMediator --> Colleague1
    ConcreteMediator --> Colleague2

```

```java
// The mediator interface declares a method used by components
// to notify the mediator about various events. The mediator may
// react to these events and pass the execution to other
// components.
interface Mediator is
    method notify(sender: Component, event: string)


// The concrete mediator class. The intertwined web of
// connections between individual components has been untangled
// and moved into the mediator.
class AuthenticationDialog implements Mediator is
    private field title: string
    private field loginOrRegisterChkBx: Checkbox
    private field loginUsername, loginPassword: Textbox
    private field registrationUsername, registrationPassword,
                  registrationEmail: Textbox
    private field okBtn, cancelBtn: Button

    constructor AuthenticationDialog() is
        // Create all component objects by passing the current
        // mediator into their constructors to establish links.

    // When something happens with a component, it notifies the
    // mediator. Upon receiving a notification, the mediator may
    // do something on its own or pass the request to another
    // component.
    method notify(sender, event) is
        if (sender == loginOrRegisterChkBx and event == "check")
            if (loginOrRegisterChkBx.checked)
                title = "Log in"
                // 1. Show login form components.
                // 2. Hide registration form components.
            else
                title = "Register"
                // 1. Show registration form components.
                // 2. Hide login form components

        if (sender == okBtn && event == "click")
            if (loginOrRegister.checked)
                // Try to find a user using login credentials.
                if (!found)
                    // Show an error message above the login
                    // field.
            else
                // 1. Create a user account using data from the
                // registration fields.
                // 2. Log that user in.
                // ...


// Components communicate with a mediator using the mediator
// interface. Thanks to that, you can use the same components in
// other contexts by linking them with different mediator
// objects.
class Component is
    field dialog: Mediator

    constructor Component(dialog) is
        this.dialog = dialog

    method click() is
        dialog.notify(this, "click")

    method keypress() is
        dialog.notify(this, "keypress")

// Concrete components don't talk to each other. They have only
// one communication channel, which is sending notifications to
// the mediator.
class Button extends Component is
    // ...

class Textbox extends Component is
    // ...

class Checkbox extends Component is
    method check() is
        dialog.notify(this, "check")
    // ...
```

#### When to use?
* Use the Mediator pattern when it’s hard to change some of the classes because they are tightly coupled to a bunch of other classes.
* Use the pattern when you can’t reuse a component in a different program because it’s too dependent on other components.
* Use the Mediator when you find yourself creating tons of component subclasses just to reuse some basic behavior in various contexts.

#### Pros and cons

* Single Responsibility Principle. You can extract the communications between various components into a single place, making it easier to comprehend and maintain.
*  Open/Closed Principle. You can introduce new mediators without having to change the actual components.
*  You can reduce coupling between various components of a program.
*  You can reuse individual components more easily.
*  (-) Over time a mediator can evolve into a God Object.




### Memento Pattern 

Memento is a behavioral design pattern that lets you save and restore the previous state of an object without revealing the details of its implementation.


### Observer Pattern 
### State Pattern 
### Strategy Pattern 
### Template Pattern

