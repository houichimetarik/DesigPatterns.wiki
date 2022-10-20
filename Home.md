# What is it all about?
I have studied many design patterns and implemented some conceptual samples of them, to determine which of the design patterns we should use, we must first identify the design problem that we are dealing with, this information usually emerges from the problem itself, but to make it easy, I have enumerated a number of design problems already identified by prior software engineers, this way, we only need to match the problem at hand with them, once the design problem is matched I have provided the design pattern related to the matched problem and also some of the consequences of the proposed design, I have also provided the basic templates to implement the pattern in Python.
# What do we need to understand?
A number of concepts need to be understood before diving into the samples:
* **Class**: is a classifier of a number of objects that share
meanings, features, and constraints, it also defines how these objects can
be defined and managed, it specifies how an object should manage
its internal states and communication with the outside world
* **Feature of a class**: is a part of a class that, among others, defines the class itself, there are 4 types of features:

   1.  Non-static features: characterizes individual instances of classifier/class, they change from one instance to another
   2.  Static features: represents some characteristic of the classifier/class itself, by definition, these characteristics are shared
  between all the instances of a classifier
   3.  Structural Feature: it is an element that participates in building the structure of a classifier/class, it is usually typed, for example, a property or a class variable
   4.  Behavioral Feature: it defines how an instance should behave when reacting to either its internal state or the external world 

* **Interface**: an obligated outline describes how a class should be
implemented, however, it does not provide details of what classes' methods
should do.
* **Abstraction**: taking a class from a concrete dimension to an abstract dimension, the operation of making it a concept that we can use in many other concrete talking and operations, we also call it a generalization.
* **Inheritance**: enrich a class with its superclass abilities it is also used for specialization: make the class different than its similar classes, specialization is totally contrary to the abstraction procedure in this context
* **Object**: an instance of a class.
* **Aggregation**: is a binary asymmetric relationship between two entities (classifiers or properties), in a way that
one can be constructed (logically or physically) by a group of the other (for example, a triangle is a collection of 3 segments), note that a segment can be part
of another triangle, as a result, if a triangle is deleted all segments that constitute it may need to persist.
* **Composition**: is a binary asymmetric relationship between two entities (classifiers or properties), in a way that
one can be constructed (logically or physically) by a group of the other, however, it is a whole/part relationship: a part could be included in at most 
one composite (whole) at a time, example: a folder(the whole) can contain many files(the part) but a file cannot exist in many folders in
the same time (at least if we copy it), as a result, if we delete a folder, all the files must be deleted
* **Coupling**: the degree of dependency between two entities ( classes, methods...), for example, when a class must use the explicit name or variable's name of another class in order to call a routine or a function, thus if we delete a class or change something inside it, our code must also change, low coupling is a recommended practice in software engineering.

# What are some strategies used by software designers?
* **Abstracting classes**: we often use abstracting when we want all the classes that implement the interface to share certain features, we also use it to decouple our code from the class that implements the interface, for example, if a Lion implements the Animal interface which contains a method called 'move()', then we don't need to explicitly use a Lion instance to call 'move()'.
* **Subclassing classes or Inheritance**: is used to enrich and extend objects' abilities, we can also use multiple inheritances to group and use a number of different abilities in one object. Inheritance is also used to make an object special, in addition to all the abilities inherited from its superclass an object can add its own capabilities.
* **Creational patterns**: Creational design patterns abstract the instantiation process. They help make a system independent of how its objects are created, composed, and represented.
* **Structural patterns**: Structural patterns are concerned with how classes and objects are composed to form larger structures. Structural class patterns use inheritance to compose interfaces or implementations.
* **Behavioral patterns**: Behavioral patterns are concerned with algorithms and the assignment of responsibilities between objects. Behavioral patterns describe not just patterns of objects or classes but also the patterns of communication between them.
# How this is organized?
For every pattern, I have provided:
* Its name
* Its type
* Problem(s) that is it solving
* solutions to those problems 
* Consequences of such design
* Conceptual samples to implement it

