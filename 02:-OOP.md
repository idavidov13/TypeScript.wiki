# What is Object-Oriented Programming?
![image](https://github.com/idavidov13/TypeScript/assets/118520300/62e78337-a3cd-4a64-8b64-f14c8855b377)
### Definition of OOP
* Object Oriented Programming (OOP) is a programming paradigm that uses the concept of objects as a way to structure and organize code. It is based on the principles of abstraction, encapsulation, inheritance, and polymorphism, which enable developers to build more flexible, reusable, and maintainable software.
![image](https://github.com/idavidov13/TypeScript/assets/118520300/f1eade93-7a26-45de-bfc7-a9ef3a6acdca)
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







# Other Programming Paradigms
Apart from Object-Oriented Programming (OOP), there are several other programming paradigms that developers use to design and structure their code. Here are five examples:

## Procedural Programming
This paradigm is based on the concept of procedures (also known as routines, subroutines, or functions), which are a series of computational steps to be carried out. Procedural programming focuses on the explicit sequence of actions required to solve a problem, using constructs such as loops, conditionals, and variables. Examples of procedural programming languages include C, Pascal, and Fortran.<br>
![image](https://github.com/idavidov13/TypeScript/assets/118520300/106f7d0c-88f8-4a1d-a27e-08cd6fdf7491)

## Functional Programming
Functional programming treats computation as the evaluation of mathematical functions and avoids changing state or mutable data. It emphasizes immutability, first-class functions, and the use of higher-order functions, leading to more predictable and easier-to-debug code. Examples of functional programming languages include Haskell, Lisp, Erlang, and Clojure.<br>
![image](https://github.com/idavidov13/TypeScript/assets/118520300/fbcb8eb5-687c-4a80-b28a-fc4658c65428)

## Logic Programming
This paradigm is based on formal logic, where programs consist of a series of statements expressing facts and rules about a problem domain. The programming language's interpreter searches for proofs of queries by applying inference rules on the facts and rules defined in the program. Examples of logic programming languages include Prolog and Mercury.<br>
![image](https://github.com/idavidov13/TypeScript/assets/118520300/538c0324-320c-4010-a770-2a8eb577f551)

## Event-Driven Programming
In this paradigm, the flow of the program is determined by events, such as user actions, sensor outputs, or messages from other programs. The program defines event handlers, which are functions that are triggered when specific events occur. This paradigm is often used in graphical user interfaces, real-time systems, and serverless computing. Examples of event-driven programming languages or frameworks include JavaScript, Node.js, and Python's Twisted.
![image](https://github.com/idavidov13/TypeScript/assets/118520300/67d3b3c5-46d0-43d2-8de3-268247249bc7)

## Concurrent Programming
This paradigm is designed to handle multiple tasks simultaneously, either by dividing a problem into smaller sub-tasks that can be executed concurrently or by running multiple independent tasks in parallel. Concurrent programming often relies on constructs like threads, processes, or coroutines, and requires developers to consider synchronization and communication between tasks. Examples of languages that support concurrent programming include Go, Rust, and Java.
![image](https://github.com/idavidov13/TypeScript/assets/118520300/1e98a45b-16ae-40f4-a6c4-7b1282cd4aed)







# Meaning Of Commonly Used Statments By Developers
## Who Is The User Of The Class?
In the context of object-oriented programming (OOP), the "user" of a class is any entity that interacts with or utilizes that class. This can be another class, a function, or even a human developer.

1. Another Class or Object: In OOP, classes often interact with each other. One class may use another class by creating instances of it, invoking its methods, or accessing its properties. In this case, the class doing these actions is considered the "user" of the other class.

2. Functions or Methods: Functions or methods within a class or in the wider program may use a class. They may create objects of that class, call its methods, or manipulate its properties. These functions or methods are users of the class.

3. Developers: Developers write code, including classes, methods, and properties. When a developer uses a class in code they are writing, they are also considered a "user" of the class. This is a more meta perspective, but it's important to note because developers benefit from many features of OOP like encapsulation, inheritance, and polymorphism, which can make the class easier and safer to use.

In OOP, the idea of a "user" of a class is significant because one of the goals of OOP is to create code that is easy to understand, maintain, and reuse. By thinking about how a class will be used, developers can design their classes to be more user-friendly, whether the user is another part of the code or another developer.

## An Interface
In the broad field of computer science, an interface often refers to the medium through which an individual interacts with a software or hardware system. It serves as a bridge between the user and the system, facilitating communication and interaction.

image showing the users of a class

There are various types of interfaces in computing:

1. User Interface (UI): This is probably the most commonly thought-of type of interface. It's the space where interactions between humans and machines occur. The goal of this interaction is effective operation and control of the machine from the human end, while the machine simultaneously feeds back information that aids the operators' decision-making process. User interfaces can include graphical user interfaces (GUI), command-line interfaces (CLI), touch-based interfaces, voice-controlled interfaces, and many more.

2. Hardware Interface: These are the physical and logical arrangements that enable communication between devices and systems in a computer. For instance, the USB port on your computer is a type of hardware interface that allows it to communicate with USB devices.

3. Software Interface: This term is usually used in the context of software components (like libraries or modules) communicating with each other. A software interface defines the methods or functions that a component exposes to other components, defining how they should interact.

4. Network Interface: This refers to the software and hardware options that enable communication between networks. For example, a Network Interface Card (NIC) in a computer allows it to connect to a network.

Each of these interfaces serves as a contract or agreement, defining how interaction should occur and what form the exchange of information should take. The specifics of how this communication is carried out are usually hidden, allowing users (whether they're humans, software, or hardware devices) to focus on their interaction without worrying about the underlying complexities.

## Relating Interfaces to Object-Oriented Programming
In software development, an interface is a shared boundary across which two separate components exchange information. It defines the communication between different parts of a software system and how they interact with each other.

In TypeScript and many other object-oriented programming languages, an interface is a syntax contract that an entity should conform to. Interfaces define properties, methods, and events, which are the members of the interface. Interfaces contain only the declaration of the members. It is the responsibility of the deriving class to define the members. They make it easy to ensure that a class adheres to a certain contract, helping with code organization and offering a level of abstraction.

Let's take a simple example where we define an interface Animal and have two classes Dog and Cat that implement this interface.
```
interface Animal {
  name: string;

  makeSound(): void;
}

class Dog implements Animal {
  name: string;

  constructor(name: string) {
    this.name = name;
  }

  makeSound() {
    console.log("Woof! Woof!");
  }
}

class Cat implements Animal {
  name: string;

  constructor(name: string) {
    this.name = name;
  }

  makeSound() {
    console.log("Meow! Meow!");
  }
}

let dog: Animal = new Dog("Spike");
dog.makeSound(); // Output: 'Woof! Woof!'

let cat: Animal = new Cat("Tom");
cat.makeSound(); // Output: 'Meow! Meow!'
```

In the above example, Animal is the interface and Dog and Cat are the classes that implement the Animal interface. Both classes are obligated to implement the name property and the makeSound method because they have been specified in the interface.<br>
![image](https://github.com/idavidov13/TypeScript/assets/118520300/c0491dac-f93d-4597-ad18-a4941a9fe02f)<br>
In the main part of the code, you can see that Dog and Cat are treated as Animal. This is possible because of the interface. You can add more classes that implement the Animal interface and still treat them as Animal, which makes your code more flexible and extendable.