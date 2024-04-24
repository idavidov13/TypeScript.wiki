# What is Object-Oriented Programming?
![image](https://github.com/idavidov13/TypeScript/assets/118520300/62e78337-a3cd-4a64-8b64-f14c8855b377)
### Definition of OOP
* A programming paradigm that uses objects to organize code and structure applications.
* Key concepts: classes, objects, inheritance, polymorphism, and encapsulation.
### Benefits of OOP
* Modularity: Code is organized into manageable, reusable units (classes and objects). 
* Reusability: Code can be reused across different parts of the application and even in other projects.
* Flexibility and Extensibility: Easily adapt and extend the system through inheritance and polymorphism.
* Simplified Maintenance: Changes and updates are localized to the related class or object, reducing complexity.
# Core Principles of OOP
### Abstraction(what to show outside of the object): Focus on essential features and hide unnecessary details. 
* Presenting a simple interface while hiding the complex implementation.
### Encapsulation(grouping attributes and methods): Bundle data and behavior within a class, controlling access with access modifiers.
* Access control through access modifiers (public, private, protected).
### Inheritance(inherit attribute and/or method from parent): Create new classes based on existing ones, fostering code reuse and extensibility.
* Inheriting properties and methods from the base class.
### Polymorphism(many classes impplement a common interface): Provide a common interface for different data types, allowing flexibility and extensibility.
* Achieved through method overriding and method overloading.
### SOLID Principles
* S: Single Responsibility Principle - A class should have one, and only one, reason to change, meaning that a class should only have one job or responsibility.
* O: Open/Closed Principle - Objects or entities should be open for extension but closed for modification, which means that the behavior of a module can be extended without modifying its source code.
* L: Liskov Substitution Principle - Subtypes must be substitutable for their base types without altering the correctness of the program.
* I: Interface Segregation Principle - Clients should not be forced to depend upon interfaces that they do not use, promoting the creation of fine-grained interfaces that are client-specific.
* D: Dependency Inversion Principle - High-level modules should not depend on low-level modules; both should depend on abstractions. Abstractions should not depend upon details, but details should depend upon abstractions.
# Classes and Objects
![image](https://github.com/idavidov13/TypeScript/assets/118520300/10c79d8c-30bf-47b0-9c11-f7291a46d145)
### Class
[JavaScript Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
* A blueprint for creating objects
* Defines the properties and methods that objects are based on the class will have
* Can have constructors for initializing object properties
### Object
* An instance of a class
* Represents a specific entity based on the class's blueprint 
* Has specific property values and can call the class's methods
# Members of a Class
### Properties
* They are defined before the constructor in the body of the class
* The data is passed to them afterward
### Methods
* The methods are used to define functionalities
* Each class can have lots of methods
* Generally speaking, each method should do one thing only
### Constructor
* The constructor is used to give property values
* Each class can have only one constructor
* The constructor creates a new object with the defined properties
### Static Properties
* Defined by keyword static
* The property belongs to the class itself, so it cannot be accessed outside of the class
* We can only access the properties directly by referencing the class itself
### Accessors
* In order to use accessors your compiler output should be set to ES6 or higher
* Get method comes when you want to access any class property
* Set method comes when you want to change any class property
### Access modifiers
* Unlike JavaScript, TypeScript has access modifiers. Used to define who can use the class elements:
* Types of access modifiers:
> Public
> Private
> Readonly
> Protected
### Abstract class
* Defined by keyword abstract
* They are superclasses but cannot be instantiated directly
* Methods inside abstract classes and marked as such do not contain implementations but must be implemented in derived classes
# Design Patterns
### Common OOP Design Patterns
* Singleton Pattern: Ensures a class has only one instance and provides a global point of access.
* Factory Method Pattern: Defines an interface for creating an object but allows subclasses to alter the type of objects that will be created.
* Observer Pattern: Defines a dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.
* Strategy Pattern: Defines a family of algorithms, encapsulates each one, and makes them interchangeable.
* Decorator Pattern: Attaches new functionalities to an object dynamically without modifying its structure.
* Adapter Pattern: Allows incompatible interfaces to work together by providing a wrapper around the incompatible object.