```mermaid
---
title: Sample Class Diagram for 2 classes
---
classDiagram
class MainClass1 {
        +String publicMember1
        -String privateMember1
        #String protectedMember1
        ~String defaultMember1
        $String someStaticMethod()
        +String publicMethod1()
        -String privateMethod1()
        #String protectedMethod1()
        ~String defaultMethod1()
    }

note for MainClass1 "Every UML has 3 sections \n1. Upper section - Class Name \n.2 Middle Section - Attributes\n3.Lower Section - Methods"

class MainClass2

MainClass2: +String publicMember2
MainClass2: -String privateMember2
MainClass2: #String protectedMember2
MainClass2: ~String defaultMember2
MainClass2: +String publicMethod2()
MainClass2: -String privateMethod2()
MainClass2: #String protectedMethod2()
MainClass2: ~String defaultMethod2()
```

There are basically 2 types of Relationships

* HasA Relationship
* IsA Relationship

HasA Relation can be of 2 types

* Composition - Credit Card cannot exist without Customer. Solid Diamond
* Aggregation - Item on Amazon can exist without being part of a cart. Hollow Diamond

There are different relationships as well

like credit card creates payment.
They can be represented by association.

```mermaid
---
title: RelationShips
---
classDiagram
classA --|> classB : Inheritance
classC --* classD : Composition
classE --o classF : Aggregation
classG --> classH : Association
classI -- classJ : Link(Solid)
classK ..> classL : Dependency
classM ..|> classN : Realization
classO .. classP : Link(Dashed)
Animal <|--|> Zebra: Two way Relationship
```

```mermaid
---
title: Cardanilty
---
classDiagram
class Movie
class Ticket
class Student
class Certification
class Course
class IdCard
    Movie "1" --> "*" Ticket
    Student "*" --> "*" Courses
    Student "1" --> "1" IdCard
    Student --> "0..n" Certification
1 Only 1
0..1 Zero or One
1..* One or more
* Many
n n
0..n zero to n
1..n one to n
```

```mermaid
---
title: Sample Class Diagram for Interfaces and Abstract Classes
---
classDiagram
class AbstractClass
<<Abstract>> AbstractClass
AbstractClass: +void processData()*

note for AbstractClass "Abstract Classes should have name in Italics"

note for ShapeInterface "Sample Interface"
class ShapeInterface{
    <<interface>>
    noOfVertices
    draw()
}

class ShapeClass

ShapeClass <|-- ShapeInterface : implements

class Square~ShapeClass~{
    int id
    List~int~ position
    setPoints(List~int~ points)
    getPoints() List~int~
}

note for Square "Using Generics"

Square : -List~string~ messages
Square : +setMessages(List~string~ messages)
Square : +getMessages() List~string~


note for Color "Enum for Different types of supported colors"
class Color{
    <<enumeration>>
    RED
    BLUE
    GREEN
    WHITE
    BLACK
}

```

