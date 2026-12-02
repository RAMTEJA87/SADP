# Software Design and Architecture – 2-Mark Questions & Answers

**Syllabus:** Units I–V  
**Format:** 15 short questions with answers from each unit, followed by the 10 specified questions.

---

# UNIT I – Introduction to Design Patterns and Object-Oriented Development

### 1. What is a design pattern?
A design pattern is a reusable, proven solution to a commonly occurring problem in software design. It describes the solution structure rather than providing finished code.

### 2. Why are design patterns used?
They help developers create flexible, reusable, maintainable software and communicate design ideas using a common vocabulary.

### 3. List the four elements used to describe a design pattern.
The four elements are **Pattern Name, Problem, Solution, and Consequences**.

### 4. What is the purpose of a pattern name?
A pattern name identifies a design problem and its solution with a short, meaningful term, making design discussions easier.

### 5. What is meant by the problem section of a design pattern?
It explains the situation in which the pattern can be applied, including the design problem and the conditions that must be satisfied.

### 6. What does the solution section describe?
It describes the elements of the design, their relationships, responsibilities, and collaborations without prescribing one exact implementation.

### 7. What are the consequences of a design pattern?
Consequences are the results and trade-offs of applying a pattern, such as improved flexibility, increased complexity, or performance effects.

### 8. How is the design pattern catalog organized?
Patterns are commonly classified by **purpose**—creational, structural, and behavioral—and by **scope**—class or object.

### 9. Define creational design patterns.
Creational patterns deal with object creation mechanisms and help make a system independent of how its objects are created or represented.

### 10. Define structural design patterns.
Structural patterns describe how classes and objects are combined to form larger structures while keeping them flexible and efficient.

### 11. Define behavioral design patterns.
Behavioral patterns describe communication, responsibilities, and algorithms among objects.

### 12. How do design patterns help solve design problems?
They provide reusable design knowledge, identify suitable object relationships, and help balance flexibility, reuse, and maintainability.

### 13. Mention any four criteria for selecting a design pattern.
Consider the design problem, pattern purpose, pattern applicability, and the consequences or trade-offs of using the pattern.

### 14. What is object-oriented development?
Object-oriented development is a software development approach that models a system as interacting objects containing data and behavior.

### 15. List any four benefits of object-oriented development.
Code reuse, modularity, easier maintenance, and improved extensibility.

---

# UNIT II – Analyzing a System

### 1. Define the analysis phase in software development.
The analysis phase studies the problem domain and user needs to determine what the system must do, without focusing on implementation details.

### 2. What is the main objective of system analysis?
To understand and specify the system requirements clearly so that the correct system can be designed and implemented.

### 3. What is requirements gathering?
Requirements gathering is the process of collecting information about users' needs, expectations, constraints, and system behavior.

### 4. List the major activities involved in gathering requirements.
Identify stakeholders, conduct interviews or surveys, observe current processes, study documents, and validate the collected requirements.

### 5. Define functional requirements.
Functional requirements specify the services or functions a system must provide, such as registering a user or generating a report.

### 6. What is a Functional Requirements Specification (FRS)?
An FRS is a document that describes the required functions, inputs, outputs, and expected behavior of a software system.

### 7. What is a stakeholder?
A stakeholder is a person, group, or organization that affects or is affected by the system, such as users, customers, or administrators.

### 8. What is a use case?
A use case describes a sequence of interactions between an actor and a system to achieve a specific goal.

### 9. Define an actor in system analysis.
An actor is an external role—played by a person, organization, or another system—that interacts with the system.

### 10. What is a conceptual class?
A conceptual class is an important concept in the problem domain, usually representing an object, person, place, event, or thing.

### 11. What is a conceptual class diagram?
It is a diagram showing important domain concepts, their attributes, and relationships, without specifying software implementation details.

### 12. What is an association between conceptual classes?
An association is a meaningful relationship between two or more conceptual classes, such as a Student enrolls in a Course.

### 13. What is multiplicity in a class relationship?
Multiplicity specifies how many instances of one class may be related to an instance of another class, such as 1, 0..1, or 1..*.

### 14. How is domain knowledge used in analysis?
Domain knowledge helps identify relevant concepts, relationships, rules, and constraints so the analysis model accurately represents the real-world problem.

### 15. Differentiate analysis and design.
Analysis focuses on **what** the system must do and models the problem domain; design focuses on **how** the system will fulfill those requirements.

---

# UNIT III – Design Pattern Catalog

### 1. Define a structural design pattern.
A structural design pattern describes how classes or objects are composed to form larger structures while maintaining flexibility.

### 2. List the seven structural patterns in the syllabus.
Adapter, Bridge, Composite, Decorator, Facade, Flyweight, and Proxy.

### 3. What is the Adapter pattern?
Adapter converts the interface of an existing class into another interface expected by a client, allowing incompatible classes to work together.

### 4. What is the Bridge pattern?
Bridge separates an abstraction from its implementation so both can vary independently.

### 5. What is the Composite pattern?
Composite organizes objects into tree structures to represent part-whole hierarchies and lets clients treat individual objects and groups uniformly.

### 6. What is the Decorator pattern?
Decorator dynamically adds responsibilities to an object by wrapping it with another object that provides additional behavior.

### 7. What is the Facade pattern?
Facade provides a simple, unified interface to a complex subsystem.

### 8. What is the Flyweight pattern?
Flyweight reduces memory usage by sharing common, reusable object state among many objects.

### 9. What is the Proxy pattern?
Proxy provides a substitute or placeholder for another object to control access to it.

### 10. Define the Factory Method pattern.
Factory Method defines an interface for creating an object but lets subclasses decide which concrete class to instantiate.

### 11. What is the Builder pattern?
Builder separates the construction of a complex object from its representation, allowing the same construction process to create different representations.

### 12. What is the Observer pattern?
Observer defines a one-to-many dependency so that when a subject changes state, its registered observers are notified automatically.

### 13. What is the Strategy pattern?
Strategy defines a family of algorithms, encapsulates each one, and makes them interchangeable at runtime.

### 14. Differentiate Adapter and Decorator.
Adapter changes an object's interface to match a client’s expectation; Decorator keeps the interface and adds responsibilities or behavior.

### 15. Differentiate Factory Method and Builder.
Factory Method focuses on choosing and creating an object; Builder focuses on constructing a complex object step by step.

---

# UNIT IV – Interactive Systems and MVC Architecture

### 1. Define an interactive system.
An interactive system accepts input from users, responds to their actions, and provides feedback through a user interface.

### 2. What is the MVC architectural pattern?
MVC divides an application into Model, View, and Controller to separate data and business logic from presentation and user input.

### 3. List the three components of MVC.
**Model, View, and Controller.**

### 4. What is the Model in MVC?
The Model stores and manages application data and domain logic, and it notifies interested views when its state changes.

### 5. What is the View in MVC?
The View presents the model’s information to the user, such as displaying shapes in a drawing application.

### 6. What is the Controller in MVC?
The Controller handles user input, interprets actions, and updates or commands the model accordingly.

### 7. State two advantages of MVC.
It separates concerns and allows the model, view, and controller to be developed, tested, and modified more independently.

### 8. What is the purpose of analyzing a simple drawing program?
To identify its objects, responsibilities, interactions, and requirements before designing and implementing the drawing system.

### 9. What are subsystems in system design?
Subsystems are smaller, logically related parts of a system that group responsibilities and provide well-defined interfaces.

### 10. What is an undo operation?
Undo reverses the most recent user action and restores the system to its previous state.

### 11. How can undo functionality be implemented?
Store each operation or its inverse in a command/history stack; undo removes or reverses the latest command.

### 12. What is an incomplete item in a drawing program?
An incomplete item is a shape being created but not yet finalized, such as a line whose endpoint is still being selected.

### 13. How are incomplete drawing items handled?
The system temporarily tracks the item, updates it as the user moves the pointer, and finalizes it when the user completes the action.

### 14. What is meant by adding a new feature using patterns?
It means extending the design by applying suitable patterns so new behavior can be added with minimal changes to existing components.

### 15. Name two patterns that may be useful in a drawing application and state their use.
**Command** can encapsulate drawing actions and support undo; **Observer** can notify views when the model changes.

---

# UNIT V – Designing with Distributed Objects

### 1. What is a distributed object system?
A distributed object system consists of objects located on different networked computers that communicate to provide a combined application.

### 2. Define a client-server system.
A client-server system is an architecture in which clients request services or resources and servers process requests and return responses.

### 3. What is Java RMI?
Java RMI (Remote Method Invocation) enables an object in one Java Virtual Machine to invoke methods on an object in another JVM, possibly on a different computer.

### 4. What is a remote object?
A remote object is an object whose methods can be invoked from another JVM through a network communication mechanism.

### 5. What is an RMI stub?
A stub is a client-side proxy that represents a remote object and forwards method calls to the remote server.

### 6. What is the role of the RMI registry?
The RMI registry maps names to remote objects, allowing clients to look up and obtain references to those objects.

### 7. What is serialization in Java RMI?
Serialization converts an object's state into a byte stream so it can be transmitted across a network or stored.

### 8. What is meant by implementing an object-oriented system on the web?
It means deploying object-oriented application components on web servers and making their functionality accessible through web interfaces or network APIs.

### 9. Define a Web Service.
A Web Service is a software component that enables interoperable machine-to-machine communication over a network using standard protocols and message formats.

### 10. List the two common types of Web Services.
**SOAP-based Web Services** and **RESTful Web Services**.

### 11. What is SOAP?
SOAP (Simple Object Access Protocol) is a protocol for exchanging structured messages, commonly using XML, between applications.

### 12. What is a RESTful Web Service?
A RESTful Web Service follows REST architectural principles and exposes resources through URLs, commonly using HTTP methods such as GET, POST, PUT, and DELETE.

### 13. Mention two differences between SOAP and REST.
SOAP is a formal messaging protocol and commonly uses XML; REST is an architectural style, often uses JSON, and typically works directly with HTTP methods and resources.

### 14. What is an Enterprise Service Bus (ESB)?
An ESB is a middleware architecture that connects services and supports message routing, transformation, and integration between applications.

### 15. State two benefits of distributed object systems.
They support resource sharing across networked machines and allow systems to be divided into independently located components.

---

# Additional Important Questions (As Specified)

### i. Define a Design Pattern. CO1-K1 (2M)
A design pattern is a reusable, proven solution to a commonly occurring software design problem.

### ii. List any four elements used to describe a Design Pattern. CO1-K1 (2M)
Pattern Name, Problem, Solution, and Consequences.

### iii. Define the analysis phase in software development. CO2-K1 (2M)
The analysis phase identifies and studies user requirements and the problem domain to specify what the software system must do.

### iv. List the major activities involved in gathering requirements. CO2-K1 (2M)
Identify stakeholders, interview or survey users, observe existing processes, study documents, and validate requirements.

### v. Define a Structural Design Pattern. CO3-K1 (2M)
A structural design pattern describes how classes and objects are combined into larger structures while keeping the design flexible and reusable.

### vi. List any four Structural Design Patterns included in the syllabus. CO3-K1 (2M)
Adapter, Bridge, Composite, and Decorator.

### vii. Define the MVC architectural pattern. CO4-K1 (2M)
MVC is an architectural pattern that separates an application into Model, View, and Controller to organize data, presentation, and user input.

### viii. List the three components of MVC architecture. CO4-K1 (2M)
Model, View, and Controller.

### ix. Expand the term RMI and define a Web Service. CO5-K1 (2M)
RMI stands for **Remote Method Invocation**. A Web Service is a network-accessible software component that enables applications to communicate using standard web protocols.

### x. List the two types of Web Services. CO5-K1 (2M)
SOAP-based Web Services and RESTful Web Services.
